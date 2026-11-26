# Modul 1 — Bab 1.3: Validasi Data Sebelum Masuk MySQL & Strategi Retry/Fallback

## 1. Konsep Inti & Relevansi di Dunia Kerja

Di sistem produksi nyata, mendapatkan JSON terstruktur dari LLM **bukan garis finish**. Masalah klasik yang terjadi di integrasi AI $\rightarrow$ Database relasional adalah:
1. **Error Sementara (Transient Errors):** API Gemini mengembalikan HTTP `429 Too Many Requests` (rate limit) atau `503 Service Unavailable`.
2. **Kegagalan Aturan Bisnis / Semantic Error:** Output LLM valid secara JSON Schema, tetapi melanggar aturan domain (misal: total harga salah hitung, atau `@model_validator` Pydantic gagal).
3. **Referential Integrity & Idempotency:** Webhook n8n atau antrean Laravel mengirim tiket `ticket_id = 105` dua kali (*retry* jaringan). Jika query `INSERT` tidak idempoten, data di MySQL menjadi duplikat.
4. **Silent Data Loss:** Jika proses AI gagal total setelah retry, script tidak boleh sekadar membuang error ke log lalu melupakan tiket pelanggan. Data gagal wajib masuk ke **Dead-Letter Queue (DLQ)** di MySQL untuk ditinjau manusia atau diproses ulang.

### Arsitektur Ketahanan Produksi (Resilience Pipeline)
```text
[Input Tiket]
     |
     v
[Panggil Gemini + Retry Exponential Backoff (untuk 429/503/timeout)]
     |
     +--> Gagal validasi Pydantic? --> [Self-Correction Retry 1x (kirim error ke LLM)]
     |                                        |
     v (Lolos Pydantic)                       +--> Tetap gagal?
[MySQL Transaction: UPSERT]                               |
     |                                                    v
     v                                        [Simpan ke tabel ai_dead_letter_queue]
  Selesai                                      + Return status "queued_for_manual_review"
```

### Pemetaan Konsep: Laravel DB -> Python MySQL (`pymysql`)
| Laravel / PDO | Python (`pymysql` dengan `DictCursor`) |
| :--- | :--- |
| `DB::transaction(fn () => ...)` | `try: ... conn.commit() except: conn.rollback()` |
| Prepared statement `?` / `:id` | Placeholder `%s` pada `cursor.execute(sql, (val1, val2))` *(tetap anti-SQL injection!)* |
| `updateOrCreate(['ticket_id' => $id], ...)` | `INSERT INTO ... ON DUPLICATE KEY UPDATE ...` |
| Tabel `failed_jobs` bawaan Laravel | Tabel `ai_dead_letter_queue` eksplisit |

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

### Versi PHP (PDO Transaction + Idempotent Upsert):
```php
<?php
$pdo->beginTransaction();
try {
    $stmt = $pdo->prepare(
        'INSERT INTO ticket_triage_results (ticket_id, category, sentiment_score, requires_human_escalation, summary)
         VALUES (:ticket_id, :category, :sentiment_score, :escalation, :summary)
         ON DUPLICATE KEY UPDATE
            category = VALUES(category),
            sentiment_score = VALUES(sentiment_score),
            requires_human_escalation = VALUES(requires_human_escalation),
            summary = VALUES(summary)'
    );
    $stmt->execute([
        ':ticket_id' => $data['ticket_id'],
        ':category' => $data['category'],
        ':sentiment_score' => $data['sentiment_score'],
        ':escalation' => (int) $data['requires_human_escalation'],
        ':summary' => $data['summary'],
    ]);
    $pdo->commit();
} catch (Throwable $e) {
    $pdo->rollBack();
    throw $e;
}
```

### Versi Python (Retry + Self-Correction + MySQL Upsert & Dead-Letter Fallback):
```python
import asyncio
import json
import os
from typing import Any
import pymysql
from pymysql.cursors import DictCursor
from pydantic import ValidationError

from llm_service import analyze_ticket_with_gemini
from schemas import TriageResult


def get_mysql_connection() -> pymysql.connections.Connection:
    return pymysql.connect(
        host=os.getenv("MYSQL_HOST", "127.0.0.1"),
        port=int(os.getenv("MYSQL_PORT", "3306")),
        user=os.getenv("MYSQL_USER", "root"),
        password=os.getenv("MYSQL_PASSWORD", ""),
        database=os.getenv("MYSQL_DATABASE", "ai_lab"),
        charset="utf8mb4",
        cursorclass=DictCursor,
        autocommit=False,
    )


def upsert_triage_result(result: TriageResult) -> None:
    """Menyimpan hasil triage secara idempoten ke MySQL dalam satu transaksi."""
    sql = """
        INSERT INTO ticket_triage_results
            (ticket_id, category, sentiment_score, requires_human_escalation, summary)
        VALUES (%s, %s, %s, %s, %s)
        ON DUPLICATE KEY UPDATE
            category = VALUES(category),
            sentiment_score = VALUES(sentiment_score),
            requires_human_escalation = VALUES(requires_human_escalation),
            summary = VALUES(summary),
            updated_at = CURRENT_TIMESTAMP
    """
    conn = get_mysql_connection()
    try:
        with conn.cursor() as cursor:
            cursor.execute(
                sql,
                (
                    result.ticket_id,
                    result.category,
                    result.sentiment_score,
                    int(result.requires_human_escalation),
                    result.summary,
                ),
            )
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        conn.close()


def save_to_dead_letter(ticket_id: int, raw_payload: dict[str, Any], error_reason: str) -> None:
    """Fallback aman: catat kegagalan AI agar tidak ada tiket yang hilang diam-diam."""
    sql = """
        INSERT INTO ai_dead_letter_queue (ticket_id, raw_payload, error_reason)
        VALUES (%s, %s, %s)
    """
    conn = get_mysql_connection()
    try:
        with conn.cursor() as cursor:
            cursor.execute(sql, (ticket_id, json.dumps(raw_payload, ensure_ascii=False), error_reason[:1000]))
        conn.commit()
    finally:
        conn.close()


async def process_ticket_resilient(
    ticket_id: int,
    ticket_body: str,
    max_retries: int = 3,
) -> dict[str, Any]:
    """Menjalankan eksekusi AI dengan exponential backoff + fallback DLQ."""
    last_error = ""

    for attempt in range(1, max_retries + 1):
        try:
            result = await analyze_ticket_with_gemini(ticket_id, ticket_body)
            # Pada aplikasi skala besar, jalankan driver DB sync di threadpool: asyncio.to_thread(...)
            await asyncio.to_thread(upsert_triage_result, result)
            return {"status": "saved", "attempt": attempt, "data": result.model_dump()}

        except ValidationError as exc:
            # Error kontrak/aturan bisnis: tidak perlu backoff lama, cukup laporkan
            last_error = f"ValidationError: {exc.errors()}"
            break

        except Exception as exc:
            last_error = f"{type(exc).__name__}: {exc}"
            if attempt < max_retries:
                wait_seconds = 2 ** (attempt - 1)  # 1s, 2s, 4s
                await asyncio.sleep(wait_seconds)

    # Semua retry gagal -> masuk jalur fallback aman
    await asyncio.to_thread(
        save_to_dead_letter,
        ticket_id,
        {"ticket_id": ticket_id, "body": ticket_body},
        last_error,
    )
    return {
        "status": "fallback_manual_review",
        "ticket_id": ticket_id,
        "error": last_error,
    }
```

> **Detail Kritis untuk FastAPI:** `pymysql` adalah library *synchronous/blocking*. Saat dipanggil di dalam `async def`, kita membungkusnya dengan `await asyncio.to_thread(...)` agar query database tidak memblokir event loop FastAPI!

---

## 3. Tugas Praktik (Hands-on Lab 1.3)

1. **Siapkan Schema MySQL Lokal (Laragon MySQL):**
   Buat database `ai_lab` dan jalankan SQL berikut:
   ```sql
   CREATE DATABASE IF NOT EXISTS ai_lab CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   USE ai_lab;

   CREATE TABLE IF NOT EXISTS ticket_triage_results (
       id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
       ticket_id BIGINT UNSIGNED NOT NULL UNIQUE,
       category ENUM('billing', 'technical', 'account', 'other') NOT NULL,
       sentiment_score DECIMAL(4, 3) NOT NULL,
       requires_human_escalation TINYINT(1) NOT NULL DEFAULT 0,
       summary VARCHAR(255) NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
   );

   CREATE TABLE IF NOT EXISTS ai_dead_letter_queue (
       id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
       ticket_id BIGINT UNSIGNED NOT NULL,
       raw_payload JSON NOT NULL,
       error_reason TEXT NOT NULL,
       status ENUM('pending', 'retried', 'resolved') NOT NULL DEFAULT 'pending',
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```
2. Install `pymysql` di proyek `ai-bridge-lab`:
   ```powershell
   uv add pymysql
   ```
   Tambahkan kredensial MySQL lokal (`MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`) ke `.env` dan `.env.example`.
3. Buat `db_repository.py` berisi fungsi koneksi, `upsert_triage_result`, dan `save_to_dead_letter` seperti pola di atas.
4. Perbarui endpoint `POST /v1/triage/analyze` di `main.py` agar memanggil `process_ticket_resilient(...)`:
   - Jika `status == "saved"`, kembalikan HTTP `200`.
   - Jika `status == "fallback_manual_review"`, kembalikan HTTP `202 Accepted` dengan pesan bahwa tiket masuk antrean review manual (jangan biarkan client menerima HTTP 500 tanpa catatan di DB).
5. **Uji Ketahanan (Chaos Test):**
   - Kirim `ticket_id = 200` yang sama **dua kali** $\rightarrow$ pastikan di MySQL hanya ada **1 baris** dengan `ticket_id = 200` (idempoten).
   - Matikan sementara internet atau pakai `GEMINI_API_KEY` salah, lalu kirim `ticket_id = 201` $\rightarrow$ pastikan server melakukan retry lalu menyimpan catatan kegagalan ke tabel `ai_dead_letter_queue` dan merespons HTTP `202`.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Seluruh query SQL memakai placeholder parameterized (`%s`), nol penggabungan string SQL (`f"INSERT ... {var}"`).
- [ ] Pemanggilan fungsi DB synchronous di dalam handler async FastAPI dibungkus `asyncio.to_thread(...)`.
- [ ] Transaksi menggunakan pola `commit()` / `rollback()` eksplisit serta menutup koneksi di blok `finally`.
- [ ] Pengiriman `ticket_id` duplikat tidak menghasilkan duplikasi baris di `ticket_triage_results` (uji `ON DUPLICATE KEY UPDATE`).
- [ ] Simulasi kegagalan LLM terbukti menghasilkan 1 record baru di `ai_dead_letter_queue` dengan `error_reason` yang jelas.

---
**Sebelumnya:** [Bab 1.2: Structured Output Parser di n8n](./bab-02-structured-output-parser-n8n.md) | **Lanjut Modul 2:** [Bab 2.1: Koneksi n8n Docker dengan Database & FastAPI](../modul-02-workflow-automation-database/bab-01-koneksi-n8n-docker-database-dan-fastapi.md)

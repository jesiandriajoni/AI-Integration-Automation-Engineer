# Modul 5 — Bab 5.2: Optimasi Biaya Token, Logging Eksekusi & Evaluasi AI

## 1. Konsep Inti & Relevansi di Dunia Kerja

Sebuah sistem AI bisa bekerja sempurna secara fungsional saat demo, tetapi gagal total di lingkungan produksi karena tiga masalah operasional:
1. **Biaya Token Membengkak:** Pertanyaan FAQ yang sama persis ditanyakan 1.000 kali sehari dan selalu memanggil LLM tanpa cache.
2. **Tidak Ada Observability:** Saat tim Laravel komplain *"kenapa respons AI lambat 12 detik?"* atau *"siapa yang menghabiskan kuota Gemini bulan ini?"*, tidak ada catatan latensi, jumlah token, maupun `trace_id` lintas service.
3. **Regresi Kualitas Tanpa Evaluasi:** Anda mengubah 2 baris *system prompt* untuk memperbaiki kasus A, tanpa sadar merusak 5 kasus B yang sebelumnya sudah benar.

### 4 Pilar Produksi: Cost, Caching, Logging, dan Golden Eval
1. **Token Accounting (`usage_metadata`):** Setiap respons Gemini membawa `response.usage_metadata` (`prompt_token_count`, `candidates_token_count`, `total_token_count`). Catat metrik ini beserta `latency_ms` dan `trace_id` ke tabel MySQL `ai_execution_logs`.
2. **Exact-Match Response Cache (Redis / MySQL):** Sebelum memanggil embedding/LLM untuk pertanyaan FAQ/RAG, buat hash `SHA-256(department + normalized_question)`. Jika ada di cache dan belum kedaluwarsa (TTL misal 24 jam), langsung kembalikan dari cache (**$0 biaya token, latensi < 20ms**).
3. **Model Routing & Context Budgeting:** Gunakan model cepat/hemat (`gemini-2.5-flash`) untuk klasifikasi, ekstraksi JSON, dan RAG standar; batasi `max_output_tokens` dan jumlah chunk (`top_k=4` atau `5`) agar input token terkendali.
4. **Automated Golden Dataset Evaluation:** Siapkan kumpulan kasus uji tetap (`golden_dataset.json`, minimal 15–20 skenario nyata) dan jalankan script evaluasi otomatis setiap kali Anda mengubah prompt, model, atau ukuran chunk!

---

## 2. Contoh Kode Praktis: Telemetry Logging & Golden Eval Runner

### A. Mencatat Token, Latensi, dan Correlation ID ke MySQL (`observability.py`)
Di Laravel, Anda mungkin pakai `X-Request-ID` untuk melacak request di Log. Di FastAPI, kita membaca header `X-Request-ID` dari Laravel/n8n dan mencatatnya ke `ai_execution_logs`:

```python
import time
from typing import Any
from db_repository import get_mysql_connection


def log_ai_execution(
    trace_id: str,
    endpoint: str,
    model_name: str,
    prompt_tokens: int,
    output_tokens: int,
    latency_ms: int,
    status: str,
    cache_hit: bool = False,
) -> None:
    """Menyimpan metrik biaya token dan performa eksekusi LLM ke MySQL."""
    sql = """
        INSERT INTO ai_execution_logs
            (trace_id, endpoint, model_name, prompt_tokens, output_tokens, total_tokens, latency_ms, status, cache_hit)
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s)
    """
    total_tokens = prompt_tokens + output_tokens
    conn = get_mysql_connection()
    try:
        with conn.cursor() as cursor:
            cursor.execute(
                sql,
                (trace_id, endpoint, model_name, prompt_tokens, output_tokens, total_tokens, latency_ms, status, int(cache_hit)),
            )
        conn.commit()
    finally:
        conn.close()


# Contoh ekstraksi metrik dari objek response google-genai:
def extract_token_counts(response: Any) -> tuple[int, int]:
    meta = getattr(response, "usage_metadata", None)
    if not meta:
        return 0, 0
    prompt_t = int(getattr(meta, "prompt_token_count", 0) or 0)
    output_t = int(getattr(meta, "candidates_token_count", 0) or 0)
    return prompt_t, output_t
```

### B. Script Evaluasi Otomatis (`eval_runner.py` — Padanan PHPUnit untuk Prompt/AI)
```python
import asyncio
import json
from pathlib import Path
from llm_service import analyze_ticket_with_gemini


async def run_evaluation(dataset_path: str = "golden_dataset.json") -> None:
    """Mengukur akurasi klasifikasi & kepatuhan schema sebelum deploy perubahan prompt."""
    cases = json.loads(Path(dataset_path).read_text(encoding="utf-8"))
    passed = 0

    for case in cases:
        result = await analyze_ticket_with_gemini(case["ticket_id"], case["body"])
        cat_ok = result.category == case["expected_category"]
        esc_ok = result.requires_human_escalation == case["expected_escalation"]
        is_ok = cat_ok and esc_ok

        if is_ok:
            passed += 1
        else:
            print(
                f"[FAIL] Ticket #{case['ticket_id']}: "
                f"expected=({case['expected_category']}, {case['expected_escalation']}), "
                f"got=({result.category}, {result.requires_human_escalation})"
            )

    total = len(cases)
    accuracy = (passed / total * 100) if total else 0.0
    print(f"\nEvaluation Summary: {passed}/{total} passed ({accuracy:.1f}%)")
    if accuracy < 85.0:
        raise SystemExit("Evaluation failed: akurasi di bawah ambang batas produksi 85%!")


if __name__ == "__main__":
    asyncio.run(run_evaluation())
```

---

## 3. Tugas Praktik (Hands-on Lab 5.2)

1. **Buat Tabel Observability & Cache di MySQL (`ai_lab`):**
   ```sql
   CREATE TABLE IF NOT EXISTS ai_execution_logs (
       id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
       trace_id VARCHAR(64) NOT NULL,
       endpoint VARCHAR(100) NOT NULL,
       model_name VARCHAR(64) NOT NULL,
       prompt_tokens INT UNSIGNED NOT NULL DEFAULT 0,
       output_tokens INT UNSIGNED NOT NULL DEFAULT 0,
       total_tokens INT UNSIGNED NOT NULL DEFAULT 0,
       latency_ms INT UNSIGNED NOT NULL DEFAULT 0,
       status VARCHAR(32) NOT NULL,
       cache_hit TINYINT(1) NOT NULL DEFAULT 0,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       INDEX idx_trace_id (trace_id),
       INDEX idx_created_at (created_at)
   );

   CREATE TABLE IF NOT EXISTS rag_query_cache (
       query_hash CHAR(64) PRIMARY KEY,
       department VARCHAR(50) NOT NULL,
       response_json JSON NOT NULL,
       expires_at DATETIME NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```
2. **Tambahkan Cache + Logging di FastAPI:**
   - Terima header opsional `x_request_id: str | None = Header(default=None)` (jika kosong, generate `str(uuid.uuid4())`).
   - Pada `POST /v1/rag/ask`, cek `rag_query_cache` berdasarkan `sha256(f"{department}:{question.strip().lower()}")` terlebih dahulu. Jika hit dan belum `expires_at`, kembalikan dari cache dan catat `cache_hit=True, prompt_tokens=0, output_tokens=0` di `ai_execution_logs`.
   - Jika miss, panggil RAG, simpan ke `rag_query_cache` (TTL 24 jam), dan catat token + `latency_ms` ke `ai_execution_logs`.
3. **Buat `golden_dataset.json` (minimal 10 kasus uji triage beragam)** dan jalankan `python eval_runner.py`. Pastikan tingkat akurasi mencapai `>= 85%`.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Setiap eksekusi `/v1/triage/analyze` dan `/v1/rag/ask` tercatat di `ai_execution_logs` lengkap dengan `trace_id`, `prompt_tokens`, `output_tokens`, `latency_ms`, dan `cache_hit`.
- [ ] Pertanyaan RAG identik kedua kalinya dilayani dari cache dengan `0` token terpakai (`cache_hit = 1`).
- [ ] `eval_runner.py` berjalan otomatis dan gagal (*exit code non-zero*) jika akurasi turun di bawah threshold `85%` (siap dipasang di CI/CD).

---
**Sebelumnya:** [Bab 5.1: Keamanan AI — Prompt Injection & PII](./bab-01-keamanan-ai-prompt-injection-dan-pii.md) | **Selanjutnya:** [Bab 5.3: Capstone Project End-to-End & Portofolio Siap Kerja](./bab-03-capstone-project-end-to-end-portofolio.md)

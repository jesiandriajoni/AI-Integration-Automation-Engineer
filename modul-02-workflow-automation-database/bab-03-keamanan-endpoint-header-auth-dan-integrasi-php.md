# Modul 2 — Bab 2.3: Mengamankan Endpoint dengan Header Auth, API Key & HMAC

## 1. Konsep Inti & Relevansi di Dunia Kerja

Dalam arsitektur *Hybrid* (PHP + n8n + FastAPI), setiap webhook atau microservice yang terbuka tanpa autentikasi adalah celah finansial dan keamanan yang fatal:
- Siapa saja yang menebak URL webhook `/webhook/batch-triage` dapat memicu ribuan panggilan Gemini dan menguras tagihan API perusahaan Anda.
- Penyerang bisa menyuntikkan data palsu ke tabel `ticket_triage_results` atau memalsukan callback seolah berasal dari n8n/FastAPI.

### Tiga Lapisan Keamanan Integrasi API Internal
1. **Lapisan 1 — Header Auth / Static API Key (`X-API-Key` / `X-Webhook-Secret`):**
   Wajib ada di setiap node `Webhook` n8n (`Authentication: Header Auth`) dan setiap endpoint FastAPI (`Depends(verify_api_key)`).
2. **Lapisan 2 — HMAC-SHA256 Payload Signature (Standar Webhook Industri):**
   Static API Key bisa bocor jika proxy/log tidak sengaja mencatat header, atau jika payload dimodifikasi di tengah jalan. Dengan **HMAC Signature** (seperti webhook Stripe, GitHub, dan Midtrans), pengirim (PHP/n8n) menandatangani *raw request body* menggunakan shared secret, dan penerima (FastAPI/Laravel) memverifikasi bahwa signature cocok sebelum memproses JSON.
3. **Lapisan 3 — Network Isolation & Secret Hygiene:**
   - Di Docker Compose produksi, FastAPI **tidak perlu mempublikasikan `ports`** ke host publik—cukup `expose: ["8000"]` di internal bridge network `ai_internal_net`.
   - Di n8n, jangan pernah menuliskan API key secara *hardcoded* di dalam field JSON/Header node `HTTP Request` (karena ikut terbawa jika Anda ekspor workflow `.json` ke Git!). Selalu simpan di **n8n Credentials -> Header Auth**.

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

### A. Pengirim di PHP (Menandatangani Request dengan HMAC-SHA256)
```php
<?php
// Contoh class client di PHP/Laravel (atau script PHP murni dengan cURL)
function sendSignedAiRequest(string $url, array $payload, string $apiKey, string $hmacSecret): array
{
    $rawJson = json_encode($payload, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR);
    $timestamp = (string) time();

    // Pola anti-replay attack: tanda tangani gabungan "timestamp.rawJson"
    $signedPayload = "{$timestamp}.{$rawJson}";
    $signature = hash_hmac('sha256', $signedPayload, $hmacSecret);

    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => $rawJson,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 15,
        CURLOPT_HTTPHEADER => [
            'Content-Type: application/json',
            "X-API-Key: {$apiKey}",
            "X-Timestamp: {$timestamp}",
            "X-Signature: {$signature}",
        ],
    ]);

    $responseBody = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);

    return ['status' => $httpCode, 'body' => $responseBody];
}
```

### B. Penerima di Python FastAPI (Verifikasi API Key + Timestamp + HMAC)
Perhatikan bahwa untuk memverifikasi HMAC, FastAPI **harus membaca `await request.body()` (bytes mentah)** sebelum Pydantic mem-parsing JSON, karena perubahan 1 spasi saja pada JSON akan mengubah hash HMAC!

```python
import hashlib
import hmac
import os
import secrets
import time
from fastapi import Depends, FastAPI, Header, HTTPException, Request, status

app = FastAPI()


async def verify_signed_request(
    request: Request,
    x_api_key: str = Header(...),
    x_timestamp: str = Header(...),
    x_signature: str = Header(...),
) -> bytes:
    """Memverifikasi API Key, batas kedaluwarsa timestamp (anti-replay), dan HMAC-SHA256."""
    expected_api_key = os.getenv("INTERNAL_API_KEY", "")
    hmac_secret = os.getenv("WEBHOOK_HMAC_SECRET", "")

    # 1. Cek API Key
    if not expected_api_key or not secrets.compare_digest(x_api_key, expected_api_key):
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid API Key")

    # 2. Cek Timestamp (maksimal selisih 5 menit / 300 detik untuk cegah replay attack)
    try:
        req_time = int(x_timestamp)
    except ValueError as exc:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Invalid timestamp") from exc

    if abs(time.time() - req_time) > 300:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Request expired")

    # 3. Hitung ulang HMAC dari raw bytes
    raw_body = await request.body()
    signed_content = f"{x_timestamp}.".encode("utf-8") + raw_body
    expected_sig = hmac.new(
        hmac_secret.encode("utf-8"),
        signed_content,
        hashlib.sha256,
    ).hexdigest()

    if not hmac_secret or not hmac.compare_digest(x_signature, expected_sig):
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid HMAC signature")

    return raw_body
```

### C. Pengamanan di Sisi n8n
1. **Webhook Masuk (Inbound):**
   Pada node `Webhook`, ubah **Authentication** dari `None` menjadi **`Header Auth`**. Buat Credential dengan Name: `X-Webhook-Secret` dan Value: `<random-32-char-secret>`.
2. **HTTP Request Keluar (Outbound ke FastAPI / Laravel):**
   Pada node `HTTP Request`, aktifkan **Authentication -> Generic Credential Type -> Header Auth**, lalu pilih Credential `FastAPI Internal Key` (`X-API-Key`). Jangan tulis key secara manual di tab *Headers*.

---

## 3. Tugas Praktik (Hands-on Lab 2.3)

1. **Kunci Webhook n8n:**
   - Buka workflow `Lab-2.2-Async-Batch-Triage`.
   - Aktifkan **Authentication: Header Auth** (`X-Webhook-Secret`) pada node `Webhook`.
   - Pindahkan `X-API-Key` di node `HTTP Request` ke **n8n Credentials (Header Auth)** agar workflow aman saat diekspor ke JSON.
2. **Tambahkan Endpoint Terproteksi HMAC di FastAPI:**
   - Tambahkan `WEBHOOK_HMAC_SECRET=super-hmac-secret-2026` di `.env` dan `.env.example`.
   - Tambahkan dependency `verify_signed_request` di `main.py` dan pasang pada endpoint `POST /v1/triage/secure-analyze` (parse `raw_body` dengan `TicketInput.model_validate_json(raw_body)`).
3. **Buat Script Pengujian PHP (`test_secure_dispatch.php`):**
   - Buat script PHP CLI menggunakan fungsi `sendSignedAiRequest()` di atas untuk mengirim tiket valid ke `http://127.0.0.1:8000/v1/triage/secure-analyze`.
   - Uji 3 kasus dengan menjalankan `php test_secure_dispatch.php`:
     1. Header & signature valid $\rightarrow$ harus `200 OK` / `202 Accepted`.
     2. Payload diubah 1 huruf setelah signature dibuat (simulasi tampering) $\rightarrow$ harus `401 Invalid HMAC signature`.
     3. Timestamp dibuat mundur 10 menit lalu $\rightarrow$ harus `401 Request expired`.
4. Ekspor workflow `Lab-2.2-Async-Batch-Triage` ke file JSON dan periksa dengan pencarian teks bahwa **tidak ada password DB atau API Key** yang tersimpan di dalam file JSON hasil ekspor tersebut.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Node `Webhook` n8n menolak request tanpa header `X-Webhook-Secret` valid (HTTP `403`).
- [ ] File ekspor JSON workflow n8n bersih dari *hardcoded secrets* (semua kredensial memakai n8n Credentials store).
- [ ] Endpoint FastAPI memverifikasi API Key, batas waktu timestamp (`<= 300s`), dan HMAC-SHA256 menggunakan `secrets.compare_digest` / `hmac.compare_digest`.
- [ ] Script PHP (`test_secure_dispatch.php`) berhasil membuktikan 1 kasus sukses dan 2 skenario serangan (`tampering` & `replay`) tertolak `401`.

---
**Sebelumnya:** [Bab 2.2: Asynchronous Webhook & Batch Processing](./bab-02-asynchronous-webhook-dan-batch-processing.md) | **Lanjut Modul 3:** [Bab 3.1: Ingestion Dokumen SOP & Teknik Chunking Optimal](../modul-03-rag-dan-vector-database/bab-01-ingestion-dan-strategi-chunking-dokumen.md)

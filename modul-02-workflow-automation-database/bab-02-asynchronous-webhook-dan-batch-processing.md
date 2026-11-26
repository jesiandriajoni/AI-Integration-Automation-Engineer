# Modul 2 — Bab 2.2: Menangani Webhook Asynchronous & Batch Processing

## 1. Konsep Inti & Relevansi di Dunia Kerja

Di dunia nyata, proses AI memakan waktu lama: merangkum PDF 20 halaman atau memproses 50 tiket sekaligus bisa memakan waktu **15–90 detik**. Jika aplikasi PHP/Laravel Anda memanggil Webhook n8n secara *synchronous* (menunggu hingga AI selesai baru membalas HTTP), dua bencana akan terjadi:
1. **HTTP Timeout (504 Gateway Timeout):** Nginx, Cloudflare, dan Laravel `Http::timeout(30)` memutus koneksi sebelum AI selesai.
2. **Double Execution:** Client/payment-gateway mengira webhook gagal lalu mengirim ulang request yang sama berkali-kali.

### Pola Standar Produksi: Asynchronous Webhook (Acknowledge-First + Callback)
Sama seperti **Laravel Queue (`dispatch(new AnalyzeBatchJob())` -> langsung return `202 Accepted`)**, di n8n Anda harus memisahkan **penerimaan request** dan **eksekusi berat**:

```text
[Laravel App] --POST /webhook/batch-triage--> [n8n Webhook: Respond Immediately (202 Accepted)]
                                                        |
                                                        v (Berjalan di background)
                                              [MySQL: Ambil N tiket pending]
                                                        |
                                                        v
                                              [Loop Over Items (Batch = 3)]
                                                 |                   ^
                                                 v                   |
                                      [HTTP Request ke FastAPI] -> [Wait 1s]
                                                 | (Selesai semua batch)
                                                 v
                                      [HTTP Request Callback ke Laravel / Log]
```

### Batch Processing & Proteksi Rate Limit
Jika Anda langsung mengirim 100 item dari query MySQL ke node `HTTP Request` tanpa pembatasan, n8n akan menembakkan puluhan request sekaligus dan langsung terkena **HTTP 429 Too Many Requests** dari Gemini API atau kehabisan memori.
Gunakan kombinasi 3 node wajib n8n:
1. **`Loop Over Items` (Split in Batches):** Memecah array besar menjadi potongan kecil (misal 3–5 item per iterasi), mirip `Collection::chunk()` atau `Model::chunk()` di Laravel.
2. **`Wait` Node:** Memberi jeda antar batch (misal 1–2 detik) agar tetap di bawah batas RPM (*Requests Per Minute*) API AI.
3. **Error Handling (`On Error: Continue using error output`):** Jika 1 tiket di batch ke-4 gagal, workflow tidak boleh berhenti total—tiket gagal diarahkan ke jalur error/DLQ, sementara 96 tiket lainnya tetap selesai diproses.

---

## 2. Contoh Kode & Konfigurasi Praktis

### A. Sisi PHP (Laravel Dispatcher & Callback Receiver)
```php
<?php
// 1. Saat user/cron meminta analisis batch: JANGAN tunggu hasil AI
$jobUuid = (string) Str::uuid();

$response = Http::timeout(5)
    ->withHeaders(['X-Webhook-Secret' => config('services.n8n.secret')])
    ->post(config('services.n8n.url') . '/webhook/batch-triage', [
        'batch_uuid' => $jobUuid,
        'limit' => 20,
        'callback_url' => route('api.ai.batch-callback'),
    ]);

// n8n langsung balas 202 dalam < 100ms
if ($response->status() === 202) {
    return response()->json(['message' => 'Diproses di background', 'batch_uuid' => $jobUuid], 202);
}
```

### B. Sisi FastAPI (`BackgroundTasks` untuk Job Internal Ringan)
Jika FastAPI sendiri menerima tugas asinkron langsung dari PHP (tanpa n8n), FastAPI memiliki fitur bawaan `BackgroundTasks`:

```python
from fastapi import BackgroundTasks, Depends, FastAPI, status
from pydantic import BaseModel, Field

app = FastAPI()


class BatchTriggerRequest(BaseModel):
    batch_uuid: str = Field(..., min_length=8)
    ticket_ids: list[int] = Field(..., min_length=1, max_length=100)


async def run_batch_worker(batch_uuid: str, ticket_ids: list[int]) -> None:
    """Worker berjalan di background setelah HTTP 202 dikirim ke client."""
    for ticket_id in ticket_ids:
        # Di sini panggil process_ticket_resilient(...) dari Bab 1.3
        print(f"[{batch_uuid}] Memproses tiket #{ticket_id}...")


@app.post("/v1/triage/batch-async", status_code=status.HTTP_202_ACCEPTED)
async def trigger_batch(
    payload: BatchTriggerRequest,
    background_tasks: BackgroundTasks,
) -> dict[str, str | int]:
    background_tasks.add_task(run_batch_worker, payload.batch_uuid, payload.ticket_ids)
    return {
        "status": "accepted",
        "batch_uuid": payload.batch_uuid,
        "queued_count": len(payload.ticket_ids),
    }
```

> **Catatan Arsitektur:** `FastAPI BackgroundTasks` cocok untuk tugas ringan–menengah dalam satu proses. Untuk ribuan job berat yang butuh *persistence* jika container restart, delegasikan ke **n8n Queue / Redis + Celery/ARQ** (atau Laravel Horizon yang memanggil FastAPI per job).

---

## 3. Tugas Praktik (Hands-on Lab 2.2)

1. **Siapkan Tabel Antrean Tiket Mentah di MySQL (`ai_lab`):**
   ```sql
   CREATE TABLE IF NOT EXISTS raw_support_tickets (
       id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
       customer_tier ENUM('free', 'pro', 'enterprise') NOT NULL DEFAULT 'free',
       body TEXT NOT NULL,
       ai_status ENUM('pending', 'processing', 'done', 'failed') NOT NULL DEFAULT 'pending',
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );

   INSERT INTO raw_support_tickets (customer_tier, body) VALUES
   ('pro', 'Aplikasi error 500 setiap kali klik tombol export CSV sejak pagi.'),
   ('enterprise', 'Tagihan bulan ini dobel terpotong di kartu kredit kami, segera refund!'),
   ('free', 'Bagaimana cara mengganti alamat email akun saya?'),
   ('pro', 'Webhook tidak terkirim ke server staging kami sejak update kemarin.'),
   ('enterprise', 'Akun admin utama terkunci setelah 3 kali salah OTP.');
   ```
2. **Bangun Workflow `Lab-2.2-Async-Batch-Triage` di n8n:**
   - **Node 1 (`Webhook`):**
     - Method: `POST`, Path: `batch-triage`.
     - **Respond:** `Using 'Respond to Webhook' Node` atau `Immediately`? Untuk lab ini pakai **`Immediately`** dengan **Response Code: `202`** dan JSON body `{"status": "accepted", "message": "Batch queued"}` agar langsung membalas client dalam hitungan milidetik.
     *(Catatan: Jika ingin memasukkan `batch_uuid` dinamis ke balasan 202, letakkan node `Respond to Webhook` **di awal** tepat setelah `Webhook` -> `Set` -> `Respond to Webhook`, baru lanjut ke `MySQL`!)*
   - **Node 2 (`MySQL`):** Ambil maksimal 5 baris dengan `WHERE ai_status = 'pending' LIMIT 5`.
   - **Node 3 (`Loop Over Items`):** Set `Batch Size = 2`.
   - **Node 4 (`HTTP Request` ke FastAPI):**
     - `POST http://host.docker.internal:8000/v1/triage/analyze`
     - Header `X-API-Key: dev-secret-key-123`
     - Body: `{"id": {{ $json.id }}, "customer_tier": "{{ $json.customer_tier }}", "body": {{ JSON.stringify($json.body) }}}`
     - Set **Settings -> On Error: `Continue (using error output)`**.
   - **Node 5 (`MySQL Update`):**
     - Cabang sukses -> update `raw_support_tickets` menjadi `ai_status = 'done'`.
     - Cabang error -> update `raw_support_tickets` menjadi `ai_status = 'failed'`.
   - **Node 6 (`Wait`):** Jeda `1 second` sebelum kembali ke `Loop Over Items` untuk batch berikutnya.
   - **Node 7 (Jalur `Done` pada `Loop Over Items`):** Kirim ringkasan hasil via `HTTP Request` ke `https://httpbin.org/post` sebagai simulasi callback ke Laravel.
3. Jalankan trigger via `curl` atau Postman dan ukur waktu respons HTTP `202` (harus `< 500ms`), lalu cek tabel `raw_support_tickets` dan `ticket_triage_results` beberapa detik kemudian.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Request ke Webhook n8n langsung menerima HTTP `202 Accepted` dalam `< 1 detik` tanpa menunggu LLM selesai.
- [ ] Pemrosesan item dibatasi oleh `Loop Over Items` (batch kecil) + `Wait` node untuk menghindari rate limit 429.
- [ ] Kegagalan pada 1 item ditangani di cabang error (status DB menjadi `'failed'`) tanpa menghentikan item lain di batch.
- [ ] Payload dinamis `body` ke JSON HTTP Request di-escape aman (memakai `JSON.stringify(...)`) sehingga karakter tanda kutip atau baris baru di teks tiket tidak merusak JSON.

---
**Sebelumnya:** [Bab 2.1: Koneksi n8n Docker dengan Database & FastAPI](./bab-01-koneksi-n8n-docker-database-dan-fastapi.md) | **Selanjutnya:** [Bab 2.3: Keamanan Endpoint (Header Auth & HMAC)](./bab-03-keamanan-endpoint-header-auth-dan-integrasi-php.md)

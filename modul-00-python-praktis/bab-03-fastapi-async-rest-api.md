# Modul 0 — Bab 0.3: Membangun REST API Ringan & Asynchronous dengan FastAPI

## 1. Konsep Inti & Relevansi di Dunia Kerja

Untuk **AI Microservice** internal yang hanya memiliki beberapa endpoint pemrosesan LLM/dokumen, FastAPI jauh lebih ramping daripada framework fullstack penuh, unggul pada I/O konkuren, dan otomatis menghasilkan dokumentasi interaktif **Swagger UI (`/docs`)** langsung dari model Pydantic Anda.

### Mengapa `async def` Penting di AI Microservice?
Saat PHP memanggil API Gemini via cURL/Guzzle, satu worker PHP-FPM **terkunci (idle)** menunggu 2–10 detik hingga LLM selesai merespons. Dengan `async def` + `httpx.AsyncClient` di FastAPI, saat satu request menunggu I/O jaringan (`await client.post(...)`), event loop Python tetap bisa melayani puluhan request lain secara bersamaan.

### Pemetaan Konsep: Laravel API -> FastAPI

| Konsep Laravel | Padanan FastAPI |
| :--- | :--- |
| `routes/api.php` + `Controller` | `@app.post("/v1/analyze")` + fungsi handler |
| `FormRequest` | Parameter `payload: TicketInput` (otomatis divalidasi!) |
| Middleware Auth (`VerifyApiKey`) | `Depends(verify_api_key)` (Dependency Injection) |
| `abort(401, 'Unauthorized')` | `raise HTTPException(status_code=401, detail="Unauthorized")` |
| `Http::withHeaders(...)->post(...)` | `async with httpx.AsyncClient() as client: await client.post(...)` |
| Postman / L5-Swagger manual | Built-in di `http://localhost:8000/docs` |

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

### Versi PHP (Laravel Controller + Parallel Pool):
```php
<?php
class AiController extends Controller
{
    public function enrich(AnalyzeTicketRequest $request)
    {
        $data = $request->validated();

        $responses = Http::pool(fn ($pool) => [
            $pool->as('sentiment')->post('https://httpbin.org/post', ['text' => $data['subject']]),
            $pool->as('metadata')->get('https://httpbin.org/uuid'),
        ]);

        return response()->json([
            'ticket_id' => $data['ticket_id'],
            'status' => 'processed',
            'uuid' => $responses['metadata']->json('uuid'),
        ]);
    }
}
```

### Versi Python (FastAPI + `httpx` Async):
```python
import asyncio
import os
import secrets
from dotenv import load_dotenv
from fastapi import Depends, FastAPI, Header, HTTPException, status
import httpx
from pydantic import BaseModel, Field

load_dotenv()

app = FastAPI(title="AI Bridge Microservice", version="0.1.0")


class EnrichRequest(BaseModel):
    ticket_id: int = Field(..., ge=1)
    subject: str = Field(..., min_length=5)


class EnrichResponse(BaseModel):
    ticket_id: int
    status: str
    trace_uuid: str


async def verify_api_key(x_api_key: str = Header(..., description="Internal Service Key")) -> str:
    expected_key = os.getenv("INTERNAL_API_KEY", "")
    # secrets.compare_digest mencegah timing attack
    if not expected_key or not secrets.compare_digest(x_api_key, expected_key):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or missing X-API-Key",
        )
    return x_api_key


@app.get("/health")
async def health_check() -> dict[str, str]:
    return {"status": "ok"}


@app.post(
    "/v1/enrich",
    response_model=EnrichResponse,
    dependencies=[Depends(verify_api_key)],
)
async def enrich_ticket(payload: EnrichRequest) -> EnrichResponse:
    async with httpx.AsyncClient(timeout=10.0) as client:
        post_task = client.post("https://httpbin.org/post", json={"text": payload.subject})
        uuid_task = client.get("https://httpbin.org/uuid")

        post_res, uuid_res = await asyncio.gather(post_task, uuid_task)
        post_res.raise_for_status()
        uuid_res.raise_for_status()

    trace_uuid = uuid_res.json().get("uuid", "unknown")
    return EnrichResponse(
        ticket_id=payload.ticket_id,
        status="processed",
        trace_uuid=trace_uuid,
    )
```

> **Aturan Keras Async:** Di dalam handler `async def`, **jangan pernah** memakai library *blocking* seperti `requests` atau `time.sleep()`. Itu membekukan seluruh worker event loop! Selalu pakai `httpx.AsyncClient` dan `asyncio.sleep()`.

---

## 3. Tugas Praktik (Hands-on Lab 0.3)

1. Install FastAPI, Uvicorn, dan `httpx`:
   ```powershell
   uv add fastapi uvicorn httpx
   ```
2. Tambahkan `INTERNAL_API_KEY=dev-secret-key-123` ke `.env` (dan key kosong ke `.env.example`).
3. Buat `main.py` yang mengimpor `TicketInput` dari `schemas.py` (Lab 0.2):
   - `GET /health` (publik) untuk Docker healthcheck.
   - `POST /v1/triage/preview` diproteksi `Depends(verify_api_key)`:
     - Menerima `TicketInput` sebagai request body.
     - Memanggil `https://httpbin.org/uuid` dengan `httpx.AsyncClient` dan menangani `httpx.HTTPError` menjadi `HTTPException(502, ...)`.
     - Mengembalikan JSON berisi `trace_id`, `ticket_id`, `tier`, dan `sanitized_preview` (maksimal 100 karakter).
4. Jalankan server: `uvicorn main:app --reload --port 8000` dan uji 3 skenario (tanpa auth / key salah -> 401/422, body invalid -> 422, valid -> 200) melalui `http://localhost:8000/docs`.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Server berjalan mulus via `uvicorn main:app --reload` dan `/docs` menampilkan skema lengkap.
- [ ] Endpoint bisnis terproteksi `X-API-Key` dengan `secrets.compare_digest`.
- [ ] Tidak ada blocking call (`requests`, `time.sleep`) di dalam handler `async def`.
- [ ] Error upstream dari `httpx` dikembalikan sebagai HTTP `502 Bad Gateway`, bukan crash `500`.

---
**Sebelumnya:** [Bab 0.2: Validasi Data dengan Pydantic](./bab-02-validasi-pydantic.md) | **Selanjutnya:** [Bab 0.4: Pemrosesan Dokumen Mentah](./bab-04-pemrosesan-dokumen-mentah.md)

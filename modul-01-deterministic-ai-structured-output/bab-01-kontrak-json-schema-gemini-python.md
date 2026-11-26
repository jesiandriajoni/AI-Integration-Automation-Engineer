# Modul 1 — Bab 1.1: Memaksa JSON Schema Ketat dengan Gemini SDK & Pydantic

## 1. Konsep Inti & Relevansi di Dunia Kerja

Kesalahan paling umum developer saat pertama kali mengintegrasikan LLM ke sistem produksi adalah mengandalkan *prompting* semata, seperti:
> *"Tolong balas hanya dalam format JSON tanpa teks tambahan."*

Di produksi, pendekatan itu **pasti gagal** secara berkala. LLM tetap bisa menyelipkan pembuka *"Tentu, berikut JSON-nya:"*, membungkus output dengan markdown ````json ... ````, atau mengganti tipe angka `150000` menjadi string `"Rp 150.000"`. Jika aplikasi PHP atau database MySQL Anda menerima data seperti itu, `json_decode()` atau query `INSERT` akan langsung rusak.

Solusi standar industri adalah **Structured Outputs (Constrained Decoding)**: kita mengirimkan **JSON Schema** bersama request API ke LLM. Pada level *token generation*, engine model memblokir token apa pun yang melanggar struktur schema Anda. Hasilnya deterministik secara struktur.

### Pemetaan Konsep: PHP REST Client -> Python `google-genai` + Pydantic
- Di **PHP (Laravel `Http::post`)**, Anda harus menyusun array `responseSchema` OpenAPI/JSON Schema secara manual dalam bentuk associative array bersarang yang rawan typo.
- Di **Python (`google-genai` SDK)**, Anda cukup mengoper class **Pydantic `BaseModel`** langsung ke parameter `response_schema`. SDK otomatis mengubah class Pydantic menjadi JSON Schema, lalu Anda memvalidasi ulang respons `.text` dengan `Model.model_validate_json()` sebagai lapisan pertahanan ganda (*defense-in-depth*).

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

### Versi PHP (Laravel HTTP Client ke Gemini REST API):
```php
<?php
$schema = [
    'type' => 'OBJECT',
    'properties' => [
        'ticket_id' => ['type' => 'INTEGER'],
        'category' => [
            'type' => 'STRING',
            'enum' => ['billing', 'technical', 'account', 'other'],
        ],
        'sentiment_score' => ['type' => 'NUMBER'],
        'requires_human_escalation' => ['type' => 'BOOLEAN'],
        'summary' => ['type' => 'STRING'],
    ],
    'required' => ['ticket_id', 'category', 'sentiment_score', 'requires_human_escalation', 'summary'],
];

$response = Http::timeout(20)->post(
    "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key={$apiKey}",
    [
        'contents' => [['parts' => [['text' => $prompt]]]],
        'generationConfig' => [
            'temperature' => 0.1,
            'responseMimeType' => 'application/json',
            'responseSchema' => $schema,
        ],
    ]
);

$result = json_decode($response->json('candidates.0.content.parts.0.text'), true, 512, JSON_THROW_ON_ERROR);
```

### Versi Python (`google-genai` Async + Pydantic Defense-in-Depth):
```python
import os
from typing import Literal
from dotenv import load_dotenv
from google import genai
from google.genai import types
from pydantic import BaseModel, Field, model_validator

load_dotenv()


class TriageResult(BaseModel):
    ticket_id: int = Field(..., ge=1)
    category: Literal["billing", "technical", "account", "other"]
    sentiment_score: float = Field(..., ge=-1.0, le=1.0, description="Skor -1.0 (sangat marah) s.d 1.0 (puas)")
    requires_human_escalation: bool
    summary: str = Field(..., max_length=200, description="Ringkasan masalah maks 1 kalimat")

    @model_validator(mode="after")
    def enforce_escalation_rule(self) -> "TriageResult":
        if self.sentiment_score <= -0.7 and not self.requires_human_escalation:
            raise ValueError("Sentimen sangat negatif wajib dieskalasi ke manusia.")
        return self


async def analyze_ticket_with_gemini(ticket_id: int, ticket_body: str) -> TriageResult:
    """Memanggil Gemini secara async dengan kontrak JSON Schema dari Pydantic."""
    client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])

    prompt = (
        f"Analisis tiket pelanggan ID #{ticket_id} berikut dan klasifikasikan secara objektif.\n"
        f"Aturan: jika sentiment_score <= -0.7, set requires_human_escalation = true.\n\n"
        f"Isi tiket:\n{ticket_body}"
    )

    # Gunakan client.aio agar non-blocking di dalam FastAPI async def
    response = await client.aio.models.generate_content(
        model="gemini-2.5-flash",
        contents=prompt,
        config=types.GenerateContentConfig(
            temperature=0.1,  # Rendah = lebih deterministik untuk klasifikasi/ekstraksi
            response_mime_type="application/json",
            response_schema=TriageResult,
        ),
    )

    if not response.text:
        raise ValueError("Gemini mengembalikan respons kosong.")

    # Defense-in-depth: validasi ulang JSON string terhadap aturan bisnis Pydantic (@model_validator)
    return TriageResult.model_validate_json(response.text)
```

> **Mengapa tetap perlu `model_validate_json()`?**
> `response_schema` menjamin tipe JSON (misal `float` dan `bool`), tetapi tidak bisa menjalankan logika bisnis lintas-field seperti *"jika `sentiment_score <= -0.7`, maka `requires_human_escalation` wajib `true`"*. Pydantic menangkap pelanggaran aturan bisnis tersebut sebelum data menyentuh database Anda.

---

## 3. Tugas Praktik (Hands-on Lab 1.1)

1. Pasang SDK resmi Google GenAI di proyek `ai-bridge-lab`:
   ```powershell
   uv add google-genai
   ```
2. Tambahkan `GEMINI_API_KEY=...` ke `.env` Anda (dan `GEMINI_API_KEY=` kosong ke `.env.example`).
3. Buat modul `llm_service.py` yang mengimplementasikan fungsi async `analyze_ticket_with_gemini(ticket_id: int, ticket_body: str) -> TriageResult` menggunakan `TriageResult` dari `schemas.py` (Modul 0).
4. Tambahkan endpoint `POST /v1/triage/analyze` di `main.py` (diproteksi `Depends(verify_api_key)`):
   - Input: `TicketInput` (`id`, `customer_tier`, `body`).
   - Output (`response_model=TriageResult`): hasil analisis langsung dari Gemini yang sudah lolos validasi Pydantic.
5. Uji via `/docs` dengan 2 skenario:
   - Tiket keluhan teknis ringan (biasa).
   - Tiket pelanggan sangat marah yang menuntut refund/komplain keras (cek apakah `sentiment_score <= -0.7` dan `requires_human_escalation` bernilai `true`).

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Menggunakan SDK `google-genai` (`from google import genai`) dengan `client.aio.models.generate_content` (non-blocking), bukan SDK lama atau synchronous call di dalam `async def`.
- [ ] `temperature` diset rendah (`0.0` – `0.2`) untuk tugas ekstraksi/klasifikasi terstruktur.
- [ ] `response_mime_type="application/json"` dan `response_schema=TriageResult` aktif.
- [ ] Respons mentah selalu melewati `TriageResult.model_validate_json(response.text)` sebelum dikembalikan ke client.
- [ ] `GEMINI_API_KEY` dimuat dari environment variable dan tidak pernah muncul di git/kode sumber.

---
**Sebelumnya:** [Bab 0.4: Pemrosesan Dokumen Mentah](../modul-00-python-praktis/bab-04-pemrosesan-dokumen-mentah.md) | **Selanjutnya:** [Bab 1.2: Structured Output Parser di n8n](./bab-02-structured-output-parser-n8n.md)

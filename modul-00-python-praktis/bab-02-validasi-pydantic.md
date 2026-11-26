# Modul 0 — Bab 0.2: Validasi Data Ketat dengan Pydantic (Padanan Laravel FormRequest)

## 1. Konsep Inti & Relevansi di Dunia Kerja

Di Laravel, Anda tidak pernah langsung mempercayai `$request->all()` sebelum memasukkannya ke database—Anda memakai `FormRequest`. Di AI Engineering, **data yang tidak bisa dipercaya datang dari dua arah**:
1. **Dari Client / Webhook (PHP / n8n)** menuju microservice Python Anda.
2. **Dari Output LLM (Gemini/OpenAI)** yang bersifat *probabilistik*—LLM bisa mengembalikan `"150000"` alih-alih `150000`, menghilangkan field wajib, atau mengarang field di luar kontrak.

**Pydantic (v2)** adalah standar industri Python untuk menangani kedua hal tersebut. Pydantic membaca **Type Hints** saat runtime untuk memvalidasi, menormalisasi, dan menghasilkan **JSON Schema** standar.

### Pemetaan Konsep: Laravel FormRequest -> Pydantic v2

| Laravel (`FormRequest`) | Pydantic v2 (`BaseModel`) | Fungsi |
| :--- | :--- | :--- |
| `class StoreTicketRequest extends FormRequest` | `class TicketInput(BaseModel):` | Blueprint kontrak data. |
| `rules()` (`'email' => 'required\|email'`) | Type hints + `Field(...)` / `EmailStr` | Aturan tipe, batas min/max, regex, enum. |
| `prepareForValidation()` (`trim`, `strtolower`) | `ConfigDict(str_strip_whitespace=True)` / `@field_validator(..., mode="before")` | Normalisasi input sebelum divalidasi. |
| `$request->validated()` | `model.model_dump()` | Mengambil data bersih yang lolos validasi. |
| `ValidationException` (HTTP 422 JSON) | `ValidationError` (otomatis HTTP 422 di FastAPI) | Detail error per field secara terstruktur. |

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

### Versi PHP (Laravel FormRequest):
```php
<?php
class AnalyzeTicketRequest extends FormRequest
{
    protected function prepareForValidation(): void
    {
        $this->merge([
            'subject' => trim((string) $this->input('subject')),
            'priority' => strtolower((string) $this->input('priority', 'normal')),
        ]);
    }

    public function rules(): array
    {
        return [
            'ticket_id' => ['required', 'integer', 'min:1'],
            'subject'   => ['required', 'string', 'min:5', 'max:150'],
            'priority'  => ['required', 'in:low,normal,high,urgent'],
            'tags'      => ['sometimes', 'array', 'max:5'],
            'tags.*'    => ['string'],
        ];
    }
}
```

### Versi Python (Pydantic v2):
```python
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field, ValidationError, field_validator


class AnalyzeTicketRequest(BaseModel):
    # Otomatis strip spasi & tolak field tak dikenal (extra="forbid")
    model_config = ConfigDict(str_strip_whitespace=True, extra="forbid")

    ticket_id: int = Field(..., ge=1, description="ID tiket dari database MySQL")
    subject: str = Field(..., min_length=5, max_length=150)
    priority: Literal["low", "normal", "high", "urgent"] = "normal"
    tags: list[str] = Field(default_factory=list, max_length=5)

    @field_validator("priority", mode="before")
    @classmethod
    def normalize_priority(cls, value: object) -> object:
        if isinstance(value, str):
            return value.strip().lower()
        return value


if __name__ == "__main__":
    raw_payload = {
        "ticket_id": "42",
        "subject": "  Invoice bulan November tidak muncul  ",
        "priority": " HIGH ",
        "tags": ["billing", "urgent"],
    }

    validated = AnalyzeTicketRequest.model_validate(raw_payload)
    print("Valid dict:", validated.model_dump())

    bad_payload = {"ticket_id": 0, "subject": "Hi", "priority": "critical"}
    try:
        AnalyzeTicketRequest.model_validate(bad_payload)
    except ValidationError as exc:
        print("Validation Errors:", exc.errors())
```

> **Catatan Engineering:** `extra="forbid"` memastikan jika LLM mengembalikan field halusinasi di luar kontrak, validator langsung menolaknya sebagai error.

---

## 3. Tugas Praktik (Hands-on Lab 0.2)

1. Install Pydantic di proyek `ai-bridge-lab`:
   ```powershell
   uv add pydantic
   ```
2. Buat file `schemas.py` berisi dua model Pydantic v2:
   - **`TicketInput`**:
     - `id`: `int` (wajib, `>= 1`)
     - `customer_tier`: `Literal["free", "pro", "enterprise"]` (default `"free"`, normalisasi ke lowercase sebelum validasi)
     - `body`: `str` (wajib, minimal 10 karakter setelah di-strip)
   - **`TriageResult`**:
     - `ticket_id`: `int` (`>= 1`)
     - `category`: `Literal["billing", "technical", "account", "other"]`
     - `sentiment_score`: `float` (`ge=-1.0`, `le=1.0`)
     - `requires_human_escalation`: `bool`
     - `summary`: `str` (maksimal 200 karakter)
     - Tambahkan `@model_validator(mode="after")` untuk memaksa aturan bisnis: jika `sentiment_score <= -0.7`, maka `requires_human_escalation` **wajib** `True` (jika `False`, lempar `ValueError`).
3. Buat `test_schemas.py` untuk menguji 1 kasus valid, 2 kasus gagal, serta mencetak `TriageResult.model_json_schema()`.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Menggunakan sintaks **Pydantic v2** (`ConfigDict`, `@field_validator`, `@model_validator`, `.model_validate()`, `.model_dump()`).
- [ ] Normalisasi lowercase & strip berjalan otomatis sebelum validasi enum/panjang string.
- [ ] Validasi lintas-field (`sentiment_score <= -0.7` memaksa `requires_human_escalation=True`) menolak data tidak konsisten.
- [ ] `TriageResult.model_json_schema()` dapat dicetak tanpa error.

---
**Sebelumnya:** [Bab 0.1: Setup Environment & Jembatan Sintaks](./bab-01-setup-dan-jembatan-sintaks.md) | **Selanjutnya:** [Bab 0.3: FastAPI & Async REST API](./bab-03-fastapi-async-rest-api.md)

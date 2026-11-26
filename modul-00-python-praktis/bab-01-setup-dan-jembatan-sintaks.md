# Modul 0 — Bab 0.1: Setup Environment & Jembatan Sintaks PHP ke Python

## 1. Konsep Inti & Relevansi di Dunia Kerja

Di tim engineering modern yang sudah memiliki sistem utama berbasis PHP (Laravel/CodeIgniter), posisi **AI Integration Engineer** jarang menulis ulang aplikasi web memakai Python. Pola arsitektur produksinya adalah **Hybrid Microservice**:
- **PHP (Laravel/CI) & n8n**: Menangani autentikasi user, transaksi bisnis utama, manajemen relasi SQL, dan orkestrasi workflow.
- **Python (FastAPI)**: Bertindak sebagai **AI Microservice** khusus untuk tugas yang ekosistem PHP-nya lemah atau tidak ada—seperti parsing PDF/OCR kompleks, *chunking*, pemanggilan SDK AI/embedding berkecepatan tinggi, pemrosesan paralel `async`, dan *guardrails*.

### A. Manajemen Environment: `composer` vs `venv` & `uv`
Di PHP, dependensi diisolasi per proyek di folder `vendor/` dan dikunci lewat `composer.json` + `composer.lock`.

Di Python, **secara default `pip install` memasang library ke sistem global**. Jika Proyek A butuh `pydantic v1` dan Proyek B butuh `pydantic v2`, proyek Anda akan rusak (*dependency hell*). Karena itu, standar wajib di industri adalah **Virtual Environment** (folder `.venv` di dalam root proyek—analoginya seperti gabungan binary runtime terisolasi + folder `vendor/`).

Saat ini industri bergerak dari `pip` + `venv` tradisional menuju **`uv`** (package manager Python berbasis Rust yang kecepatannya 10–100x lebih cepat dan menghasilkan `pyproject.toml` + `uv.lock` yang identik secara konsep dengan `composer.json` + `composer.lock`).

### B. Jembatan Mental Model Sintaks Inti (PHP -> Python)

| Konsep | PHP 8+ | Python 3.11+ | Catatan Penting untuk AI Engineering |
| :--- | :--- | :--- | :--- |
| **Blok Kode** | Kurung kurawal `{ ... }` & titik koma `;` | Indentasi **4 spasi** & titik dua `:` (tanpa `;`) | Salah spasi = `IndentationError`. Wajib pakai formatter/linter di IDE. |
| **Array vs List & Dict** | Satu tipe `array` untuk list dan key-value map | Dipisah tegas: **`list`** (`[...]`) dan **`dict`** (`{...}`) | JSON array <-> `list`; JSON object <-> `dict`. Tidak ada lagi bug `[]` ter-serialize jadi `{}` atau sebaliknya. |
| **Null & Null-Safe** | `null`, `$arr['key'] ?? 'default'` | `None`, `d.get('key', 'default')` | Mengakses `d['key']` langsung pada key yang hilang melempar `KeyError` (crash). Selalu pakai `.get()` untuk data eksternal/JSON LLM. |
| **Type Hinting** | Opsional / static+runtime (`string $name`) | **Type Annotations** (`name: str`, `str \| None`) | Di FastAPI/Pydantic, type hint **dibaca saat runtime** untuk membangun JSON Schema AI secara otomatis. |
| **Interpolasi String** | `"Halo $nama"` atau `"{$user['name']}"` | **f-string**: `f"Halo {nama}"` | Standar utama untuk menyusun *prompt template* dinamis. |
| **Transformasi Array** | `array_map()` / `array_filter()` | **List Comprehension**: `[x for x in items if ...]` | Jauh lebih ringkas dan idiomatik saat membersihkan hasil query DB atau chunk teks. |
| **Model Eksekusi I/O** | PHP-FPM: 1 request = 1 worker *blocking* | **`async def` / `await`**: non-blocking I/O | Request ke LLM butuh 2–10 detik. Dengan `async`, 1 worker Python bisa menunggu ratusan respons LLM sekaligus. |
| **Naming Convention** | `camelCase` method/var, `PascalCase` class | `snake_case` fungsi/var, `PascalCase` class | Mengikuti standar PEP 8. |

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

Bayangkan Anda menerima data tiket bantuan pelanggan dari MySQL dan harus memformatnya menjadi payload bersih untuk dikirim ke LLM.

### Versi PHP 8+:
```php
<?php
declare(strict_types=1);

function buildLlmMessages(array $tickets, string $defaultPriority = 'normal'): array
{
    $messages = [];

    foreach ($tickets as $ticket) {
        if (($ticket['status'] ?? '') !== 'open') {
            continue;
        }

        $subject = trim($ticket['subject'] ?? 'Tanpa Subjek');
        $priority = $ticket['priority'] ?? $defaultPriority;

        $messages[] = [
            'role' => 'user',
            'content' => "[Priority: {$priority}] {$subject}",
        ];
    }

    return $messages;
}
```

### Versi Python 3.11+ (Idiomatik & Siap Produksi):
```python
from typing import Any


def build_llm_messages(
    tickets: list[dict[str, Any]],
    default_priority: str = "normal",
) -> list[dict[str, str]]:
    """Menyaring tiket berstatus 'open' dan memformatnya menjadi struktur pesan LLM."""
    messages: list[dict[str, str]] = []

    for ticket in tickets:
        # Sama seperti ($ticket['status'] ?? '') !== 'open'
        if ticket.get("status", "") != "open":
            continue

        # Gunakan `or` untuk fallback jika value-nya None atau string kosong
        raw_subject = ticket.get("subject") or "Tanpa Subjek"
        subject = raw_subject.strip()
        priority = ticket.get("priority") or default_priority

        messages.append(
            {
                "role": "user",
                "content": f"[Priority: {priority}] {subject}",
            }
        )

    return messages


if __name__ == "__main__":
    sample_tickets = [
        {"id": 1, "status": "open", "subject": "  Gagal bayar via VA  ", "priority": "high"},
        {"id": 2, "status": "closed", "subject": "Reset password"},
        {"id": 3, "status": "open", "subject": None},
    ]

    result = build_llm_messages(sample_tickets)
    print(result)
```

> **Jebakan Klasik Developer PHP:** `ticket.get("subject", "Tanpa Subjek")` **hanya** mengembalikan fallback jika key `"subject"` **tidak ada**. Jika key ada namun bernilai `None` (`NULL` dari MySQL), `.get()` tetap mengembalikan `None`, dan `None.strip()` melempar `AttributeError`. Gunakan `ticket.get("subject") or "Tanpa Subjek"`.

---

## 3. Tugas Praktik (Hands-on Lab 0.1)

Kerjakan di folder kerja lokal (misal `ai-bridge-lab`):

1. **Verifikasi Python & Setup `uv`:**
   ```powershell
   python --version
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```
2. **Inisialisasi Proyek Terisolasi:**
   ```powershell
   mkdir ai-bridge-lab
   cd ai-bridge-lab
   uv init
   uv add python-dotenv
   .\.venv\Scripts\activate
   Get-Command python | Select-Object Source
   ```
3. **Konfigurasi Environment & Git Hygiene:**
   - Buat `.env` berisi `AI_SYSTEM_NAME=SupportTriageAssistant` dan `MAX_TICKET_LENGTH=120`.
   - Buat `.env.example` (tanpa nilai sensitif) dan `.gitignore` yang mengabaikan `.venv/`, `.env`, dan `__pycache__/`.
4. **Bangun `payload_builder.py`:**
   - Muat `.env` memakai `load_dotenv()`, konversi `MAX_TICKET_LENGTH` ke `int`.
   - Siapkan minimal 5 tiket dummy (`status` campur `open`/`closed`, `body` `None`/spasi, key `customer_tier` hilang, teks panjang).
   - Buat fungsi `sanitize_text(text: str | None, max_length: int) -> str`.
   - Buat fungsi `build_batch_payload(tickets: list[dict[str, Any]], system_name: str, max_length: int) -> dict[str, Any]` untuk memfilter tiket `open` dengan `body` non-kosong dan mengembalikan dict `{"system": ..., "total_processed": ..., "items": [...]}`.
   - Cetak hasil akhir via `json.dumps(..., indent=2, ensure_ascii=False)`.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] `python` aktif berasal dari dalam `.venv`, terdapat `pyproject.toml` dan `uv.lock`, serta `.venv/` dan `.env` tercantum di `.gitignore`.
- [ ] Seluruh fungsi memiliki parameter type hints dan return type hints, memakai `snake_case`, tanpa titik koma `;`.
- [ ] Tidak ada potensi `KeyError` atau `AttributeError` pada key hilang atau nilai `None`.
- [ ] `AI_SYSTEM_NAME` dan `MAX_TICKET_LENGTH` dibaca dari `.env`, bukan *hardcoded*.
- [ ] Output `python payload_builder.py` adalah JSON valid yang menyaring tiket `closed`/kosong dan memotong teks sesuai `MAX_TICKET_LENGTH`.

---
**Selanjutnya:** [Bab 0.2: Validasi Data Ketat dengan Pydantic](./bab-02-validasi-pydantic.md)

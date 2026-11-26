# Modul 4 — Bab 4.1: Function Calling & Mekanisme Agent Loop

## 1. Konsep Inti & Relevansi di Dunia Kerja

Chatbot RAG (Modul 3) hanya bisa membaca dokumen statis. Namun di perusahaan, pelanggan dan karyawan sering bertanya hal yang sifatnya **dinamis/real-time**:
- *"Apakah pesanan INV-2026-889 sudah dikirim?"* (data ada di MySQL / API Laravel)
- *"Berapa sisa kuota cuti saya bulan ini?"* (data ada di HRIS API)

Untuk menjawab ini, LLM membutuhkan kemampuan **Function Calling (Tool Use)** dan **Agent Loop**.

### Kesalahpahaman Terbesar Pemula tentang Function Calling
**LLM TIDAK PERNAH mengeksekusi kode atau menyentuh database Anda secara langsung.**
Mekanismenya murni pertukaran JSON terstruktur:
1. Anda memberi tahu LLM daftar tool yang tersedia beserta skema parameternya.
2. User bertanya: *"Cek status order INV-2026-889"*.
3. LLM tidak mengarang jawaban—ia mengembalikan instruksi JSON: `call: get_order_status(order_code="INV-2026-889")`.
4. **Kode Python/PHP Anda** yang menerima instruksi itu, memvalidasi izinnya, menjalankan query/API, lalu mengirim balik hasilnya ke LLM (*Tool Response*).
5. LLM membaca hasil tersebut dan merangkai jawaban bahasa manusia yang akurat.

### Mengapa Agent Loop Wajib Dibatasi (`max_iterations`)?
Agent dapat memanggil beberapa tool berurutan (misal: cek user $\rightarrow$ cek order $\rightarrow$ cek kurir). Tanpa batas iterasi, jika satu tool terus gagal atau LLM bingung, loop akan berputar tanpa henti dan menghabiskan kuota token Anda. **Selalu pasang `max_iterations` (misal maks 5 langkah).**

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

### Pemetaan Konsep: PHP Command Dispatcher -> Python Agent Loop
Di PHP, pola ini mirip **Command Bus / Action Dispatcher** di dalam `while ($step < $maxSteps)`:

```php
<?php
// Gambaran konseptual dispatcher di PHP
$toolRegistry = [
    'get_order_status' => fn(array $args) => $orderService->findStatus($args['order_code']),
];

// Saat LLM meminta tool:
$toolName = $llmResponse['tool_call']['name'];
if (!isset($toolRegistry[$toolName])) {
    throw new RuntimeException("Tool tidak diizinkan: {$toolName}");
}
$toolOutput = $toolRegistry[$toolName]($llmResponse['tool_call']['args']);
```

### Versi Python (`google-genai` Manual Audited Agent Loop):
Di produksi, **matikan `automatic_function_calling`** agar kode Anda memegang kendali penuh untuk audit logging, cek izin user, dan pembatasan iterasi.

```python
import os
from typing import Any, Callable
from google import genai
from google.genai import types


# 1. Definisikan Tool dengan Type Hints & Docstring jelas (dibaca LLM sebagai spesifikasi!)
def get_order_status(order_code: str) -> dict[str, Any]:
    """Mengambil status pengiriman terbaru dari sebuah nomor invoice/order.

    Args:
        order_code: Kode order format INV-YYYY-NNN.
    """
    # Simulasi lookup database/API
    mock_db = {
        "INV-2026-889": {"status": "shipped", "courier": "JNE", "resi": "JNE998123"},
        "INV-2026-890": {"status": "pending_payment", "courier": None, "resi": None},
    }
    record = mock_db.get(order_code.strip().upper())
    if not record:
        return {"found": False, "message": f"Order {order_code} tidak ditemukan."}
    return {"found": True, "order_code": order_code.upper(), **record}


TOOL_REGISTRY: dict[str, Callable[..., dict[str, Any]]] = {
    "get_order_status": get_order_status,
}


async def run_support_agent(user_message: str, max_iterations: int = 5) -> dict[str, Any]:
    """Menjalankan Agent Loop terkontrol dengan audit trail tool yang dipanggil."""
    client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])

    contents: list[types.Content] = [
        types.Content(role="user", parts=[types.Part.from_text(text=user_message)])
    ]
    config = types.GenerateContentConfig(
        system_instruction=(
            "Anda adalah Asisten Customer Service. Gunakan tool yang tersedia untuk mengecek "
            "data real-time. Jangan menebak status order tanpa memanggil tool."
        ),
        temperature=0.0,
        tools=[get_order_status],
        # Matikan auto-execution agar kita bisa mengaudit & membatasi iterasi
        automatic_function_calling=types.AutomaticFunctionCallingConfig(disable=True),
    )

    tool_audit_log: list[dict[str, Any]] = []

    for step in range(1, max_iterations + 1):
        response = await client.aio.models.generate_content(
            model="gemini-2.5-flash",
            contents=contents,
            config=config,
        )

        # Jika LLM tidak meminta pemanggilan fungsi lagi -> selesai!
        if not response.function_calls:
            return {
                "answer": response.text or "",
                "steps_used": step,
                "tool_calls": tool_audit_log,
            }

        # Simpan respons model (berisi permintaan function_call) ke riwayat percakapan
        contents.append(response.candidates[0].content)

        # Eksekusi setiap tool yang diminta secara aman via registry whitelist
        tool_response_parts: list[types.Part] = []
        for fc in response.function_calls:
            fn = TOOL_REGISTRY.get(fc.name)
            if fn is None:
                result_data = {"error": f"Tool '{fc.name}' tidak terdaftar/diizinkan."}
            else:
                args = dict(fc.args or {})
                result_data = fn(**args)
                tool_audit_log.append({"step": step, "tool": fc.name, "args": args, "result": result_data})

            tool_response_parts.append(
                types.Part.from_function_response(name=fc.name, response=result_data)
            )

        contents.append(types.Content(role="user", parts=tool_response_parts))

    return {
        "answer": "Maaf, permintaan melebihi batas langkah pemrosesan. Silakan hubungi agen manusia.",
        "steps_used": max_iterations,
        "tool_calls": tool_audit_log,
    }
```

---

## 3. Tugas Praktik (Hands-on Lab 4.1)

1. Buat file `agent_service.py` di `ai-bridge-lab` menggunakan pola `run_support_agent` di atas.
2. Tambahkan minimal **2 tool** yang saling melengkapi:
   - `get_order_status(order_code: str)`
   - `calculate_refund_eligibility(order_code: str, days_since_delivery: int)` (mengembalikan boleh/tidak refund berdasarkan aturan misal maksimal 7 hari).
3. Tambahkan endpoint `POST /v1/agent/chat` di `main.py` (diproteksi `Depends(verify_api_key)`) yang menerima `{"message": "..."}` dan mengembalikan `answer`, `steps_used`, serta `tool_calls`.
4. Uji skenario multi-step lewat `/docs`:
   - *"Cek order INV-2026-889, kalau sudah dikirim 4 hari lalu apakah masih bisa refund?"*
   - Amati di `tool_calls` bahwa Agent memanggil dua tool secara berurutan dan tidak melampaui `max_iterations`.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] `automatic_function_calling` dimatikan sehingga eksekusi tool sepenuhnya dikontrol lewat `TOOL_REGISTRY` (allowlist).
- [ ] Docstring & type hints pada fungsi tool lengkap dan akurat (tanpa info yang menyesatkan LLM).
- [ ] Terdapat guardrail `max_iterations` (misal `5`) untuk mencegah infinite loop dan kebocoran biaya token.
- [ ] Response API menyertakan `tool_calls` (audit trail) sehingga developer/QA bisa melacak keputusan AI.

---
**Sebelumnya:** [Bab 3.3: Chatbot RAG Akurat Tanpa Halusinasi](../modul-03-rag-dan-vector-database/bab-03-chatbot-rag-akurat-tanpa-halusinasi.md) | **Selanjutnya:** [Bab 4.2: Akses Database & API PHP Secara Aman](./bab-02-akses-database-dan-api-php-secara-aman.md)

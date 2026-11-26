# Modul 1 — Bab 1.2: Structured Output Parser di n8n untuk Workflow Produksi

## 1. Konsep Inti & Relevansi di Dunia Kerja

Anda sudah menguasai alur dasar n8n: `Webhook (POST)` $\rightarrow$ `Google Gemini Chat Model` $\rightarrow$ `Respond to Webhook`. Secara default, node LLM di n8n mengembalikan teks bebas di field `$json.text` atau `$json.output`. Jika workflow berikutnya adalah node **MySQL Insert** atau **HTTP Request ke API Laravel**, teks bebas tidak bisa langsung di-mapping ke kolom database.

Untuk membuat workflow n8n siap produksi, Anda wajib memisahkan **reasoning LLM** dan **kontrak output** menggunakan node **`Basic LLM Chain`** (atau `AI Agent`) yang dipasangkan dengan sub-node **`Structured Output Parser`**.

### Dua Mode Structured Output Parser di n8n
1. **Generate from JSON Example** *(Hanya untuk prototipe cepat)*: Anda menempel contoh JSON. Kelemahannya: tidak ada validasi `enum`, panjang string, atau batasan `required` yang ketat.
2. **Define using JSON Schema** *(Standar Produksi)*: Anda mendefinisikan JSON Schema formal (`type`, `enum`, `required`, `additionalProperties: false`). Node ini bekerja persis seperti `FormRequest` / Pydantic di level workflow visual.

### Arsitektur Node di n8n
```text
[Webhook POST]
      |
      v
[Basic LLM Chain]  <--- (Model: Google Gemini Chat Model, Temp: 0.1)
      |            <--- (Output Parser: Structured Output Parser + JSON Schema)
      v
[Edit Fields / Code] (Normalisasi $json.output + guard fallback)
      |
      v
[Respond to Webhook] / [MySQL Node]
```

> **Perilaku Penting n8n:** Saat `Structured Output Parser` aktif, hasil parsing tidak lagi berada di root `$json`, melainkan dibungkus di dalam key **`$json.output`** (contoh: `$json.output.category`, `$json.output.priority`).

---

## 2. Contoh Konfigurasi Praktis & Perbandingan dengan PHP

### A. JSON Schema Ketat untuk Structured Output Parser di n8n
Tempelkan skema ini saat memilih opsi **Schema Type: Define using JSON Schema** di node `Structured Output Parser`:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "intent",
    "urgency",
    "extracted_order_id",
    "needs_human_reply",
    "suggested_reply"
  ],
  "properties": {
    "intent": {
      "type": "string",
      "enum": ["order_status", "refund_request", "technical_bug", "general_question"],
      "description": "Klasifikasi maksud utama pesan pelanggan"
    },
    "urgency": {
      "type": "string",
      "enum": ["low", "medium", "high"],
      "description": "Tingkat urgensi penanganan"
    },
    "extracted_order_id": {
      "type": ["string", "null"],
      "description": "Nomor order seperti INV-12345 jika disebutkan, atau null jika tidak ada"
    },
    "needs_human_reply": {
      "type": "boolean",
      "description": "True jika menyangkut refund, komplain keras, atau butuh pengecekan CS"
    },
    "suggested_reply": {
      "type": "string",
      "description": "Draf balasan singkat berbahasa Indonesia yang sopan, maksimal 2 kalimat"
    }
  }
}
```

### B. Pemetaan Ekspresi n8n vs Kode PHP
Saat meneruskan hasil parser n8n ke `Respond to Webhook` atau HTTP Request ke Laravel:

| Tujuan | Di PHP (Laravel) | Di n8n Expression (`Respond to Webhook` / `Set`) |
| :--- | :--- | :--- |
| Ambil field hasil AI | `$aiResult['intent']` | `{{ $json.output.intent }}` |
| Null-safe fallback | `$aiResult['extracted_order_id'] ?? null` | `{{ $json.output.extracted_order_id ?? null }}` |
| Gabungkan dengan input awal Webhook | `$request->input('ticket_id')` | `{{ $('Webhook').item.json.body.ticket_id }}` |

### C. Kapan Mengaktifkan `Auto-Fix Format`?
Node `Structured Output Parser` memiliki toggle **Auto-Fix Format**. Jika aktif dan output LLM meleset dari schema, n8n otomatis memanggil LLM sekali lagi untuk memperbaiki JSON yang rusak.
- **Kelebihan:** Mengurangi error parsing di alur non-kritis.
- **Konsekuensi:** Menambah latensi 1–3 detik dan biaya 1 request LLM tambahan saat gagal. Selalu set **Temperature = 0.1** pada sub-node `Google Gemini Chat Model` terlebih dahulu agar *first-pass success rate* mendekati 100%.

---

## 3. Tugas Praktik (Hands-on Lab 1.2)

Gunakan instance n8n Docker lokal Anda:
1. Duplikasi workflow Webhook + Gemini yang sudah Anda punya, beri nama `Lab-1.2-Structured-Triage`.
2. Konfigurasi **`Webhook`** (`POST /webhook/triage-ticket`) menerima body JSON:
   ```json
   {
     "ticket_id": 105,
     "customer_name": "Budi",
     "message": "Halo admin, pesanan INV-2026-889 saya sudah 5 hari belum dikirim. Tolong cek atau refund!"
   }
   ```
3. Ganti/sambungkan dengan node **`Basic LLM Chain`**:
   - Prompt (User Message): referensi ke `{{ $json.body.message }}`.
   - System Message: jelaskan peran sebagai Customer Support Triage Assistant dan instruksikan untuk mengisi `extracted_order_id` dengan `null` jika tidak ditemukan nomor order.
   - Aktifkan toggle **Require Specific Output Format**.
4. Pasangkan sub-node **`Google Gemini Chat Model`** (set `Temperature` = `0.1`) dan sub-node **`Structured Output Parser`** menggunakan JSON Schema ketat di Bagian 2.A.
5. Sambungkan ke node **`Respond to Webhook`** (Respond With: `JSON`) yang mengembalikan struktur gabungan:
   ```json
   {
     "status": "ok",
     "ticket_id": {{ $('Webhook').item.json.body.ticket_id }},
     "triage": {{ $json.output }}
   }
   ```
6. Uji dengan `curl` / Postman untuk 2 kasus: pesan yang menyebut nomor invoice, dan pesan umum tanpa nomor invoice.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] `Structured Output Parser` menggunakan **Define using JSON Schema** (bukan JSON Example).
- [ ] `additionalProperties: false` dan daftar `required` terpasang di JSON Schema.
- [ ] Temperature Gemini diset `0.0` – `0.2`.
- [ ] Uji pesan tanpa nomor order menghasilkan `"extracted_order_id": null` (bukan string `"null"` atau mengarang nomor invoice palsu).
- [ ] Response akhir dari Webhook adalah JSON valid tanpa markdown fence (````json`) dan mengandung `ticket_id` asli dari input webhook.

---
**Sebelumnya:** [Bab 1.1: Kontrak JSON Schema Gemini & Pydantic](./bab-01-kontrak-json-schema-gemini-python.md) | **Selanjutnya:** [Bab 1.3: Validasi Database MySQL & Strategi Retry/Fallback](./bab-03-validasi-database-mysql-dan-fallback.md)

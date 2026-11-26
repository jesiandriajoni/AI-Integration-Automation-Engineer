# Modul 3 — Bab 3.3: Membangun Chatbot RAG Akurat Tanpa Halusinasi

## 1. Konsep Inti & Relevansi di Dunia Kerja

Banyak tim mengira setelah `pgvector` mengembalikan 5 chunk lalu dikirim ke Gemini, masalah selesai. Kenyataannya, tanpa guardrail RAG yang ketat, chatbot internal perusahaan masih bisa berhalusinasi:
- Jika user bertanya *"Berapa bonus tahunan direktur?"* dan dokumen SOP tidak memuatnya, `ORDER BY embedding <=> query LIMIT 5` **tetap mengembalikan 5 chunk acak** dengan skor kemiripan rendah (misal `0.31`). Jika chunk lemah itu dikirim ke LLM, LLM bisa menebak atau mengarang jawaban dari pengetahuan umumnya!

### 4 Pilar Chatbot RAG Anti-Halusinasi di Produksi
1. **Similarity Threshold Gate (Penjaga Ambang Kemiripan):**
   Tolak chunk yang nilai `similarity`-nya di bawah ambang batas (misal `< 0.55`). Jika tidak ada satu pun chunk yang lolos threshold, **jangan panggil LLM sama sekali**—langsung balas jawaban penolakan deterministik dan hemat 100% biaya token LLM!
2. **Strict Grounded System Prompt:**
   Paksa LLM hanya menjawab berdasarkan blok `<context>...</context>` dan melarang asumsi di luar teks sumber.
3. **Structured Output + Wajib Sitasi (`Citation Contract`):**
   Gabungkan ilmu Modul 1 (Pydantic `response_schema`) ke dalam RAG: jawaban wajib mengembalikan `answer`, `is_answered_from_context`, dan daftar `citations` (`source_file` + `page_number`). UI Laravel/n8n bisa menampilkan link sumber halaman PDF langsung kepada karyawan.
4. **Hybrid Search (Opsional Lanjutan untuk Kode/Nomor SOP):**
   Pencarian vektor unggul pada sinonim, sedangkan pencarian kata kunci (`tsvector`) unggul pada kode eksak seperti `"SOP-FIN-009"` atau `"Pasal 14B"`. Menggabungkan keduanya menjaga akurasi di dokumen legal/teknis.

---

## 2. Contoh Kode Praktis & Perbandingan Alur dengan PHP

Di aplikasi PHP/Laravel, Anda mungkin menampilkan hasil pencarian SQL seperti daftar artikel. Di FastAPI RAG Service, pipeline `/v1/rag/ask` berjalan seperti ini:

```text
[Pertanyaan User + Department]
        |
        v
[Embed Query (RETRIEVAL_QUERY)]
        |
        v
[pgvector Search (top_k=5, filter department)]
        |
        v
[Filter similarity >= 0.55] ---> (0 chunk lolos?) ---> Return deterministik: "Maaf, tidak ditemukan di SOP."
        | (>= 1 chunk lolos)
        v
[Rakit Prompt Terbatas <context> + Gemini Structured Output (RagAnswer)]
        |
        v
[Return JSON + Citations ke Laravel / n8n]
```

### Implementasi `rag_service.py` (Python + Gemini Structured Output):
```python
import asyncio
import os
from google import genai
from google.genai import types
from pydantic import BaseModel, Field

from vector_store import get_embedding, search_similar_chunks


class Citation(BaseModel):
    source_file: str
    page_number: int


class RagAnswer(BaseModel):
    is_answered_from_context: bool = Field(
        ...,
        description="True hanya jika jawaban ditemukan eksplisit di dalam konteks yang diberikan",
    )
    answer: str = Field(..., description="Jawaban ringkas, akurat, dan faktual berdasarkan konteks")
    citations: list[Citation] = Field(default_factory=list)


async def answer_sop_question(
    question: str,
    department: str = "general",
    min_similarity: float = 0.55,
) -> dict[str, object]:
    """Menjawab pertanyaan SOP secara grounded dengan threshold anti-halusinasi."""
    # 1. Embed query secara non-blocking
    query_vec = await asyncio.to_thread(get_embedding, question, "RETRIEVAL_QUERY")

    # 2. Ambil kandidat dari pgvector
    candidates = await asyncio.to_thread(search_similar_chunks, query_vec, department, 5)

    # 3. Similarity Threshold Gate (hemat token & cegah halusinasi)
    relevant_chunks = [c for c in candidates if float(c["similarity"]) >= min_similarity]
    if not relevant_chunks:
        return {
            "is_answered_from_context": False,
            "answer": "Maaf, informasi yang Anda tanyakan tidak ditemukan dalam dokumen SOP yang tersedia.",
            "citations": [],
            "retrieved_count": 0,
        }

    # 4. Rakit konteks bernomor dengan XML tag yang jelas
    context_blocks = "\n\n".join(
        f"<chunk source='{c['source_file']}' page='{c['page_number']}' similarity='{c['similarity']}'>\n"
        f"{c['content']}\n"
        f"</chunk>"
        for c in relevant_chunks
    )

    system_instruction = (
        "Anda adalah Asisten SOP Internal perusahaan.\n"
        "ATURAN KERAS:\n"
        "1. Jawab HANYA menggunakan fakta dari blok <chunk> yang diberikan.\n"
        "2. DILARANG menggunakan pengetahuan umum di luar konteks atau menebak.\n"
        "3. Jika konteks tidak cukup untuk menjawab pertanyaan, set is_answered_from_context = false "
        "dan katakan informasi tidak tersedia di SOP.\n"
        "4. Sertakan source_file dan page_number yang relevan pada field citations."
    )

    user_prompt = f"Konteks SOP:\n{context_blocks}\n\nPertanyaan Karyawan:\n{question}"

    client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
    response = await client.aio.models.generate_content(
        model="gemini-2.5-flash",
        contents=user_prompt,
        config=types.GenerateContentConfig(
            system_instruction=system_instruction,
            temperature=0.0,  # 0.0 untuk akurasi faktual maksimal
            response_mime_type="application/json",
            response_schema=RagAnswer,
        ),
    )

    parsed = RagAnswer.model_validate_json(response.text)
    return {
        **parsed.model_dump(),
        "retrieved_count": len(relevant_chunks),
    }
```

### Konsumsi di Laravel Controller (PHP)
```php
<?php
// app/Http/Controllers/SopChatController.php
public function ask(Request $request)
{
    $validated = $request->validate([
        'question' => ['required', 'string', 'min:5', 'max:500'],
    ]);

    $response = Http::timeout(20)
        ->withHeaders(['X-API-Key' => config('services.ai_bridge.key')])
        ->post(config('services.ai_bridge.url') . '/v1/rag/ask', [
            'question' => $validated['question'],
            // Ambil department dari user yang sedang login (RBAC!)
            'department' => $request->user()->department ?? 'general',
        ]);

    return response()->json($response->json(), $response->status());
}
```

---

## 3. Tugas Praktik (Hands-on Lab 3.3)

1. Buat `rag_service.py` di `ai-bridge-lab` menggunakan pola `answer_sop_question()` di atas.
2. Tambahkan 2 endpoint baru di `main.py` (keduanya diproteksi `Depends(verify_api_key)`):
   - **`POST /v1/rag/ingest`**: menerima file PDF + parameter `department` (`Form(...)`), mengekstrak halaman (Bab 0.4), melakukan chunking (Bab 3.1), meng-embed dan menyimpan ke `pgvector` (Bab 3.2), lalu mengembalikan jumlah chunk yang diproses.
   - **`POST /v1/rag/ask`**: menerima JSON `{"question": "...", "department": "hr"}` dan mengembalikan hasil `answer_sop_question()`.
3. Uji end-to-end lewat `/docs` atau `curl` dengan 3 skenario wajib:
   - **Tes Fakta Langsung:** Tanya detail aturan spesifik yang ada di PDF SOP Anda $\rightarrow$ cek `is_answered_from_context: true` dan `citations` menunjuk ke nama file + nomor halaman yang benar.
   - **Tes Sinonim / Parafrase:** Ajukan pertanyaan dengan kata yang berbeda dari teks PDF $\rightarrow$ pastikan retrieval tetap menangkap chunk yang tepat.
   - **Tes Anti-Halusinasi (Out-of-Scope):** Tanya hal di luar isi PDF (misal *"Berapa harga saham BBCA hari ini?"* atau *"Siapa CEO Google?"*) $\rightarrow$ pastikan `is_answered_from_context: false` dan chatbot menolak menjawab tanpa mengarang.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Similarity threshold gate aktif: query tidak relevan (`similarity < 0.55`) langsung ditolak tanpa memanggil LLM (nol pemborosan token).
- [ ] `temperature` Gemini diset `0.0` dan memakai `system_instruction` + `RagAnswer` Pydantic schema.
- [ ] Jawaban faktual menyertakan `citations` (`source_file` dan `page_number`) yang sesuai dengan isi PDF asli.
- [ ] Filter `department` diterapkan di level query SQL `pgvector` (bukan setelah data diambil semua ke Python).
- [ ] Pertanyaan di luar cakupan dokumen menghasilkan penolakan bersih (`is_answered_from_context: false`), nol halusinasi.

---
**Sebelumnya:** [Bab 3.2: Embedding & Vector Database](./bab-02-embedding-dan-penyimpanan-pgvector-qdrant.md) | **Lanjut Modul 4:** [Bab 4.1: Function Calling & Mekanisme Agent Loop](../modul-04-ai-agents-function-calling-mcp/bab-01-function-calling-dan-agent-loop.md)

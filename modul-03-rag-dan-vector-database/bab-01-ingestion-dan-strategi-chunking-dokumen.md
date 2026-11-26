# Modul 3 — Bab 3.1: Ingestion Dokumen SOP & Teknik Chunking Optimal

## 1. Konsep Inti & Relevansi di Dunia Kerja

Banyak developer pemula mencoba membuat chatbot dokumen dengan cara menempelkan **seluruh isi PDF SOP (50 halaman)** langsung ke dalam prompt LLM. Di produksi, cara ini gagal karena tiga alasan:
1. **Boros Biaya Token:** Setiap pertanyaan user mengirim ulang 30.000+ token yang sama.
2. **Fenomena *Lost in the Middle*:** Akurasi LLM turun drastis saat harus mencari 1 paragraf kecil di tengah puluhan ribu kata.
3. **Batas Context & Latensi:** Respons melambat dan sering melebihi batas konteks jika dokumen banyak.

Solusinya adalah **Retrieval-Augmented Generation (RAG)**: memecah dokumen menjadi potongan kecil (*chunks*), mencari 3–5 potongan paling relevan, lalu hanya mengirim potongan tersebut ke LLM.

**Aturan Emas RAG:** *70% kualitas jawaban chatbot ditentukan oleh kualitas parsing dan chunking, bukan oleh mahalnya model LLM.*

### Strategi Chunking & Pemetaan dari Dunia PHP/SQL
Di database MySQL/PHP, Anda terbiasa mencari teks dengan `LIKE '%cuti%'` atau `FULLTEXT INDEX` pada tabel artikel. Di RAG, kita memecah artikel/PDF menjadi unit semantik kecil dengan aturan:
1. **Recursive Boundary Splitting:** Jangan memotong teks secara buta per 500 karakter (yang bisa membelah kata/kalimat di tengah). Pecah berurutan berdasarkan batas alami: paragraf (`\n\n`) $\rightarrow$ baris (`\n`) $\rightarrow$ kalimat (`. `) $\rightarrow$ spasi.
2. **Chunk Overlap (10%–20%):** Sisipkan pengulangan 100–150 karakter dari akhir chunk sebelumnya ke awal chunk berikutnya agar konteks kalimat yang melintasi batas chunk tidak terputus.
3. **Metadata Enrichment & Idempotent Hashing:** Setiap chunk wajib membawa metadata (`source_file`, `page`, `department`, `chunk_index`) dan `content_hash` (SHA-256). Jika PDF SOP yang sama di-upload ulang tanpa perubahan, sistem cukup melewati proses embedding agar tidak membuang biaya API.

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

Anda **tidak** wajib langsung menarik framework berat seperti LangChain hanya untuk memotong teks. Chunker produksi sering kali cukup 40–50 baris Python murni yang transparan dan mudah di-debug.

### Versi PHP (Gambaran Naive Chunking yang Bermasalah):
```php
<?php
// Masalah: str_split() memotong kata di tengah & tidak punya overlap konteks
$chunks = str_split($pdfText, 800);
```

### Versi Python (Recursive Boundary Chunker + Overlap + SHA-256 Hash):
```python
import hashlib
from dataclasses import dataclass


@dataclass(frozen=True)
class DocumentChunk:
    doc_id: str
    source_file: str
    page: int
    chunk_index: int
    content: str
    content_hash: str


def split_text_recursive(
    text: str,
    chunk_size: int = 800,
    chunk_overlap: int = 120,
) -> list[str]:
    """Memecah teks berdasarkan batas paragraf/kalimat dengan overlap terkontrol."""
    cleaned = " ".join(text.split()) if "\n\n" not in text else text.strip()
    if len(cleaned) <= chunk_size:
        return [cleaned] if cleaned else []

    separators = ["\n\n", "\n", ". ", " "]
    chunks: list[str] = []
    start = 0
    text_len = len(cleaned)

    while start < text_len:
        end = min(start + chunk_size, text_len)

        if end < text_len:
            # Cari pemisah alami terdekat sebelum batas `end`
            split_pos = -1
            for sep in separators:
                pos = cleaned.rfind(sep, start + int(chunk_size * 0.5), end)
                if pos != -1:
                    split_pos = pos + len(sep)
                    break
            if split_pos != -1:
                end = split_pos

        piece = cleaned[start:end].strip()
        if piece:
            chunks.append(piece)

        if end >= text_len:
            break

        # Mundur sejauh chunk_overlap untuk menjaga kontinuitas konteks
        next_start = max(end - chunk_overlap, start + 1)
        start = next_start

    return chunks


def build_chunks_from_pages(
    pages: list[dict[str, str | int | bool]],
    source_file: str,
    doc_id: str,
) -> list[DocumentChunk]:
    """Mengubah output extract_pdf_pages() (Bab 0.4) menjadi daftar chunk siap embed."""
    results: list[DocumentChunk] = []
    global_idx = 0

    for page_item in pages:
        page_num = int(page_item["page"])
        raw_text = str(page_item["content"])
        if not raw_text.strip():
            continue

        for piece in split_text_recursive(raw_text, chunk_size=800, chunk_overlap=120):
            # Prefix konteks sumber membantu embedding tetap akurat
            contextual_text = f"[Sumber: {source_file} | Halaman {page_num}]\n{piece}"
            digest = hashlib.sha256(contextual_text.encode("utf-8")).hexdigest()
            results.append(
                DocumentChunk(
                    doc_id=doc_id,
                    source_file=source_file,
                    page=page_num,
                    chunk_index=global_idx,
                    content=contextual_text,
                    content_hash=digest,
                )
            )
            global_idx += 1

    return results
```

> **Trik Industri (*Contextual Header*):** Menambahkan `[Sumber: sop_cuti.pdf | Halaman 3]` di awal setiap chunk membuat embedding sekaligus menyimpan identitas dokumen/bab, dan sangat membantu LLM saat membuat sitasi akurat di Bab 3.3.

---

## 3. Tugas Praktik (Hands-on Lab 3.1)

1. Buat modul `chunker.py` di proyek `ai-bridge-lab` Anda berisi `DocumentChunk`, `split_text_recursive`, dan `build_chunks_from_pages`.
2. Siapkan 1 file PDF SOP contoh (bisa buat dokumen 2–3 halaman berisi kebijakan HR/IT seperti aturan cuti, reimbursement, dan reset VPN lalu export ke PDF).
3. Buat endpoint sementara atau script uji `test_chunking.py` yang:
   - Memanggil `extract_pdf_pages()` (dari Bab 0.4) pada PDF tersebut.
   - Memanggil `build_chunks_from_pages()`.
   - Mencetak total chunk, panjang karakter setiap chunk, serta memverifikasi bahwa akhir chunk ke-`i` muncul tumpang tindih di awal chunk ke-`i+1`.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Chunker tidak memotong kata di tengah kalimat jika masih ada batas `. ` atau spasi dalam jendela pencarian.
- [ ] Setiap chunk memiliki `chunk_overlap` sehingga konteks antar batas potongan tidak hilang.
- [ ] Setiap chunk membawa metadata lengkap (`doc_id`, `source_file`, `page`, `chunk_index`, `content_hash`).
- [ ] Halaman kosong atau hasil scan (`needs_ocr=True` tanpa teks) tidak menghasilkan chunk kosong yang mengotori database vektor.

---
**Sebelumnya:** [Bab 2.3: Keamanan Endpoint (Header Auth & HMAC)](../modul-02-workflow-automation-database/bab-03-keamanan-endpoint-header-auth-dan-integrasi-php.md) | **Selanjutnya:** [Bab 3.2: Embedding & Vector Database (pgvector / Qdrant)](./bab-02-embedding-dan-penyimpanan-pgvector-qdrant.md)

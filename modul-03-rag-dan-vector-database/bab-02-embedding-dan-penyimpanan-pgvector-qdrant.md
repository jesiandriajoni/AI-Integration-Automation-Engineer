# Modul 3 — Bab 3.2: Embedding & Penyimpanan ke PostgreSQL (`pgvector`) / Qdrant

## 1. Konsep Inti & Relevansi di Dunia Kerja

Pencarian SQL tradisional (`LIKE '%cuti tahunan%'`) gagal total jika karyawan bertanya dengan kata berbeda seperti *"Berapa jatah hari libur saya?"*.

**Embedding** mengubah teks menjadi array angka desimal (vektor, misal 768 dimensi) yang merepresentasikan **makna semantik**. Teks yang maknanya mirip akan berada berdekatan di ruang vektor meskipun kata-katanya berbeda.

### Pilihan Database Vektor di Industri: `pgvector` vs Qdrant
| Kriteria | PostgreSQL + `pgvector` | Qdrant (Dedicated Vector DB) |
| :--- | :--- | :--- |
| **Kapan Dipilih** | Tim sudah pakai PostgreSQL/Laravel, butuh ACID transaction & `JOIN` langsung ke tabel `users`/`departments`. | Skala jutaan vektor, butuh filtering payload sangat cepat, atau arsitektur vector terpisah dari DB transaksi. |
| **Operasional** | 1 database (cukup image `pgvector/pgvector:pg16`). | Container layanan tambahan (`qdrant/qdrant`). |
| **Hybrid Search** | Native SQL: gabungkan `pgvector` (`<=>`) + PostgreSQL `tsvector` dalam satu query! | Mendukung sparse + dense vectors secara native. |

Untuk transisi PHP/SQL developer menuju skala menengah–besar (hingga jutaan chunk), **PostgreSQL + `pgvector`** adalah pilihan paling pragmatis dan kuat.

### Pemetaan Konsep SQL Biasa -> `pgvector`
- **Kolom Data:** `content TEXT` + `embedding vector(768)`
- **Indeks Pencarian:** B-Tree (`CREATE INDEX ...`) $\rightarrow$ **HNSW** (`CREATE INDEX ... USING hnsw (embedding vector_cosine_ops)`)
- **Operator Jarak:** `WHERE name = 'Budi'` $\rightarrow$ `ORDER BY embedding <=> $1 LIMIT 5` (operator `<=>` adalah **Cosine Distance**; semakin kecil mendekati `0`, semakin mirip! Jadi **Cosine Similarity = `1 - (embedding <=> $1)`**).
- **Pre-Filtering Keamanan (RBAC):** Selalu sertakan `WHERE department = %s` sebelum `LIMIT` agar staf umum tidak pernah mengambil dokumen rahasia HR/Finance!

---

## 2. Contoh Kode Praktis & Konfigurasi Docker

### A. Tambah PostgreSQL `pgvector` ke `docker-compose.yml`
```yaml
  postgres-rag:
    image: pgvector/pgvector:pg16
    container_name: postgres_rag_db
    restart: unless-stopped
    environment:
      POSTGRES_USER: rag_user
      POSTGRES_PASSWORD: RagStrongPassword!2026
      POSTGRES_DB: rag_knowledge
    ports:
      - "5432:5432"
    volumes:
      - pgvector_data:/var/lib/postgresql/data
    networks:
      - ai_internal_net
```

### B. Skema Tabel & Indeks HNSW + Full-Text Search
```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE IF NOT EXISTS sop_chunks (
    id BIGSERIAL PRIMARY KEY,
    doc_id VARCHAR(100) NOT NULL,
    department VARCHAR(50) NOT NULL DEFAULT 'general',
    source_file VARCHAR(255) NOT NULL,
    page_number INT NOT NULL,
    chunk_index INT NOT NULL,
    content TEXT NOT NULL,
    content_hash CHAR(64) NOT NULL UNIQUE,
    -- Dimensi 768 cocok dengan output_dimensionality=768 pada Gemini Embedding
    embedding vector(768) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indeks HNSW untuk pencarian vektor cepat
CREATE INDEX IF NOT EXISTS idx_sop_chunks_embedding_hnsw
    ON sop_chunks USING hnsw (embedding vector_cosine_ops);

-- Indeks tambahan untuk filter departemen & Full-Text Search (Hybrid Search)
CREATE INDEX IF NOT EXISTS idx_sop_chunks_department ON sop_chunks (department);
CREATE INDEX IF NOT EXISTS idx_sop_chunks_fts ON sop_chunks USING gin (to_tsvector('indonesian', content));
```

### C. Python: Generate Embedding Gemini & Upsert/Search di `pgvector`
Perhatikan praktik terbaik Gemini Embedding: gunakan `task_type="RETRIEVAL_DOCUMENT"` saat menyimpan dokumen, dan `task_type="RETRIEVAL_QUERY"` saat user bertanya.

```python
import os
from google import genai
from google.genai import types
import psycopg
from pgvector.psycopg import register_vector


def get_embedding(text: str, task_type: str = "RETRIEVAL_DOCUMENT") -> list[float]:
    """Menghasilkan vektor 768-dimensi menggunakan Gemini Embedding API."""
    client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
    response = client.models.embed_content(
        model="gemini-embedding-001",
        contents=text,
        config=types.EmbedContentConfig(
            task_type=task_type,
            output_dimensionality=768,
        ),
    )
    return list(response.embeddings[0].values)


def get_pg_connection() -> psycopg.Connection:
    conn = psycopg.connect(os.environ["POSTGRES_RAG_DSN"])
    register_vector(conn)  # Mengaktifkan konversi otomatis list[float] <-> tipe vector PostgreSQL
    return conn


def upsert_chunk(
    doc_id: str,
    department: str,
    source_file: str,
    page_number: int,
    chunk_index: int,
    content: str,
    content_hash: str,
    embedding: list[float],
) -> None:
    sql = """
        INSERT INTO sop_chunks
            (doc_id, department, source_file, page_number, chunk_index, content, content_hash, embedding)
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
        ON CONFLICT (content_hash) DO NOTHING
    """
    with get_pg_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                sql,
                (doc_id, department, source_file, page_number, chunk_index, content, content_hash, embedding),
            )
        conn.commit()


def search_similar_chunks(
    query_embedding: list[float],
    department: str,
    top_k: int = 5,
) -> list[dict[str, object]]:
    """Mengambil top_k chunk paling relevan berdasarkan Cosine Similarity."""
    sql = """
        SELECT
            id,
            source_file,
            page_number,
            content,
            1 - (embedding <=> %s::vector) AS similarity
        FROM sop_chunks
        WHERE department IN (%s, 'general')
        ORDER BY embedding <=> %s::vector
        LIMIT %s
    """
    with get_pg_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(sql, (query_embedding, department, query_embedding, top_k))
            rows = cur.fetchall()

    return [
        {
            "id": row[0],
            "source_file": row[1],
            "page_number": row[2],
            "content": row[3],
            "similarity": round(float(row[4]), 4),
        }
        for row in rows
    ]
```

*(Catatan Qdrant: Jika proyek Anda memakai **Qdrant**, alur di Python-nya identik—panggil `get_embedding()`, lalu kirim ke `qdrant_client.upsert(collection_name="sop", points=[PointStruct(id=..., vector=..., payload={...})])` dan `qdrant_client.query_points(...)`.)*

---

## 3. Tugas Praktik (Hands-on Lab 3.2)

1. Tambahkan service `postgres-rag` (`pgvector/pgvector:pg16`) ke `docker-compose.yml` dan jalankan `docker compose up -d postgres-rag`.
2. Jalankan SQL DDL di atas (`CREATE EXTENSION vector`, tabel `sop_chunks`, dan indeks HNSW).
3. Install driver PostgreSQL modern & helper `pgvector` di `ai-bridge-lab`:
   ```powershell
   uv add "psycopg[binary]" pgvector
   ```
   Tambahkan `POSTGRES_RAG_DSN=postgresql://rag_user:RagStrongPassword!2026@127.0.0.1:5432/rag_knowledge` ke `.env` (dan kosongkan kredensialnya di `.env.example`).
4. Buat modul `vector_store.py` berisi `get_embedding`, `upsert_chunk`, dan `search_similar_chunks`.
5. Jalankan script ingestion pada file PDF SOP dari Lab 3.1:
   - Embed semua chunk dan simpan ke `sop_chunks`.
   - Jalankan script ingestion **dua kali berturut-turut** dan pastikan jumlah baris di `sop_chunks` **tidak bertambah ganda** (berkat `ON CONFLICT (content_hash) DO NOTHING`).
   - Uji `search_similar_chunks()` dengan kalimat sinonim (misal di SOP tertulis *"pengajuan cuti tahunan minimal H-7"*, uji dengan pertanyaan *"kapan paling lambat izin libur kerja?"*) dan cek nilai `similarity`-nya.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Container `pgvector/pgvector:pg16` aktif dengan extension `vector` dan indeks `HNSW` terpasang.
- [ ] Dimensi embedding (`768`) konsisten antara konfigurasi `EmbedContentConfig(output_dimensionality=768)` dan definisi kolom `vector(768)`.
- [ ] `task_type` dibedakan antara `"RETRIEVAL_DOCUMENT"` saat ingestion dan `"RETRIEVAL_QUERY"` saat pencarian.
- [ ] Ingestion ulang PDF yang sama bersifat idempoten (`ON CONFLICT (content_hash) DO NOTHING`).
- [ ] Query pencarian selalu menerapkan filter `department` dan mengembalikan skor `similarity` antara `0.0` hingga `1.0`.

---
**Sebelumnya:** [Bab 3.1: Ingestion & Teknik Chunking Optimal](./bab-01-ingestion-dan-strategi-chunking-dokumen.md) | **Selanjutnya:** [Bab 3.3: Chatbot RAG Akurat Tanpa Halusinasi](./bab-03-chatbot-rag-akurat-tanpa-halusinasi.md)

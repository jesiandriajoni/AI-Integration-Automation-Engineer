# Modul 5 — Bab 5.3: Capstone Project End-to-End & Portofolio Siap Kerja

## 1. Konsep Inti & Relevansi di Dunia Kerja

Rekruter dan Engineering Manager untuk posisi **AI Integration & Automation Engineer** tidak menilai Anda dari seberapa banyak tutorial yang Anda tonton, melainkan dari **satu sistem terintegrasi nyata** yang membuktikan Anda bisa menyambungkan sistem web bisnis tradisional dengan AI secara aman, deterministik, dan terukur.

Di bab penutup ini, Anda merakit seluruh modul (Modul 0 – Modul 5) menjadi proyek portofolio utama:
**Enterprise AI Customer Support & Knowledge Automation Hub**.

---

## 2. Spesifikasi Arsitektur Capstone Project

```text
+-----------------------------------------------------------------------+
| 1. Aplikasi PHP (Laravel / PHP Portal)                                |
|    - Form Submit Tiket Pelanggan & Upload PDF SOP                     |
|    - Dashboard Admin: Status Triage, Antrean DLQ, Grafik Biaya Token  |
|    - Internal API (/api/internal/orders/{code}) dilindungi API Key    |
+-----------------------------------------------------------------------+
        | (HMAC-Signed HTTP / Webhook)              ^ (Callback / Query)
        v                                           |
+-----------------------------------------------------------------------+
| 2. n8n Automation Orchestrator (Docker)                               |
|    - Async Webhook (Header Auth -> 202 Accepted)                      |
|    - Scheduled Batch Worker (Loop Over Items + Wait rate-limiter)     |
|    - Escalation Router (Kirim alert Email/Telegram jika urgent)       |
+-----------------------------------------------------------------------+
        | (X-API-Key + X-Request-ID)                | (MCP Streamable HTTP)
        v                                           v
+-----------------------------------------------------------------------+
| 3. FastAPI AI Microservice + FastMCP Server (Python 3.11+)            |
|    - Guardrails: PII Redaction + Anti-Prompt Injection                |
|    - /v1/triage/analyze (Gemini Structured Output + Pydantic + Retry) |
|    - /v1/rag/ingest & /v1/rag/ask (PyMuPDF + Chunker + Cache)         |
|    - /v1/agent/chat & MCP Tools (Scoped Laravel API Lookup + RAG)     |
|    - Observability: Token & Latency Logger                            |
+-----------------------------------------------------------------------+
        |                                           |
        v                                           v
+-------------------------------+       +-------------------------------+
| 4a. MySQL (Laragon / Docker)  |       | 4b. PostgreSQL + pgvector     |
| - raw_support_tickets         |       | - sop_chunks (vector 768)     |
| - ticket_triage_results       |       | - HNSW Index + Dept RBAC      |
| - ai_dead_letter_queue        |       +-------------------------------+
| - ai_execution_logs           |
| - rag_query_cache             |
+-------------------------------+
```

---

## 3. Struktur Repository Portofolio (Standar GitHub Siap Rekruter)

Susun satu repository GitHub bersih dengan struktur berikut agar langsung mudah dipahami interviewer dalam 30 detik:

```text
enterprise-ai-support-hub/
├── docker-compose.yml              # Menjalankan n8n, FastAPI, MCP Server, dan pgvector
├── README.md                       # Diagram arsitektur, cara run, metrik eval, & screenshot
├── .gitignore
├── php-portal/                     # Aplikasi Laravel / PHP (UI + Internal Order API + HMAC client)
│   ├── app/
│   └── ...
├── ai-microservice/                # Proyek Python (uv + FastAPI + Pydantic + MCP + Eval)
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── Dockerfile
│   ├── .env.example
│   ├── main.py
│   ├── schemas.py
│   ├── guardrails.py
│   ├── llm_service.py
│   ├── document_parser.py
│   ├── chunker.py
│   ├── vector_store.py
│   ├── rag_service.py
│   ├── agent_service.py
│   ├── mcp_server.py
│   ├── db_repository.py
│   ├── observability.py
│   ├── eval_runner.py
│   └── golden_dataset.json
├── n8n-workflows/                  # File JSON workflow n8n yang sudah bersih dari hardcoded secret
│   ├── async-batch-triage.json
│   └── mcp-escalation-agent.json
└── sql/
    ├── mysql_init.sql
    └── postgres_pgvector_init.sql
```

### Cara Menjual Proyek Ini di CV & Interview Teknis
Saat ditanya interviewer *"Ceritakan proyek AI yang pernah Anda bangun"*, sampaikan poin arsitektur dan angka terukur, bukan sekadar *"saya buat chatbot pakai Gemini"*:
- *"Saya mengintegrasikan portal PHP/Laravel dengan microservice Python FastAPI dan orkestrasi n8n menggunakan Gemini Structured Outputs + Pydantic v2 untuk triase tiket otomatis dengan akurasi X% pada golden dataset."*
- *"Saya menerapkan webhook asynchronous (`202 Accepted` + HMAC-SHA256 signature), batch rate-limiting di n8n, serta Dead-Letter Queue di MySQL agar nol data hilang saat API LLM rate-limited."*
- *"Untuk chatbot SOP internal, saya membangun pipeline RAG di PostgreSQL `pgvector` dengan filter RBAC departemen, similarity threshold gate, PII redaction, dan query caching yang memangkas biaya token berulang hingga nol."*

---

## 4. Tugas Praktik Akhir (Capstone Build)

1. **Rakit Repository & `docker-compose.yml`:**
   Satukan seluruh komponen lab dari Modul 0–5 ke struktur folder `enterprise-ai-support-hub/` di atas (buat `Dockerfile` ringan berbasis `python:3.11-slim` + `uv` untuk `ai-microservice`).
2. **Selesaikan Alur End-to-End di PHP Portal:**
   - Halaman/endpoint PHP untuk mengirim tiket baru (otomatis men-trigger webhook n8n bertanda tangan / `Header Auth`).
   - Halaman Admin PHP sederhana yang membaca tabel MySQL untuk menampilkan: hasil triage, isi `ai_dead_letter_queue`, serta total token & cache hit rate dari `ai_execution_logs`.
   - Halaman Ask SOP di PHP yang memanggil `POST /v1/rag/ask` dan menampilkan jawaban beserta link sumber file & nomor halaman PDF.
3. **Jalankan Full Smoke Test & Evaluation:**
   - Jalankan `python eval_runner.py` dan catat skor akurasi akhir ke `README.md` repositori portofolio Anda.
   - Uji seluruh alur dari UI PHP $\rightarrow$ n8n $\rightarrow$ FastAPI $\rightarrow$ MySQL/`pgvector` $\rightarrow$ tampil kembali di PHP.
4. **Rapikan Dokumentasi GitHub (`README.md`):**
   Sertakan diagram arsitektur, langkah instalasi lokal (`docker compose up -d`), contoh request/response, serta bagian *Security & Reliability Highlights*.

---

## 5. Kriteria Lulus Akhir (Final Definition of Done)

Anda dinyatakan **Job-Ready** pada jalur kurikulum ini apabila seluruh poin berikut terpenuhi:
- [ ] **Satu Perintah Jalan:** `docker compose up -d` menyalakan n8n, FastAPI, MCP Server, dan PostgreSQL `pgvector` tanpa error.
- [ ] **Deterministic & Resilient:** Output AI selalu tervalidasi Pydantic + JSON Schema; kegagalan upstream masuk ke `ai_dead_letter_queue` tanpa merusak batch.
- [ ] **Keamanan Berlapis:** Webhook n8n pakai `Header Auth`, endpoint sensitif pakai API Key / HMAC-SHA256, agent tools mengunci `user_id` di server (anti-IDOR), PII tersamarkan sebelum ke LLM, dan zero hardcoded secret di seluruh repositori.
- [ ] **Anti-Halusinasi & Terukur:** RAG chatbot menolak pertanyaan di luar dokumen (`is_answered_from_context: false`), mengutip file + halaman akurat, mendukung query cache, mencatat token di `ai_execution_logs`, dan lolos `eval_runner.py` (`>= 85%`).
- [ ] **Portofolio Publik:** Kode tersimpan rapi di GitHub dengan `README.md` profesional yang siap ditunjukkan saat melamar kerja.

---
**Sebelumnya:** [Bab 5.2: Optimasi Biaya Token, Logging & Evaluasi](./bab-02-optimasi-biaya-token-logging-dan-evaluasi.md) | **Kembali ke Indeks:** [README.md](../README.md)

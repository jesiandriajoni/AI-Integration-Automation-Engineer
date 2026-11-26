# Kurikulum Siap Kerja: AI Integration & Automation Engineer (Untuk Fullstack PHP Developer)

Repositori modul pembelajaran berbasis proyek untuk Software Engineer berlatar belakang PHP (Laravel/CodeIgniter, MySQL/PostgreSQL, REST API, Docker) yang bertransisi menjadi **AI Integration & Automation Engineer**.

## Arsitektur Target (Hybrid Production Stack)

```text
+--------------------+       HTTPS + X-API-Key       +-----------------------------+
|  Aplikasi PHP      | ----------------------------> |  FastAPI AI Microservice    |
|  (Laravel / CI)    |                               |  (Python 3.11+, Pydantic)   |
|  Auth, Billing, UI | <---------------------------- |  Parsing, RAG, Guardrails   |
+--------------------+       JSON Tervalidasi        +-----------------------------+
         |                                                         |
         | Webhook / Queue                                         | Embedding & Vector
         v                                                         v
+--------------------+                               +-----------------------------+
|  n8n (Docker)      | ----------------------------> |  PostgreSQL (pgvector) /    |
|  Orkestrasi & Cron |      SQL / Vector Query       |  MySQL + Qdrant             |
+--------------------+                               +-----------------------------+
```

## Peta Jalan Siap Kerja (Modul 0 – Modul 5)

| Modul | Topik & Fokus | Status | Folder |
| :--- | :--- | :--- | :--- |
| **Modul 0** | Python Praktis untuk Developer PHP & AI Microservices (`uv`, Sintaks, Pydantic, FastAPI, Dokumen) | Tersedia | [modul-00-python-praktis](./modul-00-python-praktis/bab-01-setup-dan-jembatan-sintaks.md) |
| **Modul 1** | Deterministic AI & Structured Output (JSON Schema, Gemini SDK, n8n Parser, MySQL Guard & Fallback) | Tersedia | [modul-01-deterministic-ai-structured-output](./modul-01-deterministic-ai-structured-output/bab-01-kontrak-json-schema-gemini-python.md) |
| **Modul 2** | Workflow Automation & Database Integration (n8n Docker + DB, Async Webhook, Batching, Security) | Tersedia | [modul-02-workflow-automation-database](./modul-02-workflow-automation-database/bab-01-koneksi-n8n-docker-database-dan-fastapi.md) |
| **Modul 3** | Retrieval-Augmented Generation (RAG) & Vector DB (Chunking, Embedding, `pgvector`/Qdrant, Anti-Halusinasi) | Tersedia | [modul-03-rag-dan-vector-database](./modul-03-rag-dan-vector-database/bab-01-ingestion-dan-strategi-chunking-dokumen.md) |
| **Modul 4** | AI Agents, Function Calling & MCP (Agent Loop, Akses DB/API PHP Aman, Model Context Protocol) | Tersedia | [modul-04-ai-agents-function-calling-mcp](./modul-04-ai-agents-function-calling-mcp/bab-01-function-calling-dan-agent-loop.md) |
| **Modul 5** | Production Guardrails, Evaluasi & Portofolio Akhir (Prompt Injection, PII, Token Cost, Eval, Capstone E2E) | Tersedia | [modul-05-production-guardrails-evaluasi-capstone](./modul-05-production-guardrails-evaluasi-capstone/bab-01-keamanan-ai-prompt-injection-dan-pii.md) |

## Daftar Bab Tersedia

### Modul 0 — Python Praktis untuk Developer PHP & AI Microservices
1. [Bab 0.1: Setup Environment & Jembatan Sintaks PHP ke Python](./modul-00-python-praktis/bab-01-setup-dan-jembatan-sintaks.md)
2. [Bab 0.2: Validasi Data Ketat dengan Pydantic](./modul-00-python-praktis/bab-02-validasi-pydantic.md)
3. [Bab 0.3: Membangun REST API Ringan & Asynchronous dengan FastAPI](./modul-00-python-praktis/bab-03-fastapi-async-rest-api.md)
4. [Bab 0.4: Pemrosesan Dokumen Mentah (PDF, CSV, dan Gambar)](./modul-00-python-praktis/bab-04-pemrosesan-dokumen-mentah.md)

### Modul 1 — Deterministic AI & Structured Output
1. [Bab 1.1: Memaksa JSON Schema Ketat dengan Gemini SDK & Pydantic](./modul-01-deterministic-ai-structured-output/bab-01-kontrak-json-schema-gemini-python.md)
2. [Bab 1.2: Structured Output Parser di n8n untuk Workflow Produksi](./modul-01-deterministic-ai-structured-output/bab-02-structured-output-parser-n8n.md)
3. [Bab 1.3: Validasi Data Sebelum Masuk MySQL & Strategi Retry/Fallback](./modul-01-deterministic-ai-structured-output/bab-03-validasi-database-mysql-dan-fallback.md)

### Modul 2 — Workflow Automation & Database Integration
1. [Bab 2.1: Koneksi n8n Docker dengan Database & FastAPI Lokal](./modul-02-workflow-automation-database/bab-01-koneksi-n8n-docker-database-dan-fastapi.md)
2. [Bab 2.2: Menangani Webhook Asynchronous & Batch Processing](./modul-02-workflow-automation-database/bab-02-asynchronous-webhook-dan-batch-processing.md)
3. [Bab 2.3: Mengamankan Endpoint dengan Header Auth, API Key & HMAC](./modul-02-workflow-automation-database/bab-03-keamanan-endpoint-header-auth-dan-integrasi-php.md)

### Modul 3 — Retrieval-Augmented Generation (RAG) & Vector Database
1. [Bab 3.1: Ingestion Dokumen SOP & Teknik Chunking Optimal](./modul-03-rag-dan-vector-database/bab-01-ingestion-dan-strategi-chunking-dokumen.md)
2. [Bab 3.2: Embedding & Penyimpanan ke PostgreSQL (`pgvector`) / Qdrant](./modul-03-rag-dan-vector-database/bab-02-embedding-dan-penyimpanan-pgvector-qdrant.md)
3. [Bab 3.3: Membangun Chatbot RAG Akurat Tanpa Halusinasi](./modul-03-rag-dan-vector-database/bab-03-chatbot-rag-akurat-tanpa-halusinasi.md)

### Modul 4 — AI Agents, Function Calling & MCP
1. [Bab 4.1: Function Calling & Mekanisme Agent Loop](./modul-04-ai-agents-function-calling-mcp/bab-01-function-calling-dan-agent-loop.md)
2. [Bab 4.2: Memberi Akses Database & API PHP Secara Aman](./modul-04-ai-agents-function-calling-mcp/bab-02-akses-database-dan-api-php-secara-aman.md)
3. [Bab 4.3: Pengenalan & Implementasi Model Context Protocol (MCP)](./modul-04-ai-agents-function-calling-mcp/bab-03-pengenalan-dan-implementasi-mcp.md)

### Modul 5 — Production Guardrails, Evaluasi & Portofolio Akhir
1. [Bab 5.1: Keamanan AI — Mitigasi Prompt Injection & Penyaringan PII](./modul-05-production-guardrails-evaluasi-capstone/bab-01-keamanan-ai-prompt-injection-dan-pii.md)
2. [Bab 5.2: Optimasi Biaya Token, Logging Eksekusi & Evaluasi AI](./modul-05-production-guardrails-evaluasi-capstone/bab-02-optimasi-biaya-token-logging-dan-evaluasi.md)
3. [Bab 5.3: Capstone Project End-to-End & Portofolio Siap Kerja](./modul-05-production-guardrails-evaluasi-capstone/bab-03-capstone-project-end-to-end-portofolio.md)

## Aturan Pengerjaan Lab
- Buat folder praktik terpisah (misal `ai-bridge-lab/`) agar kode eksperimen Anda tidak bercampur dengan dokumentasi kurikulum ini.
- Jangan lewati **Kriteria Lulus (Definition of Done)** di setiap akhir bab; setiap item mencerminkan standar *code review* di lingkungan kerja nyata.

# Modul 4 — Bab 4.3: Pengenalan & Implementasi Model Context Protocol (MCP)

## 1. Konsep Inti & Relevansi di Dunia Kerja

Bayangkan perusahaan Anda memiliki 3 sistem AI: (1) Chatbot internal di FastAPI, (2) Workflow otomasi di n8n, dan (3) AI Coding Assistant di IDE tim engineering. Jika setiap sistem membutuhkan wrapper khusus untuk mengakses MySQL, RAG `pgvector`, dan API Laravel, Anda harus menulis kode integrasi yang sama berulang kali (*masalah N x M*).

**Model Context Protocol (MCP)** adalah standar terbuka industri (sering disebut *"USB-C untuk AI Tools"*) yang menyelesaikan masalah tersebut:
Anda cukup membangun **1 MCP Server** terstandar, maka seluruh **MCP Client** (n8n `MCP Client Tool`, Python Agent, Claude/IDE) dapat menemukan dan memanggil tool tersebut secara plug-and-play tanpa menulis adapter khusus.

### Tiga Primitif Utama MCP & Padanannya di Web/PHP
| Primitif MCP | Padanan Web / REST API | Fungsi |
| :--- | :--- | :--- |
| **Tools** | `POST /api/actions/...` | Fungsi yang dapat dieksekusi LLM (punya JSON Schema input ketat). |
| **Resources** | `GET /api/resources/...` | Data *read-only* berformat URI (misal `sop://hr/cuti` atau skema tabel). |
| **Prompts** | Blade / Prompt Template | Template instruksi terstandar yang bisa dipanggil ulang oleh client. |

### Transport MCP: `stdio` vs Streamable HTTP
- **`stdio`:** Server berjalan sebagai sub-proses lokal (cocok untuk CLI/IDE di laptop).
- **Streamable HTTP (`http://mcp-server:8080/mcp`):** Server berjalan sebagai layanan network mandiri di Docker—**ini yang Anda pakai saat menghubungkan n8n Docker atau Laravel ke Python MCP Server.**

---

## 2. Contoh Kode Praktis: Membangun MCP Server dengan Python (`FastMCP`)

Package resmi `mcp` menyediakan `FastMCP` yang secara konsep sangat mirip dengan FastAPI: cukup dekorator `@mcp.tool()` dan type hints, skema MCP langsung ter-generate otomatis.

```python
# mcp_server.py
import os
import pymysql
from pymysql.cursors import DictCursor
from mcp.server.fastmcp import FastMCP

# Inisialisasi MCP Server dengan dukungan HTTP untuk integrasi Docker/n8n
mcp = FastMCP("CompanyOperationsMCP", host="0.0.0.0", port=8080)


@mcp.tool()
def get_ticket_triage_summary(ticket_id: int) -> dict[str, object]:
    """Mengambil hasil triage AI untuk satu ticket_id dari database MySQL (read-only).

    Args:
        ticket_id: ID numerik tiket yang tersimpan di tabel ticket_triage_results.
    """
    conn = pymysql.connect(
        host=os.getenv("MYSQL_HOST", "127.0.0.1"),
        port=int(os.getenv("MYSQL_PORT", "3306")),
        user=os.getenv("MYSQL_USER", "n8n_worker"),
        password=os.getenv("MYSQL_PASSWORD", ""),
        database=os.getenv("MYSQL_DATABASE", "ai_lab"),
        cursorclass=DictCursor,
    )
    try:
        with conn.cursor() as cursor:
            cursor.execute(
                """
                SELECT ticket_id, category, sentiment_score, requires_human_escalation, summary
                FROM ticket_triage_results
                WHERE ticket_id = %s
                LIMIT 1
                """,
                (ticket_id,),
            )
            row = cursor.fetchone()
            if not row:
                return {"found": False, "message": f"Hasil triage tiket #{ticket_id} belum tersedia."}
            return {"found": True, **row}
    finally:
        conn.close()


@mcp.resource("system://triage/categories")
def list_triage_categories() -> str:
    """Resource read-only daftar kategori tiket resmi perusahaan."""
    return "Kategori resmi: billing, technical, account, other."


if __name__ == "__main__":
    # Jalankan via Streamable HTTP agar dapat diakses dari n8n Docker / MCP Client
    mcp.run(transport="streamable-http")
```

### Cara Menghubungkan n8n ke MCP Server Ini
Di n8n versi modern, node **`AI Agent`** memiliki sub-node **`MCP Client Tool`**:
1. Tambahkan **`MCP Client Tool`** ke slot *Tools* milik `AI Agent`.
2. Isi **Endpoint**: `http://host.docker.internal:8080/mcp` (atau `http://mcp-server:8080/mcp` jika sesama Docker Compose).
3. Set **Authentication**: gunakan Header Auth / Bearer Token di reverse proxy atau middleware ASGI jika terekspos di jaringan staging/produksi.
4. n8n otomatis mengambil daftar tool (`get_ticket_triage_summary`) beserta parameter JSON Schema-nya tanpa Anda harus mendefinisikan ulang skema di n8n!

---

## 3. Tugas Praktik (Hands-on Lab 4.3)

1. Install SDK resmi MCP di proyek `ai-bridge-lab`:
   ```powershell
   uv add mcp
   ```
2. Buat file `mcp_server.py` seperti contoh di atas, dan tambahkan satu tool kedua: `search_internal_sop(question: str, department: str = "general")` yang memanggil fungsi retrieval `pgvector` Anda dari Modul 3 (`get_embedding` + `search_similar_chunks`).
3. Jalankan MCP Server:
   ```powershell
   python mcp_server.py
   ```
4. **Uji Konektivitas MCP:**
   - **Opsi A (n8n):** Buat workflow `Lab-4.3-MCP-Agent` dengan `Chat Trigger` (atau `Webhook`) $\rightarrow$ `AI Agent` + `Google Gemini Chat Model` + `MCP Client Tool` yang mengarah ke `http://host.docker.internal:8080/mcp`.
   - **Opsi B (MCP Inspector / CLI):** Uji penemuan tool (`list_tools`) dan eksekusi `get_ticket_triage_summary` untuk `ticket_id` yang sudah ada di MySQL.
5. Ajukan pertanyaan gabungan ke Agent: *"Cek hasil triage tiket #200 dan carikan kebijakan SOP terkait masalah itu."* Pastikan Agent memanggil kedua tool dari MCP Server.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] MCP Server berjalan dengan transport `streamable-http` dan mengekspos minimal 2 `@mcp.tool()` serta 1 `@mcp.resource()`.
- [ ] Seluruh query database di dalam MCP tool memakai parameterized SQL (`%s`), bukan string formatting.
- [ ] MCP Client (n8n `MCP Client Tool` atau Inspector) dapat melakukan *auto-discovery* skema parameter tool tanpa konfigurasi manual ulang.
- [ ] Agent berhasil mengeksekusi minimal satu tool MCP dan menggunakan outputnya untuk menjawab pertanyaan user.

---
**Sebelumnya:** [Bab 4.2: Akses Database & API PHP Secara Aman](./bab-02-akses-database-dan-api-php-secara-aman.md) | **Lanjut Modul 5:** [Bab 5.1: Keamanan AI — Prompt Injection & PII](../modul-05-production-guardrails-evaluasi-capstone/bab-01-keamanan-ai-prompt-injection-dan-pii.md)

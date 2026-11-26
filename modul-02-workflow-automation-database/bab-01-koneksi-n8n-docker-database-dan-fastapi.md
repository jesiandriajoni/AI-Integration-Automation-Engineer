# Modul 2 — Bab 2.1: Koneksi n8n Docker dengan Database & FastAPI Lokal

## 1. Konsep Inti & Relevansi di Dunia Kerja

Masalah nomor satu yang dialami developer PHP saat pertama kali menghubungkan **n8n di dalam Docker** ke **MySQL Laragon** atau **FastAPI** di komputer host adalah error `ECONNREFUSED 127.0.0.1:3306`.

Penyebabnya fundamental di arsitektur container:
Di dalam container n8n, `127.0.0.1` atau `localhost` merujuk ke **container n8n itu sendiri**, bukan mesin Windows/Linux host tempat Laragon atau Uvicorn berjalan.

### Peta Jaringan Docker untuk Integrasi Lokal & Staging
1. **n8n (Docker) -> Service di Host Windows (Laragon MySQL / FastAPI lokal):**
   Gunakan hostname **`host.docker.internal`** (bukan `localhost`).
2. **n8n (Docker) -> Service sesama Docker Compose (misal container `fastapi` atau `postgres`):**
   Gunakan **nama service** di `docker-compose.yml` (misal `http://ai-service:8000` atau host `mysql-db`), karena Docker menyediakan DNS internal otomatis dalam satu `networks`.
3. **Hak Akses User MySQL (`'user'@'localhost'` vs `'user'@'%'`):**
   User `root@localhost` di Laragon sering kali hanya mengizinkan koneksi dari loopback lokal. Traffic dari Docker bridge network datang dengan IP gateway Docker (misal `172.18.0.1`), sehingga MySQL menolaknya kecuali user dibuat dengan host `'%'` (atau subnet Docker) dengan hak akses minimal (*least privilege*).

### Pemetaan Konsep: Laravel `.env` -> Docker Compose & n8n Credentials
| Laravel (`.env`) | n8n Docker Compose & Credentials |
| :--- | :--- |
| `DB_HOST=127.0.0.1` | `host.docker.internal` (ke Laragon) atau `db` (ke container) |
| `DB_USERNAME` / `DB_PASSWORD` | Disimpan terenkripsi di **n8n Credentials -> MySQL** |
| `DB::select('... WHERE id = ?', [$id])` | n8n MySQL Node dengan **Query Parameters** (`$1` / `?`), bukan string concatenation |

---

## 2. Contoh Konfigurasi Praktis & Perbandingan dengan PHP

### A. `docker-compose.yml` Standar Hybrid (n8n + FastAPI Microservice)
```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n_orchestrator
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://localhost:5678/
      - GENERIC_TIMEZONE=Asia/Jakarta
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - n8n_data:/home/node/.n8n
    networks:
      - ai_internal_net

  ai-service:
    build: ./ai-bridge-lab
    container_name: fastapi_ai_service
    restart: unless-stopped
    env_file:
      - ./ai-bridge-lab/.env
    ports:
      - "8000:8000" # Di staging/produksi, cukup `expose: ["8000"]` tanpa buka ke publik
    extra_hosts:
      - "host.docker.internal:host-gateway"
    networks:
      - ai_internal_net

volumes:
  n8n_data:

networks:
  ai_internal_net:
    driver: bridge
```

### B. Membuat User MySQL Khusus untuk n8n (Least Privilege)
Jangan pernah memakai akun `root` MySQL di n8n. Buat user khusus yang hanya punya akses ke database `ai_lab`:

```sql
-- Jalankan di MySQL Laragon Anda
CREATE USER IF NOT EXISTS 'n8n_worker'@'%' IDENTIFIED BY 'N8nWorkerStrongPass!2026';
GRANT SELECT, INSERT, UPDATE ON ai_lab.* TO 'n8n_worker'@'%';
FLUSH PRIVILEGES;
```

### C. Query Parameterized di Node MySQL n8n vs PDO PHP
**Di PHP (PDO):**
```php
$stmt = $pdo->prepare('SELECT id, ticket_id, category FROM ticket_triage_results WHERE category = ? LIMIT ?');
$stmt->execute([$category, 10]);
```

**Di n8n (Node `MySQL` -> Operation: `Execute Query`):**
- **Query:**
  ```sql
  SELECT id, ticket_id, category, summary
  FROM ticket_triage_results
  WHERE category = ?
  ORDER BY created_at DESC
  LIMIT 10;
  ```
- **Query Replacement / Parameters (Options -> Query Replacement):**
  `{{ $json.body.category }}`

> **Aturan Keamanan:** Jangan pernah menulis `WHERE category = '{{ $json.body.category }}'` langsung di dalam string SQL n8n. Selalu gunakan `?` dan **Query Replacement** untuk mencegah SQL Injection dari payload webhook/AI.

---

## 3. Tugas Praktik (Hands-on Lab 2.1)

1. Buat user MySQL `n8n_worker`@`%` di Laragon MySQL dengan hak akses hanya `SELECT, INSERT, UPDATE` pada database `ai_lab`.
2. Pastikan service MySQL Laragon mendengarkan koneksi non-loopback (cek `my.ini`: pastikan tidak ada `skip-networking` dan jika perlu `bind-address=0.0.0.0` di lingkungan lokal terpercaya, lalu restart MySQL).
3. Di n8n Docker (`docker-compose.yml`), pastikan `extra_hosts: ["host.docker.internal:host-gateway"]` terpasang.
4. Buat Credential **MySQL** baru di UI n8n:
   - Host: `host.docker.internal`
   - Database: `ai_lab`
   - User: `n8n_worker`
   - Port: `3306`
   - Klik **Test** hingga muncul status koneksi berhasil.
5. Buat workflow `Lab-2.1-DB-and-FastAPI-Bridge`:
   - `Manual Trigger` -> Node `MySQL` (Execute Query `SELECT COUNT(*) AS total FROM ticket_triage_results`) -> Node `HTTP Request` (`GET http://host.docker.internal:8000/health`).
   - Pastikan kedua node berjalan sukses saat dijalankan dari dalam n8n Docker.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] Credential MySQL di n8n menggunakan user terdedikasi (`n8n_worker`) dengan hak akses terbatas ke `ai_lab.*`, bukan `root`.
- [ ] Koneksi n8n Docker ke MySQL host dan FastAPI host berjalan memakai `host.docker.internal` tanpa error `ECONNREFUSED`.
- [ ] Seluruh query dinamis di node MySQL n8n menggunakan placeholder `?` / Query Replacement (anti-SQL injection).
- [ ] Endpoint `/health` FastAPI berhasil merespons `{"status": "ok"}` ketika dipanggil oleh node `HTTP Request` n8n.

---
**Sebelumnya:** [Bab 1.3: Validasi Database MySQL & Fallback](../modul-01-deterministic-ai-structured-output/bab-03-validasi-database-mysql-dan-fallback.md) | **Selanjutnya:** [Bab 2.2: Asynchronous Webhook & Batch Processing](./bab-02-asynchronous-webhook-dan-batch-processing.md)

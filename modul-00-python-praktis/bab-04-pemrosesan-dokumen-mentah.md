# Modul 0 — Bab 0.4: Pemrosesan Dokumen Mentah (PDF, CSV, dan Gambar)

## 1. Konsep Inti & Relevansi di Dunia Kerja

Sebelum membangun **RAG (Modul 3)** atau ekstraksi invoice otomatis, Anda harus berhadapan dengan data perusahaan yang tidak berbentuk JSON: file **PDF SOP**, ekspor **CSV**, dan **foto/scan dokumen**.

Di Python AI Microservice, pola kerja pemrosesan file upload yang aman di produksi selalu mengikuti 4 langkah:
1. Terima file upload lewat FastAPI (`UploadFile`).
2. **Validasi ukuran file dan format/ekstensi lebih dulu** (mencegah OOM / DoS).
3. Ekstrak teks mentah langsung di memori (`bytes`) tanpa meninggalkan file sampah di disk.
4. Deteksi *edge case*: misalnya PDF hasil *scan* (gambar di dalam PDF) yang menghasilkan teks kosong, lalu tandai agar diteruskan ke jalur **Vision LLM / OCR**.

---

## 2. Contoh Kode Praktis & Perbandingan dengan PHP

### A. Ekstraksi PDF Berbasis Teks (`PyMuPDF` / `fitz`)
Di PHP (`smalot/pdfparser`), teks sering tercampur antar kolom. `PyMuPDF` (`fitz`) cepat karena berbasis C dan memudahkan deteksi halaman scan.

```python
import fitz  # dari package pymupdf


def extract_pdf_pages(pdf_bytes: bytes) -> list[dict[str, str | int | bool]]:
    """Mengekstrak teks per halaman dan menandai halaman yang kemungkinan hasil scan."""
    pages_data: list[dict[str, str | int | bool]] = []

    with fitz.open(stream=pdf_bytes, filetype="pdf") as doc:
        for index, page in enumerate(doc, start=1):
            text = page.get_text("text").strip()
            pages_data.append(
                {
                    "page": index,
                    "char_count": len(text),
                    "needs_ocr": len(text) < 20,
                    "content": text,
                }
            )

    return pages_data
```

### B. Streaming CSV Secara Aman (Stdlib `csv` vs `fgetcsv` PHP)
```python
import csv
import io


def parse_csv_preview(csv_bytes: bytes, max_rows: int = 50) -> dict[str, object]:
    """Membaca CSV (termasuk UTF-8 BOM dari Excel) dengan batas jumlah baris aman."""
    text_stream = io.StringIO(csv_bytes.decode("utf-8-sig"))
    reader = csv.DictReader(text_stream)

    rows: list[dict[str, str]] = []
    for idx, row in enumerate(reader):
        if idx >= max_rows:
            break
        clean_row = {
            (k.strip() if k else "unknown"): (v.strip() if v else "")
            for k, v in row.items()
        }
        rows.append(clean_row)

    return {
        "columns": reader.fieldnames or [],
        "sampled_rows": len(rows),
        "rows": rows,
    }
```

### C. Persiapan Gambar untuk Vision LLM (Gemini / GPT)
Pola modern untuk foto struk atau scan adalah memvalidasi dan mengecilkan resolusi gambar dengan `Pillow` (untuk hemat biaya token) lalu meng-encode ke `base64`.

```python
import base64
import io
from PIL import Image


def prepare_image_for_vision(image_bytes: bytes, max_dimension: int = 1280) -> dict[str, str | int]:
    """Memvalidasi gambar, mengecilkan dimensi berlebih, dan menghasilkan base64 JPEG."""
    with Image.open(io.BytesIO(image_bytes)) as img:
        if img.mode in ("RGBA", "P"):
            img = img.convert("RGB")

        img.thumbnail((max_dimension, max_dimension))

        buffer = io.BytesIO()
        img.save(buffer, format="JPEG", quality=85, optimize=True)
        encoded = base64.b64encode(buffer.getvalue()).decode("utf-8")

        return {
            "mime_type": "image/jpeg",
            "width": img.width,
            "height": img.height,
            "base64_preview": encoded[:60] + "...",
            "base64_length": len(encoded),
        }
```

---

## 3. Tugas Praktik (Hands-on Lab 0.4)

1. Install dependensi dokumen (`python-multipart` wajib di FastAPI untuk `UploadFile`):
   ```powershell
   uv add pymupdf pillow python-multipart
   ```
2. Buat `document_parser.py` berisi tiga fungsi di atas (`extract_pdf_pages`, `parse_csv_preview`, `prepare_image_for_vision`).
3. Tambahkan endpoint `POST /v1/documents/extract` di `main.py` (diproteksi `Depends(verify_api_key)`):
   - Terima `file: UploadFile = File(...)`.
   - Tolak dengan HTTP `413` jika ukuran `> 5 * 1024 * 1024` bytes (5MB).
   - Routing berdasarkan ekstensi (`.pdf`, `.csv`, `.png`/`.jpg`/`.jpeg`), dan kembalikan HTTP `415` untuk format lain.
   - Bungkus parsing dengan `try ... except Exception` untuk mengembalikan HTTP `400` jika file korup.
4. Uji endpoint melalui `/docs` dengan 1 PDF, 1 CSV, dan 1 gambar JPG/PNG.

---

## 4. Kriteria Lulus (Definition of Done)

- [ ] `python-multipart` terpasang di `pyproject.toml`.
- [ ] Pembacaan file dilakukan di memori (`bytes`) tanpa menulis file sementara di disk.
- [ ] PDF dengan teks minim otomatis ditandai `needs_ocr: true`.
- [ ] CSV dengan UTF-8 BOM tidak menghasilkan karakter `\ufeff` di nama kolom.
- [ ] Gambar besar di-resize proporsional sebelum di-encode ke base64.
- [ ] Format tak dikenal ditolak dengan HTTP `415` dan file `> 5MB` ditolak dengan HTTP `413`.

---
**Sebelumnya:** [Bab 0.3: FastAPI & Async REST API](./bab-03-fastapi-async-rest-api.md) | **Lanjut Modul 1:** [Bab 1.1: Kontrak JSON Schema Gemini & Pydantic](../modul-01-deterministic-ai-structured-output/bab-01-kontrak-json-schema-gemini-python.md)

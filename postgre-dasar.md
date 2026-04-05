Bagus—ini cara yang sangat tepat: **langsung praktik PostgreSQL dalam konteks arsitektur nyata (kos, toko, hospital)**, bukan sekadar teori 👍

Saya bantu buatkan **alur pengajaran bertahap + praktik Docker Compose** supaya nyambung dengan materi sebelumnya (ERD → tabel → API).

---

# 🔷 1. Tujuan Pembelajaran (biar jelas ke anak)

Sebelum mulai, framing dulu:

> “Kita tidak belajar PostgreSQL, tapi kita belajar **menyimpan data aplikasi nyata** menggunakan PostgreSQL”

Gunakan 3 domain yang sudah kamu pakai:

* 🏠 Sistem Kos
* 🛒 Toko Online
* 🏥 Hospital / SIMRS

---

# 🔷 2. Konsep Dasar yang Dikenalkan (ringan dulu)

Jangan langsung SQL kompleks. Mulai dari:

### Level 1 (Wajib paham)

* Apa itu database
* Table = seperti Excel
* Row = data
* Column = field
* Primary Key
* Relasi (1-1, 1-N, N-N)

👉 Hubungkan ke:

* Kos → kamar & penghuni
* Toko → produk & order
* Hospital → pasien & rekam medis

---

# 🔷 3. Kenapa Docker Compose? (ini penting dijelaskan)

Supaya mindset mereka benar:

> “Di dunia kerja, database tidak di-install manual, tapi dijalankan sebagai service”

Manfaat:

* Mudah setup
* Konsisten
* Bisa dipakai untuk backend (Flask/FastAPI kamu)

---

# 🔷 4. Praktik 1: Jalankan PostgreSQL dengan Docker Compose

## 📄 docker-compose.yml (paling sederhana)

```yaml
version: '3.8'

services:
  db:
    image: postgres:15
    container_name: postgres_kelas
    restart: always
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
      POSTGRES_DB: belajar_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## ▶️ Jalankan

```bash
docker compose up -d
```

---

## 🔍 Cek

```bash
docker ps
```

---

## 🔗 Connect ke DB

Bisa pakai:

* DBeaver (recommended untuk pemula)
* TablePlus
* atau CLI:

```bash
docker exec -it postgres_kelas psql -U admin -d belajar_db
```

---
```
Use Case → ERD → Docker PostgreSQL → Table → Insert → Query → API
```

---

cara kokensi ke database dari DBeaver:
1. Buka DBeaver
2. Klik "New Database Connection"
3. Pilih "PostgreSQL"
4. Isi host: localhost, port: 5432, database: belajar_db, username
: admin, password: admin123
5. Test Connection → Finish




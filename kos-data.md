# 📚 Modul Belajar: Database Sistem Kos-Kosan
### Untuk Siswa SMA — Alur: Use Case → ERD → PostgreSQL → Table → Insert → Query → API

---

## 🗺️ Peta Belajar (Baca Ini Dulu!)

```
[1] Use Case      →   Apa masalah yang diselesaikan?
[2] ERD           →   Gambar struktur datanya
[3] Setup DB      →   Jalankan PostgreSQL via Docker
[4] CREATE TABLE  →   Ubah ERD jadi tabel nyata
[5] INSERT        →   Isi data ke tabel
[6] SELECT        →   Ambil & analisis data
[7] JOIN          →   Gabungkan antar tabel
[8] Latihan       →   Praktik mandiri
[9] Ujian         →   Evaluasi kemampuan
[10] Ke API       →   Jembatan ke backend
```

> **Prinsip utama:** Kita tidak sedang belajar SQL. Kita sedang belajar **menyimpan & mengelola data aplikasi nyata**.

---

---

# BAGIAN 1 — USE CASE & ERD

---

## 🏠 1.1 Konteks: Sistem Kos-Kosan

Bayangkan kamu punya kos dengan 5 kamar. Setiap bulan ada penyewa yang masuk & keluar. Kamu butuh sistem untuk:

| Pertanyaan Owner Kos         | Jawaban dari Database                |
|------------------------------|--------------------------------------|
| Kamar mana yang kosong?      | Query tabel `sewa` + `kamar`         |
| Siapa penghuni kamar A1?     | JOIN `sewa` + `penyewa`              |
| Berapa pendapatan bulan ini? | SUM dari tabel `sewa` + `pembayaran` |
| Kamar paling laris?          | GROUP BY + COUNT + ORDER BY          |

---

## 📐 1.2 ERD (Entity Relationship Diagram)

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   PENYEWA   │         │    SEWA     │         │    KAMAR    │
│─────────────│         │─────────────│         │─────────────│
│ id_penyewa  │◄────────│ id_penyewa  │         │  id_kamar   │
│ nama        │  1   N  │ id_kamar    │──────►  │ nomor_kamar │
│ no_hp       │         │ bulan       │  N   1  │ tipe        │
│ email       │         │ tahun       │         │ harga       │
└─────────────┘         │ status      │         └─────────────┘
                        │ tgl_bayar   │
                        └─────────────┘
```

**Cara baca ERD:**
- `PENYEWA` bisa menyewa BANYAK kali → **1 : N** ke `SEWA`
- `KAMAR` bisa disewa BANYAK kali (beda bulan) → **1 : N** ke `SEWA`
- `SEWA` adalah tabel **perantara** (jembatan) antara penyewa dan kamar

---

## 💡 1.3 Analogi untuk Anak SMA

| Konsep Database | Analogi Nyata                        |
|-----------------|--------------------------------------|
| Database        | Lemari arsip kantor kos              |
| Table           | Tiap laci = satu jenis data          |
| Row (baris)     | Satu lembar kertas = satu data       |
| Column (kolom)  | Kolom di formulir (nama, alamat...)  |
| Primary Key     | Nomor KTP — unik, tidak boleh sama   |
| Foreign Key     | Nomor KTP yang ditulis di formulir lain |
| UNIQUE          | Aturan: 1 kamar hanya 1 penyewa/bulan |

---

---

# BAGIAN 2 — SETUP DATABASE

---

## 🐳 2.1 Jalankan PostgreSQL (Docker Compose)

Pastikan sudah menjalankan:

```bash
cd /home/sultan/fast/fast-desain
docker compose up -d
```

Cek berjalan:

```bash
docker ps
```

Harus ada container `postgres_kelas` dan `pgadmin_kelas` dengan status `Up`.

---

## 🔗 2.2 Koneksi via DBeaver

1. Buka **DBeaver**
2. Klik **New Database Connection** → pilih **PostgreSQL**
3. Isi koneksi:

| Field    | Value        |
|----------|--------------|
| Host     | `localhost`  |
| Port     | `5432`       |
| Database | `belajar_db` |
| Username | `admin`      |
| Password | `admin123`   |

4. Klik **Test Connection** → **Finish**

---

## 🌐 2.3 Alternatif: pgAdmin (Browser)

Buka browser → `http://localhost:8080`

| Field    | Value                |
|----------|----------------------|
| Email    | `admin@belajar.com`  |
| Password | `admin123`           |

Tambah server:
- **Host:** `db`
- **Port:** `5432`
- **Database:** `belajar_db`
- **Username:** `admin`
- **Password:** `admin123`

> ⚠️ Host diisi `db` (bukan localhost) karena pgAdmin dan PostgreSQL berada dalam satu Docker network.

---

---

# BAGIAN 3 — CREATE TABLE

---

## 🧱 3.1 Tipe Data yang Dipakai (Pelajari Dulu)

| Tipe Data      | Artinya                                | Contoh                  |
|----------------|----------------------------------------|-------------------------|
| `SERIAL`       | Angka otomatis naik (auto increment)   | 1, 2, 3, 4 ...          |
| `VARCHAR(n)`   | Teks dengan maksimal n karakter        | 'Budi', 'A1'            |
| `INT`          | Angka bulat                            | 1, 12, 2026             |
| `NUMERIC(p,s)` | Angka desimal (untuk uang)             | 750000.00               |
| `DATE`         | Tanggal                                | 2026-01-15              |
| `TEXT`         | Teks panjang tanpa batas               | catatan, deskripsi      |

---

## 📋 3.2 Buat Tabel (Jalankan di SQL Editor DBeaver)

```sql
-- ==========================
-- TABEL: penyewa
-- ==========================
CREATE TABLE penyewa (
    id_penyewa  SERIAL PRIMARY KEY,
    nama        VARCHAR(100) NOT NULL,
    no_hp       VARCHAR(15),
    email       VARCHAR(100)
);

-- ==========================
-- TABEL: kamar
-- ==========================
CREATE TABLE kamar (
    id_kamar    SERIAL PRIMARY KEY,
    nomor_kamar VARCHAR(10)   NOT NULL UNIQUE,
    tipe        VARCHAR(20)   NOT NULL DEFAULT 'standar',
    harga       NUMERIC(10,2) NOT NULL
);

-- ==========================
-- TABEL: sewa (tabel relasi)
-- ==========================
CREATE TABLE sewa (
    id_sewa     SERIAL PRIMARY KEY,
    id_penyewa  INT NOT NULL,
    id_kamar    INT NOT NULL,
    bulan       INT NOT NULL CHECK (bulan BETWEEN 1 AND 12),
    tahun       INT NOT NULL CHECK (tahun >= 2020),
    status      VARCHAR(10) NOT NULL DEFAULT 'pending'
                CHECK (status IN ('pending', 'lunas')),
    tgl_bayar   DATE,

    CONSTRAINT fk_penyewa
        FOREIGN KEY (id_penyewa) REFERENCES penyewa(id_penyewa)
        ON DELETE RESTRICT,

    CONSTRAINT fk_kamar
        FOREIGN KEY (id_kamar) REFERENCES kamar(id_kamar)
        ON DELETE RESTRICT,

    CONSTRAINT unique_kamar_per_bulan
        UNIQUE (id_kamar, bulan, tahun)
);
```

---

## 🔍 3.3 Penjelasan Setiap Constraint

```sql
-- PRIMARY KEY → identitas unik tiap baris (seperti nomor KTP)
id_penyewa SERIAL PRIMARY KEY

-- NOT NULL → kolom wajib diisi, tidak boleh kosong
nama VARCHAR(100) NOT NULL

-- UNIQUE → nilai tidak boleh sama di seluruh tabel
nomor_kamar VARCHAR(10) UNIQUE

-- DEFAULT → nilai otomatis kalau tidak diisi
tipe VARCHAR(20) DEFAULT 'standar'

-- CHECK → aturan nilai yang diperbolehkan
bulan INT CHECK (bulan BETWEEN 1 AND 12)

-- FOREIGN KEY → menghubungkan ke tabel lain
FOREIGN KEY (id_penyewa) REFERENCES penyewa(id_penyewa)

-- UNIQUE gabungan → kombinasi 2 kolom harus unik
UNIQUE (id_kamar, bulan, tahun)
-- artinya: 1 kamar hanya boleh 1 penyewa per bulan
```

---

## ✅ 3.4 Cek Tabel Berhasil Dibuat

Setelah dijalankan, di DBeaver:
1. Klik kanan database `belajar_db` → **Refresh**
2. Buka **Schemas → public → Tables**
3. Harus muncul: `penyewa`, `kamar`, `sewa`

> 🎯 **Momen penting:** "ERD yang tadi gambar di kertas, sekarang jadi nyata di database"

---

---

# BAGIAN 4 — INSERT DATA

---

## 🌱 4.1 Seed Data Awal (Jalankan Semua)

```sql
-- ==========================
-- DATA PENYEWA
-- ==========================
INSERT INTO penyewa (nama, no_hp, email) VALUES
('Budi Santoso',   '081234567890', 'budi@email.com'),
('Siti Rahayu',    '082345678901', 'siti@gmail.com'),
('Andi Pratama',   '083456789012', 'andi@email.com'),
('Rina Marlina',   '084567890123', 'rina@gmail.com'),
('Dewi Anggraini', '085678901234', 'dewi@email.com');

-- ==========================
-- DATA KAMAR
-- ==========================
INSERT INTO kamar (nomor_kamar, tipe, harga) VALUES
('A1', 'standar',   750000),
('A2', 'standar',   750000),
('A3', 'AC',       1000000),
('B1', 'AC',       1000000),
('B2', 'VIP',      1500000);

-- ==========================
-- DATA SEWA
-- ==========================
INSERT INTO sewa (id_penyewa, id_kamar, bulan, tahun, status, tgl_bayar) VALUES
(1, 1, 1, 2026, 'lunas',   '2026-01-03'),
(2, 2, 1, 2026, 'lunas',   '2026-01-05'),
(3, 3, 1, 2026, 'pending', NULL),
(1, 1, 2, 2026, 'lunas',   '2026-02-01'),
(4, 2, 2, 2026, 'lunas',   '2026-02-04'),
(5, 4, 1, 2026, 'lunas',   '2026-01-10'),
(2, 5, 2, 2026, 'pending', NULL),
(3, 3, 2, 2026, 'lunas',   '2026-02-06');
```

---

## 💥 4.2 Demo ERROR (Momen Paling Penting!)

Coba jalankan ini — **dengan sengaja melanggar aturan**:

### ❌ Error 1: Duplikat kamar di bulan yang sama
```sql
-- Coba sewa kamar A1 bulan Januari lagi (sudah ada!)
INSERT INTO sewa (id_penyewa, id_kamar, bulan, tahun, status)
VALUES (2, 1, 1, 2026, 'lunas');
```
> **Pesan error:** `duplicate key value violates unique constraint`
> **Artinya:** Kamar A1 bulan Januari sudah terisi — sistem menolak otomatis

---

### ❌ Error 2: Penyewa tidak ada di database
```sql
-- id_penyewa = 99 tidak ada di tabel penyewa
INSERT INTO sewa (id_penyewa, id_kamar, bulan, tahun, status)
VALUES (99, 1, 3, 2026, 'lunas');
```
> **Pesan error:** `violates foreign key constraint`
> **Artinya:** Tidak bisa sewa atas nama orang yang tidak terdaftar

---

### ❌ Error 3: Bulan tidak valid
```sql
-- Bulan 13 tidak ada di kalender
INSERT INTO sewa (id_penyewa, id_kamar, bulan, tahun, status)
VALUES (1, 2, 13, 2026, 'lunas');
```
> **Pesan error:** `violates check constraint`
> **Artinya:** Bulan harus antara 1–12

---

> 🔥 **Insight untuk anak:** "Database bukan hanya tempat nyimpan data, tapi juga **penjaga aturan bisnis**. Programmer tidak perlu cek satu-satu — database yang jaga secara otomatis."

---

## ✏️ 4.3 UPDATE dan DELETE

```sql
-- UPDATE: ubah status pembayaran setelah bayar
UPDATE sewa
SET status = 'lunas', tgl_bayar = '2026-01-20'
WHERE id_sewa = 3;

-- UPDATE: ubah nomor HP penyewa
UPDATE penyewa
SET no_hp = '089999999999'
WHERE id_penyewa = 1;

-- DELETE: hapus data sewa tertentu (hati-hati!)
DELETE FROM sewa
WHERE id_sewa = 8;
```

> ⚠️ **Peringatan keras:** Selalu pakai `WHERE` saat DELETE/UPDATE.
> Tanpa WHERE = **semua data terhapus/berubah sekaligus!**

---

---

# BAGIAN 5 — SELECT & QUERY

---

> **Framing ke anak:** "Query itu cara kita **bertanya** ke database. SQL adalah bahasa pertanyaannya."

---

## 🟢 Level 1 — SELECT Dasar (1 Tabel)

```sql
-- Tampilkan semua penyewa
SELECT * FROM penyewa;

-- Tampilkan hanya nama dan HP
SELECT nama, no_hp FROM penyewa;

-- Cari penyewa bernama Budi
SELECT * FROM penyewa
WHERE nama = 'Budi Santoso';

-- Tampilkan kamar berdasarkan tipe
SELECT * FROM kamar
WHERE tipe = 'AC';

-- Kamar dengan harga di bawah 1 juta
SELECT * FROM kamar
WHERE harga < 1000000;
```

---

## 🟡 Level 2 — WHERE dengan Logika

```sql
-- Sewa bulan Januari 2026
SELECT * FROM sewa
WHERE bulan = 1 AND tahun = 2026;

-- Sewa yang belum bayar
SELECT * FROM sewa
WHERE status = 'pending';

-- Sewa bulan Januari ATAU Februari
SELECT * FROM sewa
WHERE bulan = 1 OR bulan = 2;

-- Sewa bulan 1 sampai 3 (pakai BETWEEN)
SELECT * FROM sewa
WHERE bulan BETWEEN 1 AND 3;

-- Cari email yang mengandung kata 'gmail'
SELECT * FROM penyewa
WHERE email LIKE '%gmail%';
```

> 💡 **AND** = semua kondisi harus terpenuhi | **OR** = salah satu boleh
> 💡 **LIKE '%kata%'** = cari teks yang mengandung kata tertentu

---

## 🔵 Level 3 — ORDER BY & LIMIT

```sql
-- Urutkan kamar dari harga termurah
SELECT * FROM kamar
ORDER BY harga ASC;

-- Urutkan dari harga termahal
SELECT * FROM kamar
ORDER BY harga DESC;

-- Tampilkan 3 transaksi terbaru
SELECT * FROM sewa
ORDER BY id_sewa DESC
LIMIT 3;
```

---

---

# BAGIAN 6 — JOIN (MENGGABUNGKAN TABEL)

---

## 🔥 6.1 Masalah Tanpa JOIN

Coba jalankan:
```sql
SELECT * FROM sewa;
```

Hasilnya hanya angka-angka:
```
id_sewa | id_penyewa | id_kamar | bulan | tahun
1       | 1          | 1        | 1     | 2026
```

❓ Pertanyaan anak: *"Ini siapa? Kamar apa?"*

---

## 🔗 6.2 JOIN = Menyatukan Puzzle

**Visualisasi cara kerja JOIN:**

```
Tabel SEWA:           Tabel PENYEWA:        Tabel KAMAR:
┌───────────────┐     ┌──────────────┐      ┌──────────────┐
│ id_penyewa: 1 │────►│ id: 1, Budi  │      │ id: 1, A1    │◄───┐
│ id_kamar:   1 │─────┼──────────────┼──────┼──────────────┼────┘
│ bulan:      1 │     └──────────────┘      └──────────────┘
└───────────────┘

Hasil JOIN:   Budi Santoso | A1 | Januari | lunas
```

---

## 📝 6.3 Sintaks JOIN

```sql
-- JOIN 2 tabel: nama penyewa + kamar yang disewa
SELECT 
    p.nama,
    k.nomor_kamar
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar;
```

**Cara baca baris per baris:**
- `FROM sewa s` → mulai dari tabel sewa, beri nama singkat `s`
- `JOIN penyewa p` → gabungkan dengan tabel penyewa, alias `p`
- `ON s.id_penyewa = p.id_penyewa` → hubungkan lewat kolom ID yang sama
- `JOIN kamar k` → gabungkan juga dengan tabel kamar, alias `k`

> 💡 Alias (`s`, `p`, `k`) = **nickname tabel** — seperti variabel di coding

---

## 📊 6.4 JOIN Lengkap dengan Semua Kolom Penting

```sql
SELECT 
    p.nama              AS nama_penyewa,
    k.nomor_kamar,
    k.tipe,
    k.harga,
    s.bulan,
    s.tahun,
    s.status,
    s.tgl_bayar
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar
ORDER BY s.tahun, s.bulan, p.nama;
```

---

## 🔍 6.5 JOIN + WHERE (Filter setelah digabung)

```sql
-- Siapa yang sewa bulan Januari?
SELECT p.nama, k.nomor_kamar, s.status
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar
WHERE s.bulan = 1;

-- Siapa yang belum bayar? (beserta nomor HP untuk dihubungi)
SELECT p.nama, p.no_hp, k.nomor_kamar, s.bulan
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar
WHERE s.status = 'pending';

-- Siapa yang sewa kamar tipe AC?
SELECT p.nama, k.nomor_kamar, k.tipe
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar
WHERE k.tipe = 'AC';
```

> 💡 Urutan logika: **JOIN dulu → baru filter dengan WHERE**

---

## 📈 6.6 Aggregation — Mulai Analisis Data

```sql
-- Berapa total transaksi sewa?
SELECT COUNT(*) AS total_transaksi FROM sewa;

-- Berapa yang sudah bayar vs belum?
SELECT status, COUNT(*) AS jumlah
FROM sewa
GROUP BY status;

-- Berapa kali setiap kamar disewa?
SELECT 
    k.nomor_kamar,
    COUNT(*) AS total_disewa
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
GROUP BY k.nomor_kamar
ORDER BY total_disewa DESC;

-- Kamar paling laris?
SELECT 
    k.nomor_kamar,
    k.tipe,
    COUNT(*) AS total_disewa
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
GROUP BY k.nomor_kamar, k.tipe
ORDER BY total_disewa DESC
LIMIT 1;

-- Total pendapatan per bulan (hanya yang lunas)
SELECT 
    s.bulan,
    s.tahun,
    SUM(k.harga) AS total_pendapatan
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
WHERE s.status = 'lunas'
GROUP BY s.tahun, s.bulan
ORDER BY s.tahun, s.bulan;

-- Penyewa paling aktif
SELECT 
    p.nama,
    COUNT(*) AS total_sewa
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
GROUP BY p.nama
ORDER BY total_sewa DESC;
```

> 💡 **COUNT** = hitung baris | **SUM** = jumlahkan nilai | **GROUP BY** = kelompokkan

---

## 🔄 6.7 LEFT JOIN — Tampilkan Semua Meski Tidak Ada Relasi

```sql
-- Tampilkan SEMUA kamar, termasuk yang belum pernah disewa
SELECT 
    k.nomor_kamar,
    k.tipe,
    s.bulan,
    s.status
FROM kamar k
LEFT JOIN sewa s ON k.id_kamar = s.id_kamar;

-- Kamar yang BELUM PERNAH disewa sama sekali
SELECT k.nomor_kamar, k.tipe
FROM kamar k
LEFT JOIN sewa s ON k.id_kamar = s.id_kamar
WHERE s.id_sewa IS NULL;
```

**Perbedaan JOIN vs LEFT JOIN:**

| JOIN (INNER)                    | LEFT JOIN                            |
|---------------------------------|--------------------------------------|
| Hanya baris yang cocok          | Semua baris dari tabel kiri          |
| Kamar tak disewa → tidak muncul | Kamar tak disewa → tetap muncul      |
| Seperti irisan (∩)              | Seperti semua bagian kiri (⊇ bagian kanan) |

---

---

# BAGIAN 7 — ALTER TABLE (Modifikasi Tabel)

---

> **Konteks:** Owner kos minta fitur baru setelah sistem jalan. Ini terjadi di dunia kerja — sistem tidak pernah selesai dimodifikasi!

```sql
-- Tambah kolom catatan pada tabel sewa
ALTER TABLE sewa
ADD COLUMN catatan TEXT;

-- Tambah kolom foto profil penyewa
ALTER TABLE penyewa
ADD COLUMN foto_url VARCHAR(255);

-- Isi catatan otomatis untuk yang belum bayar
UPDATE sewa
SET catatan = 'Harap segera melunasi pembayaran'
WHERE status = 'pending';

-- Cek hasilnya
SELECT id_sewa, status, catatan FROM sewa;
```

---

---

# BAGIAN 8 — LATIHAN MANDIRI

---

## 📋 Soal Bertahap

Selesaikan soal secara urut. **Coba sendiri dulu sebelum lihat jawaban!**

---

### 🟢 Kelompok A — Dasar (SELECT & WHERE)

**A1.** Tampilkan semua data penyewa beserta email mereka.

**A2.** Tampilkan daftar kamar beserta harganya, urutkan dari termahal.

**A3.** Tampilkan semua transaksi sewa yang statusnya `pending`.

**A4.** Tampilkan penyewa yang emailnya mengandung kata `gmail`.
> Petunjuk: gunakan `LIKE '%gmail%'`

---

### 🟡 Kelompok B — JOIN

**B1.** Tampilkan nama penyewa dan nomor kamar yang mereka sewa.

**B2.** Tampilkan nama penyewa, nomor kamar, bulan, dan status pembayaran.

**B3.** Tampilkan siapa saja yang menyewa di bulan Februari 2026.

**B4.** Tampilkan nama penyewa yang belum bayar beserta nomor HP-nya.

---

### 🔵 Kelompok C — Aggregation & Analisis

**C1.** Berapa total transaksi sewa yang ada?

**C2.** Berapa jumlah sewa yang `lunas` vs `pending`?

**C3.** Tampilkan setiap kamar dan berapa kali disewa.

**C4.** Hitung total pendapatan bulan Januari 2026 (hanya yang sudah `lunas`).

---

### 🔴 Kelompok D — Advanced

**D1.** Tampilkan semua kamar, termasuk yang belum pernah disewa.

**D2.** Tampilkan kamar yang belum pernah disewa.

**D3.** Tampilkan penyewa yang paling sering menyewa (beserta jumlahnya).

**D4.** Buat laporan: nama penyewa, kamar, bulan, harga kamar — urutkan per bulan.

---

## ✅ Kunci Jawaban

<details>
<summary>👆 Klik untuk lihat jawaban (coba sendiri dulu!)</summary>

**A1.**
```sql
SELECT nama, email FROM penyewa;
```

**A2.**
```sql
SELECT nomor_kamar, harga FROM kamar ORDER BY harga DESC;
```

**A3.**
```sql
SELECT * FROM sewa WHERE status = 'pending';
```

**A4.**
```sql
SELECT * FROM penyewa WHERE email LIKE '%gmail%';
```

**B1.**
```sql
SELECT p.nama, k.nomor_kamar
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k ON s.id_kamar = k.id_kamar;
```

**B2.**
```sql
SELECT p.nama, k.nomor_kamar, s.bulan, s.status
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k ON s.id_kamar = k.id_kamar;
```

**B3.**
```sql
SELECT p.nama, k.nomor_kamar
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k ON s.id_kamar = k.id_kamar
WHERE s.bulan = 2 AND s.tahun = 2026;
```

**B4.**
```sql
SELECT p.nama, p.no_hp, k.nomor_kamar, s.bulan
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k ON s.id_kamar = k.id_kamar
WHERE s.status = 'pending';
```

**C1.**
```sql
SELECT COUNT(*) AS total FROM sewa;
```

**C2.**
```sql
SELECT status, COUNT(*) AS jumlah FROM sewa GROUP BY status;
```

**C3.**
```sql
SELECT k.nomor_kamar, COUNT(*) AS total
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
GROUP BY k.nomor_kamar;
```

**C4.**
```sql
SELECT SUM(k.harga) AS total_pendapatan
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
WHERE s.bulan = 1 AND s.tahun = 2026 AND s.status = 'lunas';
```

**D1.**
```sql
SELECT k.nomor_kamar, k.tipe, s.bulan
FROM kamar k
LEFT JOIN sewa s ON k.id_kamar = s.id_kamar;
```

**D2.**
```sql
SELECT k.nomor_kamar, k.tipe
FROM kamar k
LEFT JOIN sewa s ON k.id_kamar = s.id_kamar
WHERE s.id_sewa IS NULL;
```

**D3.**
```sql
SELECT p.nama, COUNT(*) AS total_sewa
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
GROUP BY p.nama
ORDER BY total_sewa DESC;
```

**D4.**
```sql
SELECT p.nama, k.nomor_kamar, s.bulan, k.harga
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k ON s.id_kamar = k.id_kamar
ORDER BY s.bulan, p.nama;
```

</details>

---

---

# BAGIAN 9 — SIMULASI UJIAN PRAKTEK

---

## 📘 Skenario

> Anda baru saja direkrut sebagai developer junior di kos-kosan "Kos Maju Jaya".
> Owner meminta laporan dari database. Kerjakan semua soal berikut menggunakan SQL.

---

## 📝 Soal Ujian (Waktu: 60 menit)

| No | Soal                                                                           | Poin |
|----|--------------------------------------------------------------------------------|------|
| 1  | Tampilkan semua data penyewa                                                   | 5    |
| 2  | Tampilkan daftar kamar beserta tipe dan harganya                               | 5    |
| 3  | Tampilkan semua transaksi sewa bulan Februari                                  | 10   |
| 4  | Tampilkan nama penyewa + nomor kamar + status bayar                            | 15   |
| 5  | Tampilkan daftar penyewa yang belum bayar beserta nomor HP                     | 15   |
| 6  | Hitung total pendapatan bulan Januari (hanya yang lunas)                       | 15   |
| 7  | Tampilkan kamar yang paling sering disewa                                      | 15   |
| 8  | Tampilkan kamar yang belum pernah disewa                                       | 10   |
| 9  | Tampilkan penyewa paling aktif beserta total sewanya                           | 5    |
| 10 | Laporan lengkap: nama penyewa, kamar, tipe, harga, bulan, status — urut bulan | 5    |

**Total: 100 poin**

---

## 🏆 Rubrik Penilaian

| Kriteria                    | Poin  |
|-----------------------------|-------|
| Hasil query benar           | 60%   |
| Sintaks SQL rapi & terbaca  | 20%   |
| Penggunaan alias yang tepat | 10%   |
| Efisiensi (tidak berlebihan)| 10%   |

---

## ✅ Kunci Jawaban Ujian

<details>
<summary>👆 Klik untuk lihat kunci jawaban (untuk guru / koreksi mandiri)</summary>

---

### Soal 1 — Tampilkan semua data penyewa

```sql
SELECT * FROM penyewa;
```

---

### Soal 2 — Tampilkan daftar kamar beserta tipe dan harganya

```sql
SELECT nomor_kamar, tipe, harga
FROM kamar
ORDER BY harga;
```

---

### Soal 3 — Tampilkan semua transaksi sewa bulan Februari

```sql
SELECT *
FROM sewa
WHERE bulan = 2;
```

---

### Soal 4 — Tampilkan nama penyewa + nomor kamar + status bayar

```sql
SELECT
    p.nama          AS nama_penyewa,
    k.nomor_kamar,
    s.status
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar;
```

---

### Soal 5 — Tampilkan daftar penyewa yang belum bayar beserta nomor HP

```sql
SELECT
    p.nama          AS nama_penyewa,
    p.no_hp,
    k.nomor_kamar,
    s.bulan,
    s.tahun
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar
WHERE s.status = 'pending'
ORDER BY s.bulan;
```

---

### Soal 6 — Hitung total pendapatan bulan Januari (hanya yang lunas)

```sql
SELECT
    SUM(k.harga) AS total_pendapatan
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
WHERE s.bulan = 1
  AND s.tahun = 2026
  AND s.status = 'lunas';
```

---

### Soal 7 — Tampilkan kamar yang paling sering disewa

```sql
SELECT
    k.nomor_kamar,
    k.tipe,
    COUNT(*) AS total_disewa
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
GROUP BY k.nomor_kamar, k.tipe
ORDER BY total_disewa DESC
LIMIT 1;
```

---

### Soal 8 — Tampilkan kamar yang belum pernah disewa

```sql
SELECT
    k.nomor_kamar,
    k.tipe,
    k.harga
FROM kamar k
LEFT JOIN sewa s ON k.id_kamar = s.id_kamar
WHERE s.id_sewa IS NULL;
```

---

### Soal 9 — Tampilkan penyewa paling aktif beserta total sewanya

```sql
SELECT
    p.nama,
    COUNT(*) AS total_sewa
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
GROUP BY p.nama
ORDER BY total_sewa DESC;
```

---

### Soal 10 — Laporan lengkap (nama, kamar, tipe, harga, bulan, status) urut bulan

```sql
SELECT
    p.nama          AS nama_penyewa,
    k.nomor_kamar,
    k.tipe,
    k.harga,
    s.bulan,
    s.tahun,
    s.status
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar
ORDER BY s.tahun, s.bulan, p.nama;
```

</details>

---

---

# BAGIAN 10 — JEMBATAN KE API (FastAPI)

---

## 🚀 10.1 Dari Query SQL ke Endpoint API

Setiap query SQL yang sudah kamu buat bisa langsung jadi **endpoint API**:

| Query SQL                              | Endpoint API              | Method |
|----------------------------------------|---------------------------|--------|
| `SELECT * FROM penyewa`                | `/penyewa`                | GET    |
| `SELECT * FROM penyewa WHERE id=1`     | `/penyewa/1`              | GET    |
| `INSERT INTO penyewa ...`              | `/penyewa`                | POST   |
| `UPDATE penyewa SET ... WHERE id=1`    | `/penyewa/1`              | PUT    |
| `DELETE FROM penyewa WHERE id=1`       | `/penyewa/1`              | DELETE |
| `JOIN sewa + penyewa + kamar`          | `/laporan/sewa`           | GET    |

---

## 🔧 10.2 Contoh FastAPI Sederhana (Preview Sesi Berikutnya)

```python
from fastapi import FastAPI
import psycopg2

app = FastAPI()

def get_db():
    return psycopg2.connect(
        host="localhost", port=5432,
        database="belajar_db",
        user="admin", password="admin123"
    )

@app.get("/penyewa")
def daftar_penyewa():
    conn = get_db()
    cur = conn.cursor()
    cur.execute("SELECT id_penyewa, nama, no_hp FROM penyewa")
    rows = cur.fetchall()
    conn.close()
    return [{"id": r[0], "nama": r[1], "hp": r[2]} for r in rows]

@app.get("/laporan/sewa")
def laporan_sewa():
    conn = get_db()
    cur = conn.cursor()
    cur.execute("""
        SELECT p.nama, k.nomor_kamar, s.bulan, s.status
        FROM sewa s
        JOIN penyewa p ON s.id_penyewa = p.id_penyewa
        JOIN kamar k   ON s.id_kamar   = k.id_kamar
        ORDER BY s.bulan
    """)
    rows = cur.fetchall()
    conn.close()
    return [{"nama": r[0], "kamar": r[1], "bulan": r[2], "status": r[3]} for r in rows]
```

> ✨ Query JOIN yang kamu pelajari tadi, sekarang jadi isi fungsi API yang nyata.

---

## 🧠 10.3 Mindset yang Harus Ditanamkan

> **"SQL yang kamu tulis hari ini, akan jadi isi API yang dipakai user besok."**

Kalau sudah paham bagian ini, kamu sudah siap untuk:
- ✅ Membuat backend sederhana dengan FastAPI / Flask
- ✅ Memahami cara kerja aplikasi nyata dari dalam
- ✅ Belajar ORM (SQLAlchemy, Prisma, Eloquent)
- ✅ Masuk ke dunia kerja sebagai junior developer

---

---

# 📌 CHEAT SHEET — Perintah SQL Penting

```sql
-- BUAT TABEL
CREATE TABLE nama_tabel (
    kolom tipe constraint,
    CONSTRAINT nama FOREIGN KEY (kolom) REFERENCES tabel_lain(kolom)
);

-- ISI DATA
INSERT INTO tabel (kolom1, kolom2) VALUES (nilai1, nilai2);

-- AMBIL DATA
SELECT kolom FROM tabel WHERE kondisi ORDER BY kolom ASC/DESC LIMIT n;

-- UPDATE DATA (selalu pakai WHERE!)
UPDATE tabel SET kolom = nilai WHERE kondisi;

-- HAPUS DATA (selalu pakai WHERE!)
DELETE FROM tabel WHERE kondisi;

-- GABUNGKAN TABEL
SELECT ... FROM tabel1 t1
JOIN tabel2 t2 ON t1.id = t2.id;

-- SEMUA DATA (termasuk yang tidak punya relasi)
SELECT ... FROM tabel1 t1
LEFT JOIN tabel2 t2 ON t1.id = t2.id;

-- HITUNG & KELOMPOKKAN
SELECT kolom, COUNT(*), SUM(kolom2), MAX(kolom2)
FROM tabel
GROUP BY kolom
ORDER BY COUNT(*) DESC;

-- MODIFIKASI STRUKTUR TABEL
ALTER TABLE tabel ADD COLUMN kolom tipe;
ALTER TABLE tabel DROP COLUMN kolom;
```

---

*Modul ini adalah bagian dari alur belajar:*
**Use Case → ERD → Docker PostgreSQL → Table → Insert → Query → API**

# 💰 Modul Lanjutan: Tabel Pembayaran — Sistem Kos-Kosan
### Untuk Siswa SMA — Lanjutan dari Modul Dasar (kos-data.md)

---

## 🗺️ Posisi Kita Sekarang

```
✅ Use Case   ✅ ERD   ✅ Docker DB   ✅ CREATE TABLE
✅ INSERT     ✅ SELECT   ✅ JOIN
➡️  SEKARANG: Tabel Pembayaran & Relasi Lanjutan
⬜  Berikutnya: API (FastAPI)
```

---

## ❓ Kenapa Perlu Tabel Pembayaran?

Sebelumnya, status bayar disimpan di kolom `status` di tabel `sewa`.

Masalahnya:

| Situasi                                | Di tabel `sewa`... |
|----------------------------------------|--------------------|
| Budi sewa bulan Januari                | ✅ ada record      |
| Budi belum bayar                       | status = 'pending' |
| Budi bayar Rp750.000 tanggal 5 Januari | ???                |
| Budi minta struk bukti bayar           | ???                |
| Admin ingin rekap total uang masuk     | ???                |

👉 Tabel `sewa` **tidak cukup** untuk menyimpan detail transaksi keuangan.

Solusinya: **pisahkan tabel sewa dan tabel pembayaran.**

---

---

# BAGIAN 1 — KONSEP: SEWA vs PEMBAYARAN

---

## 🧠 1.1 Analogi Dunia Nyata

Bayangkan kamu ke warung makan:

```
KEJADIAN SEWA:        KEJADIAN BAYAR:
┌──────────────┐      ┌──────────────────────┐
│ Pesan nasi   │      │ Bayar Rp15.000        │
│ goreng       │  →   │ Tanggal: hari ini     │
│ (transaksi)  │      │ Metode: tunai         │
└──────────────┘      └──────────────────────┘
```

Di sistem kos:

```
SEWA:                 PEMBAYARAN:
┌──────────────┐      ┌──────────────────────┐
│ Budi sewa    │      │ Budi bayar Rp750.000  │
│ kamar A1     │  →   │ Tanggal: 5 Jan 2026   │
│ bulan Jan    │      │ Via: transfer BCA     │
└──────────────┘      └──────────────────────┘
```

> **Kunci:** Sewa = **kejadiannya**. Pembayaran = **uangnya**.
> Keduanya berbeda, keduanya perlu dicatat.

---

## 🔗 1.2 Relasi: SEWA dan PEMBAYARAN

```
SEWA (1) ────────────── (0 atau 1) PEMBAYARAN
```

Artinya:
- 1 sewa bisa punya **0 pembayaran** (belum bayar)
- 1 sewa bisa punya **1 pembayaran** (sudah bayar)
- **Tidak mungkin** 1 sewa punya 2 pembayaran (Unique!)

---

## 📊 1.3 ERD Lengkap (Update)

```
┌─────────────┐        ┌─────────────┐        ┌─────────────┐
│   PENYEWA   │        │    SEWA     │        │    KAMAR    │
│─────────────│        │─────────────│        │─────────────│
│ id_penyewa  │◄───────│ id_penyewa  │        │  id_kamar   │
│ nama        │  1  N  │ id_kamar    │──────► │ nomor_kamar │
│ no_hp       │        │ bulan       │  N  1  │ tipe        │
│ email       │        │ tahun       │        │ harga       │
└─────────────┘        │ status      │        └─────────────┘
                       └──────┬──────┘
                              │ 1
                              │
                              ▼ 0 atau 1
                       ┌─────────────────┐
                       │   PEMBAYARAN    │
                       │─────────────────│
                       │ id_pembayaran   │
                       │ id_sewa         │
                       │ tanggal_bayar   │
                       │ jumlah          │
                       │ metode          │
                       │ status          │
                       └─────────────────┘
```

---

---

# BAGIAN 2 — DESAIN TABEL PEMBAYARAN

---

## 🧱 2.1 Kolom yang Dibutuhkan

Sebelum nulis SQL, pikirkan dulu: **"Data apa yang perlu dicatat saat ada pembayaran?"**

| Pertanyaan                      | Kolom             |
|---------------------------------|-------------------|
| Ini bayar untuk sewa yang mana? | `id_sewa`         |
| Kapan bayarnya?                 | `tanggal_bayar`   |
| Berapa uangnya?                 | `jumlah`          |
| Bayar lewat apa?                | `metode`          |
| Sudah lunas atau belum?         | `status`          |

---

## 📋 2.2 Buat Tabel Pembayaran

```sql
CREATE TABLE pembayaran (
    id_pembayaran  SERIAL PRIMARY KEY,
    id_sewa        INT NOT NULL UNIQUE,
    tanggal_bayar  DATE,
    jumlah         NUMERIC(10,2) NOT NULL,
    metode         VARCHAR(30) DEFAULT 'tunai'
                   CHECK (metode IN ('tunai', 'transfer', 'qris')),
    status         VARCHAR(10) NOT NULL DEFAULT 'lunas'
                   CHECK (status IN ('lunas', 'sebagian')),

    CONSTRAINT fk_sewa
        FOREIGN KEY (id_sewa) REFERENCES sewa(id_sewa)
        ON DELETE RESTRICT
);
```

---

## 🔍 2.3 Penjelasan Setiap Baris

```sql
-- SERIAL PRIMARY KEY
-- → id_pembayaran otomatis naik: 1, 2, 3 ...

-- INT NOT NULL UNIQUE
-- → id_sewa wajib diisi dan TIDAK BOLEH SAMA
-- → artinya: 1 transaksi sewa hanya bisa dibayar 1 kali

-- DATE
-- → tanggal_bayar boleh kosong (NULL) = belum ada tanggal

-- NUMERIC(10,2)
-- → angka dengan 2 desimal, cocok untuk uang

-- CHECK (metode IN (...))
-- → hanya boleh diisi: 'tunai', 'transfer', atau 'qris'

-- FOREIGN KEY ... REFERENCES sewa(id_sewa)
-- → id_sewa harus ada di tabel sewa terlebih dahulu
```

---

## 💡 2.4 Kenapa `id_sewa` dibuat UNIQUE?

Tanya ke anak: *"Apa yang terjadi kalau tidak diberi UNIQUE?"*

Jawaban: Budi bisa bayar 2 kali untuk sewa yang sama → data double → keuangan kacau!

```sql
-- Tanpa UNIQUE: bisa insert 2 kali (❌ bahaya)
INSERT INTO pembayaran (id_sewa, ...) VALUES (1, ...);
INSERT INTO pembayaran (id_sewa, ...) VALUES (1, ...);  -- ← lolos!

-- Dengan UNIQUE: INSERT kedua langsung ERROR (✅ aman)
-- ERROR: duplicate key value violates unique constraint
```

---

---

# BAGIAN 3 — INSERT DATA PEMBAYARAN

---

## 🌱 3.1 Seed Data

Dari 8 transaksi sewa yang ada, baru 5 yang sudah bayar:

```sql
-- id_sewa 1: Budi sewa A1 Jan → sudah lunas
-- id_sewa 2: Siti sewa A2 Jan → sudah lunas
-- id_sewa 4: Budi sewa A1 Feb → sudah lunas
-- id_sewa 5: Rina sewa A2 Feb → sudah lunas
-- id_sewa 6: Dewi sewa B1 Jan → sudah lunas
-- id_sewa 3: Andi sewa A3 Jan → BELUM BAYAR (tidak di-insert)
-- id_sewa 7: Siti sewa B2 Feb → BELUM BAYAR (tidak di-insert)
-- id_sewa 8: Andi sewa A3 Feb → BELUM BAYAR (tidak di-insert, kita hapus sebelumnya)

INSERT INTO pembayaran (id_sewa, tanggal_bayar, jumlah, metode, status) VALUES
(1, '2026-01-05', 750000,  'transfer', 'lunas'),
(2, '2026-01-06', 750000,  'qris',     'lunas'),
(4, '2026-02-03', 750000,  'tunai',    'lunas'),
(5, '2026-02-04', 750000,  'transfer', 'lunas'),
(6, '2026-01-10', 1000000, 'qris',     'lunas');
```

---

## 🔎 3.2 Cek Data yang Baru Diisi

```sql
SELECT * FROM pembayaran;
```

Hasil yang diharapkan:

```
id | id_sewa | tanggal_bayar | jumlah   | metode   | status
1  | 1       | 2026-01-05    | 750000   | transfer | lunas
2  | 2       | 2026-01-06    | 750000   | qris     | lunas
3  | 4       | 2026-02-03    | 750000   | tunai    | lunas
4  | 5       | 2026-02-04    | 750000   | transfer | lunas
5  | 6       | 2026-01-10    | 1000000  | qris     | lunas
```

👉 Perhatikan: `id_sewa` 3, 7 tidak ada → **itulah yang belum bayar!**

---

## 💥 3.3 Demo ERROR: Bayar 2 Kali

```sql
-- Coba bayar sewa id_sewa = 1 lagi (sudah ada!)
INSERT INTO pembayaran (id_sewa, tanggal_bayar, jumlah, metode, status)
VALUES (1, '2026-01-20', 750000, 'tunai', 'lunas');
```

> **Error:** `duplicate key value violates unique constraint "pembayaran_id_sewa_key"`
>
> **Artinya:** Sewa nomor 1 sudah dibayar sebelumnya. Sistem menolak pembayaran ganda secara otomatis.

---

---

# BAGIAN 4 — QUERY: GABUNGKAN SEMUA TABEL

---

> **Framing ke anak:** "Sekarang kita punya 4 tabel: penyewa, kamar, sewa, pembayaran.
> Kita bisa tanya apapun ke database."

---

## 🟢 4.1 Lihat Semua Sewa + Status Pembayaran

Ini query paling sering dipakai admin kos:

```sql
SELECT
    p.nama          AS nama_penyewa,
    k.nomor_kamar,
    k.tipe,
    s.bulan,
    s.tahun,
    CASE
        WHEN pb.id_pembayaran IS NOT NULL THEN '✅ Lunas'
        ELSE '❌ Belum Bayar'
    END             AS status_bayar,
    pb.tanggal_bayar,
    pb.jumlah,
    pb.metode
FROM sewa s
JOIN penyewa p      ON s.id_penyewa    = p.id_penyewa
JOIN kamar k        ON s.id_kamar      = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa   = pb.id_sewa
ORDER BY s.tahun, s.bulan, p.nama;
```

> ⚠️ Harus pakai **LEFT JOIN** — bukan JOIN biasa.
> Kalau pakai JOIN biasa, yang belum bayar tidak akan muncul!

---

## 🔴 4.2 Siapa yang BELUM BAYAR?

```sql
SELECT
    p.nama          AS nama_penyewa,
    p.no_hp,
    k.nomor_kamar,
    s.bulan,
    s.tahun,
    k.harga         AS tagihan
FROM sewa s
JOIN penyewa p      ON s.id_penyewa = p.id_penyewa
JOIN kamar k        ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa = pb.id_sewa
WHERE pb.id_pembayaran IS NULL
ORDER BY s.bulan;
```

> 💡 **Trik penting:** `WHERE pb.id_pembayaran IS NULL`
> Artinya: cari sewa yang **tidak punya pasangan** di tabel pembayaran = belum bayar

---

## 🟢 4.3 Siapa yang SUDAH LUNAS?

```sql
SELECT
    p.nama          AS nama_penyewa,
    k.nomor_kamar,
    s.bulan,
    pb.jumlah,
    pb.metode,
    pb.tanggal_bayar
FROM pembayaran pb
JOIN sewa s         ON pb.id_sewa      = s.id_sewa
JOIN penyewa p      ON s.id_penyewa    = p.id_penyewa
JOIN kamar k        ON s.id_kamar      = k.id_kamar
WHERE pb.status = 'lunas'
ORDER BY pb.tanggal_bayar;
```

---

## 📊 4.4 Rekap Keuangan — Total Uang Masuk

```sql
-- Total semua uang yang masuk
SELECT
    SUM(jumlah) AS total_pendapatan
FROM pembayaran
WHERE status = 'lunas';
```

---

```sql
-- Total pendapatan per bulan
SELECT
    s.bulan,
    s.tahun,
    COUNT(pb.id_pembayaran)  AS jumlah_lunas,
    SUM(pb.jumlah)           AS total_uang_masuk
FROM sewa s
LEFT JOIN pembayaran pb ON s.id_sewa = pb.id_sewa
GROUP BY s.tahun, s.bulan
ORDER BY s.tahun, s.bulan;
```

---

```sql
-- Rekap per metode pembayaran
SELECT
    metode,
    COUNT(*)    AS jumlah_transaksi,
    SUM(jumlah) AS total
FROM pembayaran
GROUP BY metode
ORDER BY total DESC;
```

---

## 💼 4.5 Laporan Lengkap Owner Kos

Ini query yang dipakai owner kos setiap akhir bulan:

```sql
SELECT
    p.nama              AS penyewa,
    k.nomor_kamar       AS kamar,
    k.tipe,
    k.harga             AS tarif,
    s.bulan,
    s.tahun,
    COALESCE(pb.jumlah::text, 'Belum Bayar')    AS dibayar,
    COALESCE(pb.metode, '-')                    AS metode,
    COALESCE(pb.tanggal_bayar::text, '-')       AS tgl_bayar
FROM sewa s
JOIN penyewa p          ON s.id_penyewa = p.id_penyewa
JOIN kamar k            ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa    = pb.id_sewa
ORDER BY s.tahun, s.bulan, p.nama;
```

> 💡 `COALESCE(nilai, 'default')` = tampilkan nilai asli, kalau NULL ganti dengan teks default.
> Contoh: kalau `pb.metode` NULL → tampilkan `'-'`

---

---

# BAGIAN 5 — UPDATE PEMBAYARAN

---

## ✏️ 5.1 Proses Bayar: Penyewa yang Belum Bayar

Misalnya Andi (id_sewa = 3) datang untuk bayar:

```sql
-- Langkah: cek dulu apakah sudah ada di tabel pembayaran
SELECT * FROM pembayaran WHERE id_sewa = 3;
-- Kosong → belum bayar, boleh di-INSERT

-- Proses pembayaran
INSERT INTO pembayaran (id_sewa, tanggal_bayar, jumlah, metode, status)
VALUES (3, '2026-01-25', 1000000, 'transfer', 'lunas');
```

---

## ✏️ 5.2 Update Jika Ada Koreksi

```sql
-- Misalnya metode pembayaran salah input, perlu dikoreksi
UPDATE pembayaran
SET metode = 'qris'
WHERE id_sewa = 3;

-- Cek hasilnya
SELECT * FROM pembayaran WHERE id_sewa = 3;
```

---

---

# BAGIAN 6 — VISUALISASI KONSEP LEFT JOIN

---

## 🧩 6.1 Kenapa LEFT JOIN, Bukan JOIN Biasa?

Ilustrasi perbedaannya dengan data nyata:

**Data SEWA (8 baris):**
```
id_sewa: 1  2  3  4  5  6  7  8
```

**Data PEMBAYARAN (5 baris, hanya yang sudah bayar):**
```
id_sewa: 1  2  4  5  6
```

---

**Pakai JOIN (INNER JOIN):**
```
Hasil: hanya yang ada di KEDUANYA
id_sewa: 1  2  4  5  6   ← hanya 5 baris!
id_sewa 3, 7, 8 hilang → yang belum bayar tidak muncul ❌
```

**Pakai LEFT JOIN:**
```
Hasil: SEMUA dari tabel kiri (sewa), plus data dari kanan (pembayaran)
id_sewa: 1  2  3  4  5  6  7  8   ← 8 baris, semua ada ✅
id_sewa 3, 7, 8 → kolom pembayaran = NULL (belum bayar)
```

---

## 🧠 6.2 Cara Jelasin ke Anak (Analogi)

> "JOIN biasa seperti **pernikahan** — hanya yang berpasangan yang masuk."
>
> "LEFT JOIN seperti **daftar absensi** — semua siswa muncul, yang hadir diberi tanda ✅, yang tidak hadir tetap ada tapi dikosongkan."

---

---

# BAGIAN 7 — LATIHAN MANDIRI

---

## 📋 Soal Bertahap

Gunakan tabel: `penyewa`, `kamar`, `sewa`, `pembayaran`

---

### 🟢 Kelompok A — Dasar

**A1.** Tampilkan semua isi tabel pembayaran.

**A2.** Tampilkan pembayaran yang menggunakan metode `transfer`.

**A3.** Tampilkan pembayaran dengan jumlah di atas Rp750.000.

---

### 🟡 Kelompok B — JOIN

**B1.** Tampilkan nama penyewa + kamar + jumlah yang dibayar.

**B2.** Tampilkan nama penyewa + tanggal bayar + metode, urutkan dari terbaru.

**B3.** Tampilkan semua sewa beserta status bayarnya (lunas/belum).

---

### 🔵 Kelompok C — Analisis

**C1.** Berapa total uang yang sudah masuk?

**C2.** Berapa transaksi per metode pembayaran?

**C3.** Siapa saja yang belum bayar? Tampilkan nama dan nomor HP.

**C4.** Berapa total tagihan yang belum terbayar?

---

### 🔴 Kelompok D — Advanced

**D1.** Buat laporan lengkap: nama, kamar, bulan, tarif, jumlah bayar, metode, tanggal.

**D2.** Tampilkan penyewa yang punya tunggakan (belum bayar lebih dari 1 bulan).
> Petunjuk: COUNT sewa yang tidak punya pembayaran per penyewa.

**D3.** Hitung selisih antara tarif kamar dan jumlah yang dibayar (cek apakah ada yang kurang bayar).

---

## ✅ Kunci Jawaban

<details>
<summary>👆 Klik untuk lihat kunci jawaban (coba sendiri dulu!)</summary>

---

**A1.**
```sql
SELECT * FROM pembayaran;
```

**A2.**
```sql
SELECT * FROM pembayaran WHERE metode = 'transfer';
```

**A3.**
```sql
SELECT * FROM pembayaran WHERE jumlah > 750000;
```

**B1.**
```sql
SELECT p.nama, k.nomor_kamar, pb.jumlah
FROM pembayaran pb
JOIN sewa s    ON pb.id_sewa     = s.id_sewa
JOIN penyewa p ON s.id_penyewa   = p.id_penyewa
JOIN kamar k   ON s.id_kamar     = k.id_kamar;
```

**B2.**
```sql
SELECT p.nama, pb.tanggal_bayar, pb.metode
FROM pembayaran pb
JOIN sewa s    ON pb.id_sewa   = s.id_sewa
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
ORDER BY pb.tanggal_bayar DESC;
```

**B3.**
```sql
SELECT
    p.nama,
    k.nomor_kamar,
    s.bulan,
    CASE
        WHEN pb.id_pembayaran IS NOT NULL THEN 'Lunas'
        ELSE 'Belum Bayar'
    END AS status_bayar
FROM sewa s
JOIN penyewa p      ON s.id_penyewa = p.id_penyewa
JOIN kamar k        ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa = pb.id_sewa
ORDER BY s.bulan;
```

**C1.**
```sql
SELECT SUM(jumlah) AS total_masuk FROM pembayaran WHERE status = 'lunas';
```

**C2.**
```sql
SELECT metode, COUNT(*) AS jumlah_transaksi, SUM(jumlah) AS total
FROM pembayaran
GROUP BY metode
ORDER BY total DESC;
```

**C3.**
```sql
SELECT p.nama, p.no_hp, k.nomor_kamar, s.bulan
FROM sewa s
JOIN penyewa p      ON s.id_penyewa = p.id_penyewa
JOIN kamar k        ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa = pb.id_sewa
WHERE pb.id_pembayaran IS NULL
ORDER BY s.bulan;
```

**C4.**
```sql
SELECT SUM(k.harga) AS total_tunggakan
FROM sewa s
JOIN kamar k        ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa = pb.id_sewa
WHERE pb.id_pembayaran IS NULL;
```

**D1.**
```sql
SELECT
    p.nama          AS penyewa,
    k.nomor_kamar,
    s.bulan,
    k.harga         AS tarif,
    pb.jumlah       AS dibayar,
    pb.metode,
    pb.tanggal_bayar
FROM sewa s
JOIN penyewa p          ON s.id_penyewa = p.id_penyewa
JOIN kamar k            ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa    = pb.id_sewa
ORDER BY s.tahun, s.bulan, p.nama;
```

**D2.**
```sql
SELECT
    p.nama,
    p.no_hp,
    COUNT(*) AS jumlah_tunggakan
FROM sewa s
JOIN penyewa p      ON s.id_penyewa = p.id_penyewa
LEFT JOIN pembayaran pb ON s.id_sewa = pb.id_sewa
WHERE pb.id_pembayaran IS NULL
GROUP BY p.nama, p.no_hp
HAVING COUNT(*) > 1
ORDER BY jumlah_tunggakan DESC;
```

**D3.**
```sql
SELECT
    p.nama,
    k.nomor_kamar,
    k.harga         AS tarif,
    pb.jumlah       AS dibayar,
    k.harga - pb.jumlah AS selisih
FROM pembayaran pb
JOIN sewa s    ON pb.id_sewa   = s.id_sewa
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar
WHERE k.harga > pb.jumlah;
```

</details>

---

---

# BAGIAN 8 — SIMULASI UJIAN

---

## 📘 Skenario

> Owner kos "Kos Maju Jaya" meminta laporan keuangan akhir bulan.
> Gunakan database dengan 4 tabel: `penyewa`, `kamar`, `sewa`, `pembayaran`.

---

## 📝 Soal Ujian (Waktu: 45 menit)

| No | Soal                                                            | Poin |
|----|-----------------------------------------------------------------|------|
| 1  | Tampilkan semua data di tabel pembayaran                        | 5    |
| 2  | Tampilkan pembayaran yang menggunakan metode `qris`             | 5    |
| 3  | Tampilkan nama penyewa, kamar, jumlah bayar, dan metode         | 15   |
| 4  | Tampilkan siapa saja yang belum bayar beserta nomor HP          | 20   |
| 5  | Hitung total uang yang sudah masuk                              | 10   |
| 6  | Tampilkan rekap per metode: berapa transaksi dan total uangnya  | 15   |
| 7  | Buat laporan lengkap semua sewa + status bayar                  | 20   |
| 8  | Hitung total tagihan yang belum terbayar                        | 10   |

**Total: 100 poin**

---

## ✅ Kunci Jawaban Ujian

<details>
<summary>👆 Klik untuk lihat kunci jawaban ujian</summary>

**Soal 1:**
```sql
SELECT * FROM pembayaran;
```

**Soal 2:**
```sql
SELECT * FROM pembayaran WHERE metode = 'qris';
```

**Soal 3:**
```sql
SELECT
    p.nama,
    k.nomor_kamar,
    pb.jumlah,
    pb.metode
FROM pembayaran pb
JOIN sewa s    ON pb.id_sewa   = s.id_sewa
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar;
```

**Soal 4:**
```sql
SELECT
    p.nama,
    p.no_hp,
    k.nomor_kamar,
    s.bulan,
    k.harga AS tagihan
FROM sewa s
JOIN penyewa p          ON s.id_penyewa = p.id_penyewa
JOIN kamar k            ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa    = pb.id_sewa
WHERE pb.id_pembayaran IS NULL
ORDER BY s.bulan;
```

**Soal 5:**
```sql
SELECT SUM(jumlah) AS total_uang_masuk FROM pembayaran;
```

**Soal 6:**
```sql
SELECT
    metode,
    COUNT(*)    AS jumlah_transaksi,
    SUM(jumlah) AS total
FROM pembayaran
GROUP BY metode
ORDER BY total DESC;
```

**Soal 7:**
```sql
SELECT
    p.nama          AS penyewa,
    k.nomor_kamar,
    s.bulan,
    k.harga         AS tarif,
    CASE
        WHEN pb.id_pembayaran IS NOT NULL THEN 'Lunas'
        ELSE 'Belum Bayar'
    END             AS status,
    pb.metode,
    pb.tanggal_bayar
FROM sewa s
JOIN penyewa p          ON s.id_penyewa = p.id_penyewa
JOIN kamar k            ON s.id_kamar   = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa    = pb.id_sewa
ORDER BY s.tahun, s.bulan, p.nama;
```

**Soal 8:**
```sql
SELECT SUM(k.harga) AS total_tunggakan
FROM sewa s
JOIN kamar k            ON s.id_kamar = k.id_kamar
LEFT JOIN pembayaran pb ON s.id_sewa  = pb.id_sewa
WHERE pb.id_pembayaran IS NULL;
```

</details>

---

---

# BAGIAN 9 — INSIGHT & JEMBATAN KE API

---

## 🧠 9.1 Pelajaran Penting dari Modul Ini

| Konsep         | Yang Dipelajari                                    |
|----------------|----------------------------------------------------|
| Desain tabel   | Kapan harus pisah tabel, kapan tidak               |
| UNIQUE FK      | 1 sewa hanya boleh 1 pembayaran                    |
| LEFT JOIN      | Cara menampilkan data yang "tidak punya pasangan"  |
| IS NULL        | Cara mendeteksi data yang belum lengkap            |
| COALESCE       | Cara menangani nilai NULL di tampilan              |
| CASE WHEN      | Cara membuat kolom kondisional (if-else di SQL)    |

---

## 🚀 9.2 Dari Query ke API Endpoint

Query yang baru kamu pelajari langsung bisa jadi endpoint:

| Query                                  | Endpoint API                   |
|----------------------------------------|--------------------------------|
| Semua sewa + status bayar              | `GET /laporan/pembayaran`      |
| Siapa yang belum bayar                 | `GET /pembayaran/tunggakan`    |
| Proses pembayaran baru                 | `POST /pembayaran`             |
| Total uang masuk bulan ini             | `GET /keuangan/rekap`          |

---

## 🔧 9.3 Preview Kode FastAPI

```python
@app.get("/pembayaran/tunggakan")
def cek_tunggakan():
    conn = get_db()
    cur = conn.cursor()
    cur.execute("""
        SELECT p.nama, p.no_hp, k.nomor_kamar, s.bulan, k.harga
        FROM sewa s
        JOIN penyewa p          ON s.id_penyewa = p.id_penyewa
        JOIN kamar k            ON s.id_kamar   = k.id_kamar
        LEFT JOIN pembayaran pb ON s.id_sewa    = pb.id_sewa
        WHERE pb.id_pembayaran IS NULL
        ORDER BY s.bulan
    """)
    rows = cur.fetchall()
    conn.close()
    return [
        {"nama": r[0], "hp": r[1], "kamar": r[2], "bulan": r[3], "tagihan": r[4]}
        for r in rows
    ]

@app.post("/pembayaran")
def bayar(id_sewa: int, jumlah: float, metode: str):
    conn = get_db()
    cur = conn.cursor()
    cur.execute("""
        INSERT INTO pembayaran (id_sewa, tanggal_bayar, jumlah, metode, status)
        VALUES (%s, CURRENT_DATE, %s, %s, 'lunas')
    """, (id_sewa, jumlah, metode))
    conn.commit()
    conn.close()
    return {"pesan": "Pembayaran berhasil dicatat"}
```

---

## 🎯 9.4 Rangkuman Alur Lengkap

```
Dunia nyata:
Owner kos ingin tahu siapa yang belum bayar

     ↓ (diterjemahkan ke)

Query SQL:
LEFT JOIN pembayaran → WHERE IS NULL

     ↓ (dibungkus jadi)

API Endpoint:
GET /pembayaran/tunggakan

     ↓ (dikonsumsi oleh)

Aplikasi / Website / WhatsApp Bot
yang mengirim reminder ke penyewa
```

> **"Dari 1 baris SQL, lahir 1 fitur aplikasi nyata."**

---

---

# 📌 CHEAT SHEET — Konsep Baru di Modul Ini

```sql
-- CEK YANG BELUM PUNYA PASANGAN (belum bayar)
LEFT JOIN tabel_lain ON kondisi
WHERE tabel_lain.id IS NULL

-- NILAI DEFAULT KALAU NULL
COALESCE(kolom, 'nilai_default')

-- KOLOM KONDISIONAL (if-else di SQL)
CASE
    WHEN kondisi THEN 'hasil_a'
    ELSE 'hasil_b'
END AS nama_kolom

-- TOTAL UANG
SUM(jumlah)

-- PUNYA LEBIH DARI N (filter setelah GROUP BY)
GROUP BY kolom
HAVING COUNT(*) > 1
```

---

*Modul ini adalah kelanjutan dari:*
**Use Case → ERD → Docker PostgreSQL → Table → Insert → Query → [API]**

*File sebelumnya: `kos-data.md`*

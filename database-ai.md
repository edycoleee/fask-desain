# 🧠 Fondamental Database yang Wajib Dikuasai
### Peta Ilmu untuk Masuk ke Aplikasi Dunia Nyata

> Dokumen ini adalah **peta jalan (roadmap)** bagi siswa SMA yang ingin
> bisa membangun sistem nyata: kos, toko, apotek, rumah sakit, pinjaman, onlineshop.
>
> Bukan tentang hafal syntax — tapi tentang **cara berpikir data**.

---

## 🗺️ Gambaran Besar

```
FONDASI              STRUKTUR             MANIPULASI           ANALISIS
───────────          ──────────           ────────────         ─────────
Apa itu data?   →   Desain tabel    →    Query data      →    Laporan & insight
Relasi antar        Constraint           JOIN multi tabel      Aggregasi
entitas             Primary/Foreign Key  Transaksi             Subquery
Normalisasi         Tipe data            Error handling        Index & performa
```

---

---

# LEVEL 1 — FONDASI BERPIKIR DATA

> Sebelum nulis SQL satu baris pun, ini yang harus dipahami dulu.

---

## 📌 1.1 Entitas dan Atribut

**Entitas** = benda/orang/kejadian yang datanya perlu disimpan.
**Atribut** = sifat/detail dari entitas tersebut.

```
Contoh sistem kos:

Entitas PENYEWA          Entitas KAMAR            Entitas SEWA
───────────────          ─────────────            ────────────
nama                     nomor_kamar              tanggal mulai
no_hp                    tipe                     tanggal selesai
email                    harga                    status
alamat asal              fasilitas                jumlah bayar
```

> Cara mikir: **"Benda apa yang perlu dicatat sistem ini?"**
> Setiap jawaban = satu tabel.

---

## 📌 1.2 Relasi Antar Entitas

Tiga tipe relasi yang selalu muncul di semua sistem:

### One-to-One (1:1)
```
PENYEWA ────────── PROFIL_DETAIL
Satu penyewa punya satu profil detail.
Contoh: user & biodata lengkap, pasien & kartu BPJS
```

### One-to-Many (1:N)
```
KAMAR ─────────── SEWA (banyak)
Satu kamar bisa disewa berkali-kali (beda bulan).
Ini relasi paling umum di semua sistem.
```

### Many-to-Many (N:N) → selalu butuh tabel perantara
```
PRODUK ──── ORDER_ITEM ──── ORDER
Satu order bisa punya banyak produk.
Satu produk bisa ada di banyak order.

Tabel ORDER_ITEM adalah tabel perantara (junction table).
```

> **Wajib paham:** Setiap kali ada relasi N:N, selalu ada tabel ketiga di tengahnya.

---

## 📌 1.3 ERD (Entity Relationship Diagram)

ERD adalah **gambar struktur database** sebelum mulai coding.
Tanpa ERD → tabel berantakan → aplikasi sulit dikembangkan.

Simbol dasar:

```
[ Kotak ]    = Entitas (tabel)
( Elips )    = Atribut (kolom)
─────────    = Relasi
  1    N     = Kardinalitas (berapa banyak)
```

> Aturan: **Selalu gambar ERD dulu sebelum CREATE TABLE.**
> Di dunia kerja: ERD disetujui tim sebelum satu baris kode pun ditulis.

---

## 📌 1.4 Normalisasi (Kenapa Tabel Harus Dipisah)

Normalisasi = proses memecah tabel agar **tidak ada data yang redundan (duplikat)**.

### Contoh tabel BURUK (belum dinormalisasi):

```
┌──────────────────────────────────────────────────────────┐
│ SEWA                                                     │
│ nama_penyewa | no_hp        | nomor_kamar | harga | bulan│
│──────────────────────────────────────────────────────────│
│ Budi         | 081234567890 | A1          | 750000| 1    │
│ Budi         | 081234567890 | A1          | 750000| 2    │← duplikat!
│ Siti         | 082345678901 | A2          | 750000| 1    │
└──────────────────────────────────────────────────────────┘
```

Masalah: kalau no_hp Budi berubah, harus update di semua baris!

### Tabel BENAR (sudah dinormalisasi):

```
PENYEWA              KAMAR               SEWA
───────              ─────               ────
id_penyewa           id_kamar            id_sewa
nama                 nomor_kamar         id_penyewa (FK)
no_hp                harga               id_kamar (FK)
                                         bulan
```

> **Aturan sederhana normalisasi:**
> "Setiap data hanya disimpan di satu tempat.
> Kalau perlu di tempat lain, pakai ID-nya saja (Foreign Key)."

---

---

# LEVEL 2 — STRUKTUR TABEL

> Cara merancang tabel yang benar, kuat, dan aman.

---

## 📌 2.1 Tipe Data — Pilih yang Tepat

Memilih tipe data yang salah bisa menyebabkan:
- Data korup
- Perhitungan salah
- Performa lambat

| Tipe Data          | Gunakan Untuk                        | Jangan Gunakan Untuk             |
|--------------------|--------------------------------------|----------------------------------|
| `SERIAL / BIGSERIAL` | ID yang auto-increment             | Data lain                        |
| `VARCHAR(n)`       | Teks pendek dengan batas karakter    | Teks yang panjangnya tidak menentu |
| `TEXT`             | Teks panjang (deskripsi, catatan)    | ID atau kode                     |
| `INT`              | Angka bulat (bulan, tahun, jumlah)   | Uang (bisa overflow)             |
| `NUMERIC(p,s)`     | Uang, harga, berat (presisi penting) | Angka yang tidak butuh presisi   |
| `BOOLEAN`          | Ya/Tidak (aktif, verified, deleted)  | Status yang punya banyak nilai   |
| `DATE`             | Tanggal saja                         | Waktu yang butuh jam/menit       |
| `TIMESTAMP`        | Tanggal + jam (log, transaksi)       | Tanggal lahir                    |
| `JSONB`            | Data fleksibel/tidak terstruktur     | Data yang relasional             |

---

## 📌 2.2 Constraint — Penjaga Aturan Bisnis

Constraint adalah aturan yang dijaga otomatis oleh database.

```sql
-- PRIMARY KEY: identitas unik setiap baris
id_penyewa SERIAL PRIMARY KEY

-- NOT NULL: kolom wajib diisi
nama VARCHAR(100) NOT NULL

-- UNIQUE: nilai tidak boleh sama
email VARCHAR(100) UNIQUE
nomor_kamar VARCHAR(10) UNIQUE

-- DEFAULT: nilai otomatis jika tidak diisi
status VARCHAR(10) DEFAULT 'aktif'
created_at TIMESTAMP DEFAULT NOW()

-- CHECK: batasi nilai yang diperbolehkan
harga NUMERIC CHECK (harga > 0)
bulan INT CHECK (bulan BETWEEN 1 AND 12)
status VARCHAR CHECK (status IN ('aktif', 'nonaktif'))

-- FOREIGN KEY: hubungkan ke tabel lain
id_penyewa INT REFERENCES penyewa(id_penyewa)

-- UNIQUE kombinasi: gabungan kolom harus unik
UNIQUE (id_kamar, bulan, tahun)
-- → 1 kamar tidak bisa disewa 2 orang di bulan yang sama
```

> **Prinsip:** Semakin banyak constraint yang tepat, semakin sedikit bug di aplikasi.
> Database yang menjaga aturan → programmer tidak perlu cek satu-satu di kode.

---

## 📌 2.3 Primary Key vs Foreign Key

```
TABEL PENYEWA                    TABEL SEWA
─────────────                    ──────────
id_penyewa (PRIMARY KEY) ◄───── id_penyewa (FOREIGN KEY)
nama
no_hp
```

- **Primary Key (PK):** identitas unik di tabelnya sendiri
- **Foreign Key (FK):** pointer ke Primary Key tabel lain

> **Aturan FK:** Nilai FK harus ada dulu di tabel yang dituju.
> Insert ke `sewa` dengan `id_penyewa = 99` → ERROR jika penyewa 99 tidak ada.
> Ini disebut **referential integrity** — database menjaga konsistensi data antar tabel.

---

## 📌 2.4 Soft Delete vs Hard Delete

Di aplikasi nyata, data **jarang benar-benar dihapus**.

```sql
-- Hard Delete: data hilang selamanya (berbahaya!)
DELETE FROM penyewa WHERE id_penyewa = 1;

-- Soft Delete: data ditandai, tapi tetap ada (lebih aman)
ALTER TABLE penyewa ADD COLUMN deleted_at TIMESTAMP;
ALTER TABLE penyewa ADD COLUMN is_active BOOLEAN DEFAULT true;

-- "Hapus" penyewa:
UPDATE penyewa SET is_active = false, deleted_at = NOW()
WHERE id_penyewa = 1;

-- Query yang benar (filter yang aktif saja):
SELECT * FROM penyewa WHERE is_active = true;
```

> **Kenapa penting:** Di sistem keuangan, medis, atau hukum — data tidak boleh hilang.
> Audit trail (jejak perubahan) adalah kebutuhan wajib.

---

---

# LEVEL 3 — MANIPULASI DATA (DML)

> Cara mengambil, memasukkan, mengubah, dan menghapus data dengan benar.

---

## 📌 3.1 CRUD — Empat Operasi Dasar

```sql
-- CREATE → INSERT
INSERT INTO penyewa (nama, no_hp) VALUES ('Budi', '081234567890');

-- READ → SELECT
SELECT * FROM penyewa WHERE nama = 'Budi';

-- UPDATE
UPDATE penyewa SET no_hp = '089999999999' WHERE id_penyewa = 1;

-- DELETE (gunakan soft delete di produksi!)
DELETE FROM penyewa WHERE id_penyewa = 1;
```

> CRUD = fondasi semua fitur aplikasi.
> Setiap tombol di aplikasi ("Simpan", "Edit", "Hapus") = satu operasi CRUD.

---

## 📌 3.2 SELECT Lanjutan

```sql
-- Filter dengan banyak kondisi
SELECT * FROM sewa
WHERE bulan = 1 AND tahun = 2026 AND status = 'pending';

-- Pencarian teks
SELECT * FROM penyewa WHERE nama LIKE '%budi%';

-- Range
SELECT * FROM kamar WHERE harga BETWEEN 500000 AND 1000000;

-- Dalam daftar
SELECT * FROM kamar WHERE tipe IN ('AC', 'VIP');

-- Urutkan dan batasi
SELECT * FROM pembayaran ORDER BY tanggal_bayar DESC LIMIT 10;

-- Kolom terhitung
SELECT nama, harga, harga * 12 AS harga_setahun FROM kamar;

-- Hapus duplikat
SELECT DISTINCT tipe FROM kamar;
```

---

## 📌 3.3 JOIN — Inti dari Database Relasional

Ini yang paling sering salah dan paling penting:

```sql
-- INNER JOIN: hanya baris yang punya pasangan di kedua tabel
SELECT p.nama, k.nomor_kamar
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar;

-- LEFT JOIN: semua dari tabel kiri, pasangan dari kanan (NULL jika tidak ada)
SELECT k.nomor_kamar, s.bulan
FROM kamar k
LEFT JOIN sewa s ON k.id_kamar = s.id_kamar;
-- → kamar yang belum disewa tetap muncul

-- RIGHT JOIN: kebalikan LEFT JOIN (jarang dipakai)

-- SELF JOIN: gabungkan tabel dengan dirinya sendiri
-- Contoh: cari karyawan dan nama manajernya (keduanya di tabel karyawan)
SELECT k.nama AS karyawan, m.nama AS manajer
FROM karyawan k
JOIN karyawan m ON k.id_manajer = m.id_karyawan;
```

**Kapan pakai JOIN mana:**

| Situasi                                         | JOIN yang Dipakai |
|-------------------------------------------------|-------------------|
| Tampilkan data yang punya relasi di kedua tabel | INNER JOIN        |
| Tampilkan semua + data relasi (boleh kosong)    | LEFT JOIN         |
| Cari data yang TIDAK punya relasi               | LEFT JOIN + IS NULL |

---

## 📌 3.4 Aggregasi — Analisis Data

```sql
COUNT(*)          -- hitung baris
SUM(kolom)        -- jumlahkan nilai
AVG(kolom)        -- rata-rata
MAX(kolom)        -- nilai terbesar
MIN(kolom)        -- nilai terkecil

-- Contoh nyata:
SELECT
    k.tipe,
    COUNT(*)             AS jumlah_kamar,
    AVG(k.harga)         AS rata_harga,
    MIN(k.harga)         AS termurah,
    MAX(k.harga)         AS termahal
FROM kamar k
GROUP BY k.tipe;

-- Filter hasil GROUP BY (pakai HAVING, bukan WHERE)
SELECT id_penyewa, COUNT(*) AS total_sewa
FROM sewa
GROUP BY id_penyewa
HAVING COUNT(*) > 2;   -- hanya penyewa yang sewa lebih dari 2 kali
```

---

## 📌 3.5 Subquery — Query di Dalam Query

```sql
-- Cari penyewa yang pernah menyewa kamar VIP
SELECT nama FROM penyewa
WHERE id_penyewa IN (
    SELECT s.id_penyewa
    FROM sewa s
    JOIN kamar k ON s.id_kamar = k.id_kamar
    WHERE k.tipe = 'VIP'
);

-- Kamar dengan harga di atas rata-rata
SELECT * FROM kamar
WHERE harga > (SELECT AVG(harga) FROM kamar);
```

---

## 📌 3.6 Transaksi — All or Nothing

Ini sangat penting di sistem keuangan:

```sql
-- Bayangan: transfer uang antar rekening
-- Harus berhasil dua-duanya, atau gagal dua-duanya

BEGIN;

    UPDATE rekening SET saldo = saldo - 500000 WHERE id = 1;  -- kurangi pengirim
    UPDATE rekening SET saldo = saldo + 500000 WHERE id = 2;  -- tambah penerima

COMMIT;   -- kalau semua berhasil, simpan
-- ROLLBACK; ← kalau ada error, batalkan semuanya
```

> **Kenapa penting:** Tanpa transaksi, bisa terjadi uang berkurang di pengirim tapi tidak masuk ke penerima. Ini bencana di sistem keuangan.
>
> Ini yang disebut sifat **ACID:** Atomicity, Consistency, Isolation, Durability.

---

---

# LEVEL 4 — POLA DESAIN DI APLIKASI NYATA

> Setiap jenis aplikasi punya pola tabel yang berulang. Pelajari polanya.

---

## 📌 4.1 Pola Universal yang Muncul di Semua Sistem

### Pola 1: Users & Roles (siapa bisa apa)
```
USERS ──── USER_ROLES ──── ROLES ──── ROLE_PERMISSIONS ──── PERMISSIONS
```
Muncul di: semua aplikasi yang punya login

### Pola 2: Master Data & Transaksi
```
PRODUK (master) ──── ORDER_ITEM (transaksi) ──── ORDER (transaksi)
OBAT (master)   ──── RESEP_ITEM (transaksi) ──── RESEP (transaksi)
KAMAR (master)  ──── SEWA (transaksi)
```
Muncul di: toko, apotek, kos, hotel

### Pola 3: Parent & Child (header & detail)
```
ORDER (header)  ──── ORDER_ITEM (detail baris per baris)
INVOICE         ──── INVOICE_LINE
PASIEN          ──── RIWAYAT_KUNJUNGAN
```

### Pola 4: Status & Timeline
```
ORDER → 'pending' → 'dibayar' → 'diproses' → 'dikirim' → 'selesai'
```
Selalu ada kolom `status` + `updated_at` untuk audit

### Pola 5: Soft Delete + Audit Trail
```
is_active BOOLEAN DEFAULT true
created_at TIMESTAMP DEFAULT NOW()
updated_at TIMESTAMP
deleted_at TIMESTAMP
created_by INT REFERENCES users(id)
```

---

## 📌 4.2 Pemetaan Fondamental ke Aplikasi Nyata

| Fondamental        | Kos       | Toko Online | Apotek    | RS/SIMRS  | Pinjol    | E-commerce |
|--------------------|-----------|-------------|-----------|-----------|-----------|------------|
| ERD & Relasi       | ✅        | ✅          | ✅        | ✅        | ✅        | ✅         |
| Normalisasi        | ✅        | ✅          | ✅        | ✅        | ✅        | ✅         |
| PRIMARY/FK         | ✅        | ✅          | ✅        | ✅        | ✅        | ✅         |
| INSERT/UPDATE      | ✅        | ✅          | ✅        | ✅        | ✅        | ✅         |
| JOIN (4+ tabel)    | ✅        | ✅✅        | ✅✅      | ✅✅✅    | ✅✅      | ✅✅✅     |
| LEFT JOIN + NULL   | ✅        | ✅          | ✅✅      | ✅✅      | ✅✅      | ✅         |
| Aggregasi + GROUP  | ✅        | ✅✅        | ✅✅      | ✅✅      | ✅✅✅    | ✅✅✅     |
| Transaksi (ACID)   | ✅        | ✅✅        | ✅✅✅    | ✅✅✅    | ✅✅✅    | ✅✅✅     |
| Subquery           | -         | ✅          | ✅        | ✅✅      | ✅✅      | ✅✅       |
| Soft Delete        | ✅        | ✅✅        | ✅✅✅    | ✅✅✅    | ✅✅✅    | ✅✅       |

✅ = perlu | ✅✅ = sering dipakai | ✅✅✅ = sangat kritis

---

## 📌 4.3 Tabel Khas per Domain Aplikasi

### 🏠 Sistem Kos
```
penyewa, kamar, sewa, pembayaran, tagihan, kontrak
```

### 🛒 Toko Online / E-commerce
```
users, produk, kategori, stok, order, order_item,
pembayaran, pengiriman, ulasan, alamat, voucher
```

### 💊 Apotek
```
obat, kategori_obat, stok_obat, supplier, pembelian,
resep, resep_item, penjualan, penjualan_item, pasien
```

### 🏥 Rumah Sakit (SIMRS)
```
pasien, dokter, poli, jadwal_dokter, antrian,
rekam_medis, diagnosa, tindakan, obat, resep,
kamar_inap, rawat_inap, tagihan, pembayaran, bpjs
```

### 💰 Pinjaman Online (Pinjol)
```
nasabah, verifikasi_kyc, produk_pinjaman, pengajuan,
pencairan, cicilan, jadwal_angsuran, pembayaran_cicilan,
denda, kolektibilitas, blacklist
```

---

---

# LEVEL 5 — TOPIK LANJUTAN (Setelah Dasar Kuat)

> Ini bukan untuk dipelajari sekarang, tapi untuk diketahui tujuannya.

---

## 📌 5.1 Index — Percepat Query

```sql
-- Tanpa index: database scan semua baris (lambat di jutaan data)
-- Dengan index: langsung loncat ke lokasi data (cepat)

CREATE INDEX idx_sewa_bulan ON sewa(bulan);
CREATE INDEX idx_penyewa_nama ON penyewa(nama);
```

> Kapan perlu: kolom yang sering dipakai di WHERE, JOIN, ORDER BY, dan datanya besar.

---

## 📌 5.2 View — Query yang Disimpan

```sql
-- Buat tampilan laporan yang sering dipakai
CREATE VIEW laporan_sewa AS
SELECT p.nama, k.nomor_kamar, s.bulan, s.status
FROM sewa s
JOIN penyewa p ON s.id_penyewa = p.id_penyewa
JOIN kamar k   ON s.id_kamar   = k.id_kamar;

-- Pakai seperti tabel biasa
SELECT * FROM laporan_sewa WHERE status = 'pending';
```

---

## 📌 5.3 Stored Procedure & Function

```sql
-- Fungsi: hitung total tunggakan seorang penyewa
CREATE OR REPLACE FUNCTION total_tunggakan(p_id INT)
RETURNS NUMERIC AS $$
    SELECT SUM(k.harga)
    FROM sewa s
    JOIN kamar k ON s.id_kamar = k.id_kamar
    LEFT JOIN pembayaran pb ON s.id_sewa = pb.id_sewa
    WHERE s.id_penyewa = p_id AND pb.id_pembayaran IS NULL;
$$ LANGUAGE sql;

-- Pakai:
SELECT total_tunggakan(1);
```

---

## 📌 5.4 Trigger — Aksi Otomatis

```sql
-- Otomatis update stok saat ada penjualan
CREATE OR REPLACE FUNCTION kurangi_stok()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE produk SET stok = stok - NEW.jumlah
    WHERE id_produk = NEW.id_produk;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_penjualan
AFTER INSERT ON penjualan_item
FOR EACH ROW EXECUTE FUNCTION kurangi_stok();
```

---

## 📌 5.5 Window Function — Analisis Lanjutan

```sql
-- Ranking kamar berdasarkan frekuensi sewa
SELECT
    nomor_kamar,
    COUNT(*) AS total_sewa,
    RANK() OVER (ORDER BY COUNT(*) DESC) AS peringkat
FROM sewa s
JOIN kamar k ON s.id_kamar = k.id_kamar
GROUP BY nomor_kamar;
```

---

---

# LEVEL 6 — DATABASE DI ERA AI

---

## 📌 6.1 Mengapa Fondamental Tetap Wajib di Era AI

```
Yang AI bisa lakukan:            Yang AI TIDAK bisa lakukan:
────────────────────             ──────────────────────────
✅ Menulis SQL dari prompt       ❌ Tahu konteks bisnis kamu
✅ Menyarankan struktur tabel    ❌ Memutuskan aturan bisnis
✅ Debug error syntax            ❌ Verifikasi apakah hasilnya benar
✅ Konversi query antar DB       ❌ Bertanggung jawab atas kesalahan
✅ Optimasi query sederhana      ❌ Desain arsitektur data yang baik
```

---

## 📌 6.2 Skill Baru: Prompt Engineering untuk Database

Di era AI, kamu tidak hanya belajar SQL — tapi belajar **cara bertanya ke AI dengan tepat**:

```
Prompt buruk:
"buatkan query database"
→ AI bingung, hasilnya tidak berguna

Prompt bagus:
"Saya punya tabel: penyewa(id, nama, no_hp), kamar(id, nomor, harga),
sewa(id, id_penyewa FK, id_kamar FK, bulan, tahun),
pembayaran(id, id_sewa FK UNIQUE, jumlah, tanggal).
Tolong buat query untuk menampilkan nama penyewa, nomor kamar,
dan status bayar (lunas/belum) untuk bulan Januari 2026.
Gunakan LEFT JOIN karena ada yang belum bayar."

→ AI bisa hasilkan query yang tepat
```

> Untuk bisa membuat prompt yang bagus, kamu HARUS paham fondamental database.
> Tanpa itu, kamu tidak bisa menjelaskan struktur datamu ke AI dengan benar.

---

## 📌 6.3 Cara Verifikasi Hasil AI

Setelah AI menghasilkan query, lakukan ini:

```
1. BACA hasilnya — apakah masuk akal?
2. CEK tipe JOIN — apakah INNER atau LEFT? Sudah tepat?
3. CEK kondisi WHERE — apakah filter benar?
4. JALANKAN dengan data kecil dulu — cek jumlah baris
5. BANDINGKAN dengan ekspektasi — apakah jumlahnya logis?
6. TEST edge case — bagaimana jika datanya kosong? NULL?
```

---

---

# 📊 ROADMAP BELAJAR YANG DISARANKAN

---

## Fase 1 — Fondasi (1-2 bulan, level SMA)
```
✅ ERD & relasi (1:1, 1:N, N:N)
✅ Normalisasi dasar
✅ CREATE TABLE + constraint
✅ INSERT, UPDATE, DELETE
✅ SELECT + WHERE + ORDER BY + LIMIT
✅ INNER JOIN & LEFT JOIN
✅ GROUP BY + COUNT, SUM, AVG
```

## Fase 2 — Intermediate (2-3 bulan, bisa mulai proyek)
```
⬜ Subquery
⬜ Transaksi (BEGIN, COMMIT, ROLLBACK)
⬜ Index dasar
⬜ View
⬜ Soft delete + audit column
⬜ Desain 1 aplikasi kecil end-to-end
```

## Fase 3 — Advanced (3-6 bulan, level junior developer)
```
⬜ Window function
⬜ Stored procedure & trigger
⬜ Query optimization & EXPLAIN ANALYZE
⬜ Database migration (Alembic, Flyway)
⬜ ORM (SQLAlchemy, Prisma, Eloquent)
⬜ Database design pattern (audit log, multi-tenant)
```

---

## 🎯 Satu Kalimat Penutup

> **Programmer yang paham database adalah programmer yang paham cara berpikir sistem.**
> Semua aplikasi — sekecil apapun — pada akhirnya tentang menyimpan, mengambil,
> dan menjaga konsistensi data. Kuasai fondamentalnya, dan kamu bisa masuk ke domain apapun.

---

*Dokumen ini adalah bagian dari seri belajar:*
**Use Case → ERD → PostgreSQL → Table → Insert → Query → API**

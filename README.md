# motocare-erd-system.md
# 🏍️ MotoCare Pro — Sistem Informasi Manajemen Bengkel & Servis Motor

Dokumentasi ini berisi perancangan arsitektur basis data relasional (*Entity Relationship Diagram*), inventarisasi entitas master dan transaksi, penentuan kunci (*Primary Key* & *Foreign Key*), serta implementasi aplikasi web terintegrasi untuk operasional bengkel servis motor.

---

## 🔗 Tautan Aplikasi Live (Online)

Sistem ini dibangun dalam arsitektur **dua aplikasi web terpisah** yang terhubung secara *real-time* ke satu basis data bersama:

1. **Web 1 — Architect Portal (Dokumentasi ERD, Kamus Data & SQL):**  
   `https://[username-anda].github.io/[nama-repo]/?app=architect`
2. **Web 2 — Cloud POS & Workshop Live System (Aplikasi Kasir & Operasional Bengkel):**  
   `https://[username-anda].github.io/[nama-repo]/?app=operasional`

*(Ganti `[username-anda]` dan `[nama-repo]` dengan URL GitHub Pages Anda)*

---

## 📋 1. Inventarisasi Entitas

Sistem memisahkan entitas menjadi **5 Tabel Master** (data referensi utama yang jarang berubah) dan **4 Tabel Transaksi** (data aktivitas harian yang terus bertambah).

### A. Tabel Master (5 Entitas)
1. **`pelanggan`** — Menyimpan profil pemilik kendaraan yang datang melakukan servis.
2. **`kendaraan`** — Menyimpan data unit motor milik pelanggan.
3. **`mekanik`** — Menyimpan data teknisi bengkel beserta spesialisasi keahliannya.
4. **`layanan_jasa`** — Menyimpan katalog jenis servis dan tarif standar jasa.
5. **`sparepart`** — Menyimpan data inventaris suku cadang, harga jual, dan jumlah stok gudang.

### B. Tabel Transaksi (4 Entitas)
6. **`work_order`** — Header Perintah Kerja Bengkel (PKB) yang mencatat waktu masuk, keluhan, dan penugasan mekanik.
7. **`detail_servis_jasa`** — Tabel detail yang mencatat rincian jasa yang dikerjakan pada satu *Work Order*.
8. **`detail_servis_part`** — Tabel detail yang mencatat rincian suku cadang yang terpakai pada satu *Work Order*.
9. **`pembayaran`** — Mencatat pelunasan tagihan, metode pembayaran, dan nomor *invoice* resmi.

---

## 🗄️ 2. Struktur Tabel & Penentuan Primary Key (PK)

### Tabel Master

| Nama Tabel | Primary Key (PK) | Foreign Key (FK) | Kolom Utama Lainnya |
| :--- | :--- | :--- | :--- |
| **`pelanggan`** | `id_pelanggan` | — | `nama_pelanggan`, `no_hp`, `alamat`, `tgl_daftar` |
| **`kendaraan`** | `no_polisi` | `id_pelanggan` | `merk`, `tipe_motor`, `tahun`, `no_rangka` |
| **`mekanik`** | `id_mekanik` | — | `nama_mekanik`, `spesialisasi`, `status_aktif` |
| **`layanan_jasa`** | `id_jasa` | — | `nama_jasa`, `kategori`, `biaya_jasa`, `estimasi_menit` |
| **`sparepart`** | `kode_part` | — | `nama_part`, `satuan`, `harga_jual`, `stok` |

### Tabel Transaksi

| Nama Tabel | Primary Key (PK) | Foreign Key (FK) | Kolom Utama Lainnya |
| :--- | :--- | :--- | :--- |
| **`work_order`** | `no_wo` | `no_polisi`, `id_mekanik` | `tgl_masuk`, `km_saat_ini`, `keluhan`, `status_wo` |
| **`detail_servis_jasa`** | `id_detail_jasa` | `no_wo`, `id_jasa` | `biaya_deal`, `catatan_teknis` |
| **`detail_servis_part`** | `id_detail_part` | `no_wo`, `kode_part` | `qty`, `harga_satuan`, `subtotal` |
| **`pembayaran`** | `no_invoice` | `no_wo` *(Unique)* | `tgl_bayar`, `total_tagihan`, `metode_bayar`, `kasir` |

---

## 🔗 3. Relasi & Kardinalitas ERD

1. **`pelanggan` (1) ──< (N) `kendaraan`**  
   Satu pelanggan dapat memiliki satu atau lebih unit kendaraan.
2. **`kendaraan` (1) ──< (N) `work_order`**  
   Satu kendaraan dapat masuk bengkel berkali-kali (riwayat servis).
3. **`mekanik` (1) ──< (N) `work_order`**  
   Satu mekanik dapat menangani banyak *Work Order* secara bergantian.
4. **`work_order` (1) ──< (N) `detail_servis_jasa` >── (1) `layanan_jasa`**  
   Memecah relasi *Many-to-Many* antara *Work Order* dan katalog jasa.
5. **`work_order` (1) ──< (N) `detail_servis_part` >── (1) `sparepart`**  
   Memecah relasi *Many-to-Many* antara *Work Order* dan stok suku cadang.
6. **`work_order` (1) ──── (1) `pembayaran`**  
   Satu *Work Order* yang selesai menghasilkan tepat satu bukti *invoice* pembayaran.

---

## 💡 4. Poin Kunci Penjelasan Saat Presentasi

* **Mengapa `no_polisi` dijadikan PK pada `kendaraan`?**  
  Nomor polisi bersifat unik untuk setiap unit motor di jalan raya dan memudahkan kasir saat mencari riwayat servis kendaraan tanpa perlu menghafal kode ID buatan.
* **Mengapa harga disimpan ulang di tabel detail (`biaya_deal` & `harga_satuan`)?**  
  Untuk menjaga integritas data historis. Jika di masa depan harga sparepart atau tarif jasa naik di tabel master, nilai transaksi pada *invoice* lama tidak ikut berubah.
* **Bagaimana sinkronisasi antar 2 web bekerja?**  
  Saat kasir membuat *Work Order* atau memproses pembayaran di **Web 2 (POS)**, sistem otomatis mengurangi stok di tabel `sparepart`, menambahkan baris transaksi baru, dan langsung memperbarui jumlah *record* pada diagram ERD di **Web 1 (Architect Portal)** secara *real-time*.

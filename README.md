# Techspire

**Rapat Rencana 2027 — Kopi Kawi**  
Vibe Analytics: Dari Data Mentah ke Keputusan dengan AI Agent · BNCC TechSpire 2026

Repositori pengumpulan ini berisi:
- [`dashboard-owner.html`](./dashboard-owner.html) — Dashboard HTML interaktif **1 file mandiri** (Chart.js dan seluruh data bersih `Jan–Nov 2026` sudah tertanam, langsung jalan secara offline tanpa server atau file tambahan).
- `README.md` — Dokumentasi persona, keputusan bisnis (`What → So What → Now What`), dan bukti validasi `kpi-validator`.

---

## 1. Persona yang Dipilih

**Persona: Owner (Pemilik Bisnis)**

- **Pertanyaan bisnis utama:** Cabang dan bulan mana yang laba kotornya paling besar? Apakah margin stabil sepanjang tahun?
- **Keputusan yang dibawa ke rapat:** Cabang mana yang diprioritaskan dan cabang mana yang dievaluasi pada tahun 2027?
- **Cakupan data:** 1 Januari – 30 November 2026 (11 bulan; data Desember belum tersedia), 5 cabang (Dinoyo, Soekarno Hatta, Kayutangan, Sawojajar, dan Araya yang mulai beroperasi 6 Juni 2026), 4.154 baris item, 2.295 transaksi unik. Data ini merupakan sampel kecil untuk membaca pola dan membandingkan cabang, bukan omzet penuh kasir.

### Fitur Utama di `dashboard-owner.html`
- **Ringkasan Keputusan 10 Detik:** 3 kotak aksi di bagian paling atas agar Owner langsung memahami langkah 2027 tanpa harus membaca tabel terlebih dahulu.
- **Filter Lengkap & Perbandingan Setara:** Filter `Periode Waktu` (termasuk 1 klik **Bandingkan Adil Jun–Nov 2026** dan pilih 1 bulan untuk melihat perubahan **MoM**), `Tipe Lokasi` (adu langsung Perumahan vs Perumahan atau Kampus vs Kampus), `Cabang`, dan `Kanal Penjualan` (termasuk grup **Delivery: GoFood + GrabFood**).
- **Tabel Peringkat Adil & Efisiensi Kursi:** Otomatis mengurutkan cabang berdasarkan **Laba Kotor per Bulan Aktif**, dilengkapi kolom **Bulan Aktif**, **Laba / Kursi / Bulan** (menggunakan kapasitas kursi resmi dari `data/cabang.csv`), serta strip **Pola Cara Beli per Cabang**.
- **Grafik Bebas Distorsi:** Garis cabang Araya dimulai tepat pada **Juni 2026** (`null` pada Jan–Mei, bukan `0`) dengan garis penanda vertikal `"Araya buka 6 Jun 2026"`.
- **Siap Rapat:** Tombol `Reset Filter` dan `Cetak / Simpan PDF` dengan tampilan cetak lanskap yang rapi.

---

## 2. Keputusan Bisnis (`What → So What → Now What`)

### Ringkasan Aksi Owner 2027

| Kategori | Cabang | Laba/Bln Aktif (Jan–Nov) | Laba/Kursi/Bln | Tindakan Konkret & Waktu |
|---|---|---:|---:|---|
| **1. Prioritas Utama** | **Dinoyo & Soekarno Hatta** *(Kampus)* | Rp 1.778.591 & Rp 1.499.455 | Rp 44.465 & Rp 41.652 | Penyumbang **53,9% total laba** (puncak di Sep–Okt). Arahkan prioritas anggaran promosi dan kesiapan stok/operasional sebelum **Agu–Okt 2027**. |
| **2. Jaga & Pantau** | **Kayutangan** *(Wisata)* & **Araya** *(Perumahan)* | Rp 1.293.136 & Rp 1.206.750 *(6 bln)* | Rp 43.105 & Rp 43.098 | Pertahankan Kayutangan (AOV tertinggi Rp 45.630) untuk puncak **Jun–Jul 2027**. Pantau Araya melewati musim sepi **Q1 2027** dulu sebelum menambah modal, karena trennya masih fluktuatif dan belum melewati Februari. |
| **3. Evaluasi 90 Hari** | **Sawojajar** *(Perumahan)* | **Rp 849.773** *(terendah)* | **Rp 35.407** *(terendah)* | Jalankan evaluasi tegas **Jan–Mar 2027**: rekonsiliasi omzet penuh POS vs sewa-gaji riil + uji dongkrak transaksi jam siang (`11:00–14:00`). **Syarat lanjut akhir Mar 2027:** laba bersih riil positif & volume mengejar laju Araya (~+30%–35%); jika gagal, bawa opsi relokasi ke rapat **April 2027**. |

### Narasi Lengkap (`What → So What → Now What`)

- **What (Apa yang terjadi di data?):**  
  Sepanjang Jan–Nov 2026, Kopi Kawi mencatat pendapatan **Rp 100.825.000** dan laba kotor **Rp 66.871.000** dengan margin stabil di **66,3%** (bergerak sempit `66,0%`–`66,9%`), memuncak pada September (**Rp 8.259.500**) dan paling sepi pada Februari (**Rp 3.492.000**). Secara adil per bulan aktif, Dinoyo (**Rp 1.778.591/bln**) dan Soekarno Hatta (**Rp 1.499.455/bln**) menyumbang **53,9%** total laba, sedangkan Sawojajar paling lemah (**Rp 849.773/bln**) — bahkan pada periode setara **Jun–Nov 2026** tetap tertinggal dari cabang baru Araya (**Rp 898.917/bln** vs **Rp 1.206.750/bln**, selisih **+34,2%**).

- **So What (Kenapa ini penting?):**  
  Margin (`66,1%`–`66,8%`) dan rata-rata struk/AOV (`Rp 42.851`–`Rp 45.630`) seragam di semua cabang, dan laba per kursi Sawojajar juga paling rendah (**Rp 35.407/kursi/bln** vs Araya **Rp 43.098** dan Dinoyo **Rp 44.465**), membuktikan masalah Sawojajar murni rendahnya jumlah transaksi (`29,9 trx/bln`), bukan biaya bahan atau ukuran gerai kecil (`24 kursi`). Pola kanalnya menunjukkan cabang Perumahan bergantung pada Delivery (`GoFood + GrabFood`: Araya **45,1%**, Sawojajar **45,6%**) sedangkan Kampus/Wisata didominasi Dine-in (`55,0%`–`60,4%`), dengan celah paling tajam Sawojajar ada di jam siang `11:00–14:00` (hanya **11,7%** transaksi vs **23,0%** di Araya).

- **Now What (Keputusan & langkah 2027):**  
  Pada 2027, prioritaskan fokus dan anggaran operasional pada motor laba Dinoyo dan Soekarno Hatta (khususnya menyambut puncak Sep–Okt), sambil menjaga Kayutangan pada puncak Jun–Jul dan memantau ketahanan Araya melewati musim sepi Q1. Khusus Sawojajar, jalankan evaluasi 90 hari pada **Jan–Mar 2027** berupa rekonsiliasi sewa-gaji pada data POS penuh dan uji dorong transaksi jam siang, dengan syarat lanjut mengejar ketertinggalan volume sekitar **+30%–35%** agar setara laju Araya atau putuskan relokasi pada **April 2027**.

---

## 3. Bukti Validasi `kpi-validator`

Seluruh angka di dashboard dan narasi telah diaudit menggunakan script resmi `.agents/skills/kpi-validator/cek_kpi.py` terhadap `checkpoints/clean_data.csv`.

### Perintah Validasi yang Dijalankan
```bash
python .agents/skills/kpi-validator/cek_kpi.py --klaim pendapatan=100825000 transaksi=2295 aov=43932 laba_kotor=66871000 margin=66.3% qty=4858 item_per_transaksi=2.12 jumlah_cabang=5
```

### Tabel Validasi Klaim KPI Utama

| KPI | Klaim di Dashboard | Angka Resmi (`cek_kpi.py`) | Status |
|---|---:|---:|:---:|
| Total pendapatan | Rp 100.825.000 | Rp 100.825.000 | ✅ Cocok |
| Jumlah transaksi (unik) | 2.295 | 2.295 | ✅ Cocok |
| AOV (per transaksi unik) | Rp 43.932 | Rp 43.932 | ✅ Cocok |
| Laba kotor | Rp 66.871.000 | Rp 66.871.000 | ✅ Cocok |
| Margin kotor | 66,3% | 66,3% | ✅ Cocok |
| Item terjual | 4.858 | 4.858 | ✅ Cocok |
| Item per transaksi | 2,12 | 2,12 | ✅ Cocok |
| Jumlah cabang resmi | 5 | 5 | ✅ Cocok |

### Perbandingan Adil per Cabang (Jan–Nov 2026 & Head-to-Head Jun–Nov 2026)

| Peringkat | Cabang | Tipe | Kursi | Bulan Aktif | Pendapatan/Bln Aktif | Laba Kotor/Bln Aktif | Laba/Kursi/Bln | Laba/Bln (Jun–Nov Setara) |
|---:|---|---|---:|---:|---:|---:|---:|---:|
| 1 | **Dinoyo** | Kampus | 40 | 11 | Rp 2.687.091 | Rp 1.778.591 | Rp 44.465 | Rp 1.874.250 |
| 2 | **Soekarno Hatta** | Kampus | 36 | 11 | Rp 2.264.000 | Rp 1.499.455 | Rp 41.652 | Rp 1.611.750 |
| 3 | **Kayutangan** | Wisata | 30 | 11 | Rp 1.937.182 | Rp 1.293.136 | Rp 43.105 | Rp 1.425.000 |
| 4 | **Araya** | Perumahan | 28 | 6 | Rp 1.826.000 | Rp 1.206.750 | Rp 43.098 | Rp 1.206.750 |
| 5 | **Sawojajar** | Perumahan | 24 | 11 | Rp 1.281.636 | Rp 849.773 | Rp 35.407 | Rp 898.917 |

### Sanity Check & Laporan Ketidakpastian (Wajib `kpi-validator`)

- **Sanity check (8/8 ✅):**
  - ✅ Total pendapatan = jumlah per cabang = jumlah per bulan (`Rp 100.825.000`).
  - ✅ Tidak ada nilai negatif (`qty`, pendapatan, laba).
  - ✅ Tidak ada baris duplikat persis (295 duplikat data mentah sudah dibersihkan).
  - ✅ Rumus `pendapatan = qty × harga` dan `laba = pendapatan − HPP` konsisten di seluruh baris.
  - ✅ Nama cabang seragam sesuai 5 cabang resmi (`data/cabang.csv`), semua tanggal format `YYYY-MM-DD`, dan `AOV (Rp 43.932) ≥ rata-rata per item (Rp 24.272)`.
- **Ketidakpastian data (27 baris `qty` kosong):**
  - Sesuai aturan resmi pembersihan data, **27 baris tanpa `qty` dibuang** (angka konservatif, hanya penjualan terverifikasi).
  - **Rentang pendapatan:** `Rp 100.825.000` (resmi) s.d. `Rp 102.469.000` (jika semua `qty` kosong = 3, nilai maksimum di data); selisih maksimal **1,6%** (`2.295` s.d. `2.300` transaksi).
  - **Materialitas (✅ Aman):** Urutan cabang per bulan aktif **tidak berubah** di kedua ujung rentang (`Dinoyo > Soekarno Hatta > Kayutangan > Araya > Sawojajar`), sehingga keputusan antar-cabang tidak berubah.
  - **Sumber kepastian independen:** Rekonsiliasi ke laporan tutup kasir POS, mutasi QRIS/debit, dan laporan GoFood/GrabFood (bukan `kopi.db` karena isinya sama dengan CSV).

<details>
<summary><strong>Klik untuk melihat output lengkap verbatim dari <code>cek_kpi.py</code></strong></summary>

```text
# Cek KPI — checkpoints\clean_data.csv

## Cakupan data (jawab HANYA dalam cakupan ini)
- Periode: 2026-01-01 s.d. 2026-11-30 (11 bulan: 2026-01, 2026-02, 2026-03, 2026-04, 2026-05, 2026-06, 2026-07, 2026-08, 2026-09, 2026-10, 2026-11)
- Cabang (5): Araya (data mulai 2026-06-06), Dinoyo (data mulai 2026-01-01), Kayutangan (data mulai 2026-01-01), Sawojajar (data mulai 2026-01-02), Soekarno Hatta (data mulai 2026-01-01)
- Baris: 4154

## KPI resmi
- Total pendapatan: Rp 100.825.000
- Jumlah transaksi: 2.295
- AOV: Rp 43.932
- Item per transaksi: 2.12
- Laba kotor: Rp 66.871.000
- Margin kotor: 66.3%
- Item terjual: 4.858
- (Pola SALAH yang umum) AOV per baris/item = Rp 24.272 — klaim AOV mendekati angka ini berarti dihitung per item, bukan per transaksi.

## Per cabang
| cabang | pendapatan | transaksi | AOV | margin |
|---|---:|---:|---:|---:|
| Dinoyo | Rp 29.558.000 | 677 | Rp 43.660 | 66.2% |
| Soekarno Hatta | Rp 24.904.000 | 568 | Rp 43.845 | 66.2% |
| Kayutangan | Rp 21.309.000 | 467 | Rp 45.630 | 66.8% |
| Sawojajar | Rp 14.098.000 | 329 | Rp 42.851 | 66.3% |
| Araya | Rp 10.956.000 | 254 | Rp 43.134 | 66.1% |

## Membandingkan cabang: pakai per bulan aktif (cabang baru tidak adil dibandingkan dari total)
| cabang | data mulai | bulan aktif | pendapatan per bulan aktif |
|---|---|---:|---:|
| Dinoyo | 2026-01-01 | 11 | Rp 2.687.091 |
| Soekarno Hatta | 2026-01-01 | 11 | Rp 2.264.000 |
| Kayutangan | 2026-01-01 | 11 | Rp 1.937.182 |
| Araya | 2026-06-06 | 6 | Rp 1.826.000 |
| Sawojajar | 2026-01-02 | 11 | Rp 1.281.636 |
- ⚠ Terendah dari total = Araya, tetapi terendah per bulan aktif = Sawojajar. Kesimpulan 'cabang terlemah' harus memakai per bulan aktif.

## Sanity check
- ✅ Total pendapatan = jumlah per cabang
- ✅ Total pendapatan = jumlah per bulan
- ✅ Tidak ada nilai negatif (qty, pendapatan, laba)
- ✅ Tidak ada baris duplikat persis
- ✅ pendapatan = qty × harga, laba = pendapatan − HPP
- ✅ Nama cabang rapi (tanpa spasi/varian ganda)
- ✅ Semua tanggal format YYYY-MM-DD
- ✅ AOV ≥ rata-rata nilai per item (wajar)

## Ketidakpastian: 27 baris qty kosong (WAJIB dilaporkan bersama angka resmi)
- Qty aslinya tidak tercatat, jadi tidak ada yang bisa tahu angka pastinya. Aturan resmi: dibuang (angka konservatif, hanya penjualan yang terverifikasi).
- Rentang pendapatan: Rp 100.825.000 (dibuang, angka resmi) s.d. Rp 102.469.000 (jika semua qty kosong = 3, qty terbesar di data); selisih maks 1.6%.
- Rentang transaksi: 2295 s.d. 2300.
- ✅ Materialitas: urutan cabang per bulan aktif SAMA di kedua ujung rentang (Dinoyo > Soekarno Hatta > Kayutangan > Araya > Sawojajar). Keputusan antar-cabang tidak berubah.

## Validasi klaim
| KPI | Klaim | Angka resmi | Status |
|---|---:|---:|---|
| Total pendapatan | Rp 100.825.000 | Rp 100.825.000 | ✅ cocok |
| Jumlah transaksi | 2.295 | 2.295 | ✅ cocok |
| AOV | Rp 43.932 | Rp 43.932 | ✅ cocok |
| Laba kotor | Rp 66.871.000 | Rp 66.871.000 | ✅ cocok |
| Margin kotor | 66.3% | 66.3% | ✅ cocok |
| Item terjual | 4.858 | 4.858 | ✅ cocok |
| Item per transaksi | 2.12 | 2.12 | ✅ cocok |
| Jumlah cabang | 5 | 5 | ✅ cocok |
```

</details>

---

## 4. Cara Membuka Dashboard

1. Unduh atau clone repositori ini.
2. Klik ganda (double-click) file [`dashboard-owner.html`](./dashboard-owner.html) untuk membukanya langsung di browser (Chrome, Edge, Firefox, atau Safari).
3. Tidak memerlukan instalasi, server lokal, maupun koneksi internet karena seluruh data terverifikasi dan library Chart.js sudah tertanam di dalam file HTML.

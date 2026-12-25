# StokATK SMP Pro

Sistem Manajemen Persediaan ATK, Pengajuan Guru, Peminjaman Inventaris, dan Pelaporan SPJ berbasis web.

Aplikasi ini dirancang untuk memudahkan pengelolaan Alat Tulis Kantor (ATK) di lingkungan sekolah, mulai dari pengajuan mandiri oleh Guru/Staf TU, pencatatan transaksi keluar-masuk dan *stock opname*, hingga penyusunan laporan SPJ dan audit.

## Fitur Utama

* **Mode Cek Stok Cepat & Verifikasi Bukti (Publik):**
  * Warga sekolah dapat memeriksa ketersediaan stok dan lokasi rak secara *real-time* tanpa perlu login (tanpa menampilkan harga atau riwayat transaksi).
  * Verifikasi keaslian bukti serah terima ATK menggunakan kode `VRF-XXXXXXXX` atau pemindaian QR.
* **Panel Guru / Staf TU:**
  * Pengajuan pengambilan ATK habis pakai atau peminjaman inventaris kecil (mendukung banyak barang dalam satu pengajuan).
  * Memantau sisa pagu anggaran bulanan unit masing-masing.
  * Membatalkan pengajuan yang masih berstatus *Menunggu* dan memantau daftar pinjaman aktif beserta jatuh tempo.
* **Panel Admin ATK:**
  * **Dashboard & Scan QR:** Ringkasan stok, grafik aktivitas 7 hari, indikator kesehatan stok, dan pemindai QR label rak untuk membuka Kartu Stok secara cepat.
  * **Master Barang:** Tambah/edit barang, *import/export* CSV, pindah lokasi rak tanpa mengubah stok, dan cetak label QR massal (3 kolom).
  * **Transaksi Multi-Barang & Stock Opname:** Validasi seluruh baris sebelum menyimpan, hitung otomatis selisih *opname*, unggah foto nota ke Google Drive, dan **Tanda Tangan Digital** penerima langsung di layar.
  * **Pengajuan Pembelian (BOS/ARKAS):** Pencatatan pengajuan pembelian, *import* PDF LPJ/SPJ ARKAS, dan penerimaan barang (*Terima + Stok*) otomatis.
  * **Barang Pinjam & Daftar Belanja:** Pencatatan jatuh tempo pinjaman, pengingat WhatsApp manual, dan rekomendasi daftar belanja otomatis untuk stok menipis.
* **Panel Bendahara:**
  * Persetujuan atau penolakan pengajuan pembelian.
  * Laporan SPJ & Rekap Unit dengan filter bulan/unit, cetak lengkap dengan kop sekolah, serta ekspor **SPJ (PDF/ZIP)** dan **Berita Acara Opname (PDF)**.
  * Pengaturan batas **Pagu Pemakaian per Unit**, pengajuan tutup buku bulanan (arsip otomatis), dan pemeriksaan **Audit Log**.
* **Fitur Umum:**
  * Mendukung **Mode Gelap / Terang**.
  * Notifikasi WhatsApp manual (`wa.me`) untuk pengingat pinjaman dan status pengajuan.

## Hak Akses Pengguna

| Fitur / Menu | Publik | Guru / TU | Admin ATK | Bendahara |
| :--- | :---: | :---: | :---: | :---: |
| Cek Stok & Lokasi Rak | Ya | Ya | Ya | Ya |
| Verifikasi Bukti (`VRF-XXXXXXXX`) | Ya | Ya | Ya | Ya |
| Ajukan Ambil ATK / Pinjam & Batalkan | — | Ya | — | — |
| Persetujuan Pengajuan Guru | — | — | Ya | — |
| Master Barang, QR, Pindah Rak, Sampah | — | — | Ya | — |
| Transaksi, Opname & Tanda Tangan Digital | — | — | Ya | — |
| Barang Pinjam & Daftar Belanja | — | Milik sendiri | Ya | — |
| Ajukan Pembelian & Terima + Stok | — | — | Ya | Ya |
| Setujui / Tolak Pengajuan Pembelian | — | — | — | Ya |
| Riwayat, Laporan SPJ, PDF/ZIP & Opname | — | — | Ya | Ya |
| Kelola Pagu Unit & Ajukan Tutup Buku | — | Lihat sisa pagu | Lihat saja | Ya |
| Checklist Opname | — | — | Ya | — |
| Audit Log | — | — | — | Ya |

## Cara Penggunaan Singkat

1. Buka alamat aplikasi melalui browser di ponsel atau komputer.
2. Pilih pintu masuk sesuai peran Anda:
   * **Cek Stok Cepat (Tanpa Login)** untuk melihat katalog stok atau memverifikasi bukti serah terima.
   * **Tab Guru / Staf TU** untuk mengajukan kebutuhan ATK dan memantau pinjaman.
   * **Tab Admin / Bendahara** untuk pengelolaan stok, persetujuan, transaksi, dan pelaporan SPJ.
3. Setelah selesai menggunakan perangkat bersama, klik tombol **Keluar / Logout**.

## Catatan Teknis

* Halaman ini berfungsi sebagai antarmuka (*wrapper*) layar penuh untuk Google Apps Script Web App.
* Sesi login berlaku hingga 6 jam selama tab browser masih terbuka.
* Fitur **Scan QR** membutuhkan izin akses kamera dan koneksi internet. Jika kamera tidak tersedia, kode barang dapat diketik secara manual.
* File `index.html` dapat langsung di-*host* menggunakan **GitHub Pages** (repository *Public*).

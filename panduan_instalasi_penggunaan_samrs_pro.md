# Panduan Lengkap Instalasi & Penggunaan SAMRS Pro v2.0
**Sistem Aset Manajemen Rumah Sakit berbasis Google Apps Script (GAS) & Google Sheets**

Panduan ini terdiri dari dua bagian utama: **Bagian 1 (Instalasi & Deploy oleh Tim IT/Admin)** dan **Bagian 2 (Panduan Operasional Harian untuk Pengguna Rumah Sakit)**.

---

## BAGIAN 1: Cara Instalasi & Deploy ke Google Sheets

Pastikan Anda sudah memiliki akun Google (Gmail atau Google Workspace RS) dan dua file yang telah kita buat sebelumnya: **`Code.gs`** dan **`samrs_gas_app.html`**.

### Langkah 1: Siapkan Google Sheets
1. Buka browser dan kunjungi **`sheets.new`** untuk membuat Google Sheets baru.
2. Ubah judul spreadsheet di pojok kiri atas menjadi **`DB_SAMRS_RS`**.

### Langkah 2: Buka Editor Google Apps Script
1. Di menu atas Google Sheets, klik **Ekstensi (Extensions)** → **Apps Script**.
2. Tab baru editor Apps Script akan terbuka. Ubah nama proyek di pojok kiri atas menjadi **`SAMRS Pro Web App`**.

### Langkah 3: Pasang Kode Backend (`Code.gs`)
1. Pada panel sebelah kiri, klik file **`Code.gs`**.
2. Hapus seluruh kode bawaan (`function myFunction() {}`).
3. Salin seluruh kode dari file **`Code.gs`** yang telah dibuat, lalu tempelkan ke dalam editor tersebut.
4. Klik ikon **Simpan (Save)** atau tekan `Ctrl + S`.

### Langkah 4: Pasang Kode Frontend (`Index.html`)
1. Pada panel sebelah kiri di samping tulisan **Files**, klik ikon **`+`** → pilih **HTML**.
2. Beri nama file persis **`Index`** (huruf kapital `I`, tanpa menulis `.html` karena Apps Script menambahkannya otomatis), lalu tekan Enter.
3. Hapus seluruh isi bawaan `Index.html`.
4. Salin seluruh kode dari file **`samrs_gas_app.html`**, lalu tempelkan ke dalam **`Index.html`**.
5. Klik **Simpan (`Ctrl + S`)**.

### Langkah 5: Bentuk 8 Sheet Database & Berikan Izin Akses
1. Kembali ke file **`Code.gs`**.
2. Pada toolbar atas, pilih fungsi **`setupDatabase`** di menu dropdown (di sebelah tombol *Debug*).
3. Klik tombol **Jalankan (Run)**.
4. Akan muncul jendela **Otorisasi Diperlukan (Authorization Required)**:
   * Klik **Tinjau Izin (Review Permissions)** → pilih akun Google Anda.
   * Jika muncul layar peringatan *"Google hasn't verified this app"*, klik **Lanjutan (Advanced)** → klik **Buka SAMRS Pro Web App (tidak aman / unsafe)**.
   * Klik **Izinkan (Allow)** agar aplikasi dapat membaca/menulis Google Sheets, menyimpan foto ke Google Drive, dan mengirim email pengingat.
5. Cek kembali tab Google Sheets **`DB_SAMRS_RS`**. Kini 8 sheet database (`master_assets`, `master_rooms`, `work_orders`, `calibration_logs`, `asset_mutations`, `utility_logs`, `users`, `audit_logs`) telah terbentuk otomatis lengkap dengan header warna hijau teal.

### Langkah 6: Publikasikan (Deploy) sebagai Aplikasi Web
1. Di pojok kanan atas editor Apps Script, klik **Terapkan (Deploy)** → **Deployment baru (New deployment)**.
2. Klik ikon gerigi (⚙️) di samping *Pilih jenis* → pilih **Aplikasi web (Web app)**.
3. Isi konfigurasi berikut:
   * **Deskripsi:** `SAMRS Pro v2.0`
   * **Jalankan sebagai (Execute as):** `Saya (Me)`
   * **Yang memiliki akses (Who has access):** Pilih `Siapa saja (Anyone)` agar mudah diakses lewat HP/scan QR oleh staf RS, atau `Siapa saja di organisasi Anda` jika seluruh staf memakai email Google Workspace RS.
4. Klik **Terapkan (Deploy)**.
5. Salin **URL Aplikasi Web** yang muncul. Bagikan URL ini ke staf RS atau buat *shortcut* di layar HP/komputer ruangan.

> **Penting:** Saat aplikasi dibuka melalui URL Web App, lencana di sidebar kiri atas akan otomatis berubah menjadi hijau **"Terhubung Google Sheets"**.

### Langkah 7 (Opsional): Aktifkan Pengingat Email Kalibrasi Otomatis
1. Di panel kiri Apps Script, klik ikon jam (**Pemicu / Triggers**).
2. Klik **+ Tambahkan Pemicu (+ Add Trigger)** di pojok kanan bawah.
3. Atur:
   * Fungsi yang dijalankan: **`sendCalibrationReminders`**
   * Sumber acara: **Menurut waktu (Time-driven)**
   * Jenis pemicu: **Timer harian (Day timer)** (misal: pukul 07.00 – 08.00).
4. Klik **Simpan**. Sistem akan otomatis mengirim email jika ada alat medis yang jatuh tempo kalibrasi dalam 30 hari ke depan.

---

## BAGIAN 2: Panduan Penggunaan Operasional Harian

### 1. Memilih Peran Aktif (RBAC)
Di bagian atas sidebar kiri terdapat menu **Peran Aktif (RBAC)** untuk menyesuaikan tampilan & hak akses sesuai unit kerja:
* **Super Admin / Admin Aset:** Akses penuh (tambah, edit, hapus aset, mutasi, ekspor).
* **Admin IPSRS / Teknisi:** Fokus memproses tiket perbaikan (WO), input kalibrasi, dan inspeksi utilitas.
* **Kepala Ruangan (Unit ICU):** Hanya melihat aset milik ruangannya (KIR) dan dapat melapor kerusakan.
* **Tim Mutu / K3RS / MFK:** Mode *Read-Only* penuh untuk memantau kepatuhan akreditasi dan audit.

### 2. Dashboard Eksekutif
* Menampilkan **6 KPI Utama**: Total Aset, Persentase Laik Pakai (target MFK ≥ 97%), Aset Jatuh Tempo Kalibrasi (H-60), Tiket WO Aktif, Nilai Perolehan vs Nilai Buku (penyusutan otomatis), dan Status Utilitas/APAR.
* Bagian bawah menampilkan **Peringatan Dini**: aset yang hampir/lewat jadwal kalibrasi, sedang rusak, atau akumulasi biaya perbaikannya sudah melebihi **60% dari harga beli** (sebagai bahan pertimbangan pengadaan baru).

### 3. Master Aset, Foto & Ekspor KIR / ASPAK
* **Tambah Aset:** Klik tombol **+ Tambah Aset** di pojok kanan atas. Isi Kode Internal, Kode BMD, Kode ASPAK, Tingkat Risiko (*High/Medium/Low*), Ruangan, Harga, dan Masa Manfaat.
* **Unggah Foto Aset:** Pada bagian *Foto Fisik Aset*, klik pilih file (jika dibuka dari HP, bisa langsung memotret menggunakan kamera). Foto otomatis dikompresi dan tersimpan di Google Drive Anda di dalam folder **`SAMRS_Media/Aset`**.
* **Ekspor Laporan:** Gunakan filter ruangan terlebih dahulu jika ingin mencetak KIR satu ruangan, lalu klik **Ekspor Format ASPAK / MFK** atau **Ekspor KIR (CSV)**.

### 4. Label QR & Equipment History Card (Scan Cepat)
1. Buka menu **Label QR & Scan Cepat**.
2. Klik **Cetak Semua Stiker QR** untuk mencetak label inventaris siap tempel di alat.
3. Klik salah satu kartu QR (atau klik ikon QR di tabel Master Aset) untuk membuka **Equipment History Card** yang berisi:
   * Foto fisik alat, identitas lengkap, status kalibrasi, dan tautan SOP/Manual.
   * Perbandingan Nilai Perolehan, Nilai Buku, dan persentase Total Biaya Perbaikan.
   * Kronologi lengkap seluruh perbaikan (WO) dan sertifikat kalibrasi.
   * Tombol merah **Lapor Kerusakan Cepat** untuk langsung membuat tiket IPSRS tanpa mengetik ulang identitas alat.

### 5. Manajemen Tiket Work Order (CMMS IPSRS)
* **Cara Lapor Kerusakan (Staf Ruangan):** Klik tombol merah **Lapor Rusak** di bagian atas layar (atau dari Kartu QR) → pilih alat → pilih jenis `CM` dan prioritas SLA → tulis keluhan → unggah **Foto Bukti Kerusakan** (tersimpan di `SAMRS_Media/WorkOrder`) → klik **Simpan Work Order**.
* **Cara Proses Tiket (Admin/Teknisi IPSRS):** Buka menu **Tiket WO & PM IPSRS** → klik tombol **Proses** pada tiket terkait → isi nama teknisi, tindakan perbaikan, biaya suku cadang, dan ubah statusnya (`Open` → `Assigned` → `In Progress` → `Pending Sparepart` → `Resolved` → `Closed`).
* **Sinkronisasi Otomatis:** Saat tiket `CM` masih berjalan, status alat di Master Aset otomatis berubah menjadi **`Dalam Perbaikan`**. Saat tiket ditutup (`Closed`), status alat otomatis kembali menjadi **`Laik Pakai`**.

### 6. Manajemen Kalibrasi & Uji Laik Pakai
1. Buka menu **Kalibrasi & Laik Pakai** → klik **Input Sertifikat Kalibrasi**.
2. Pilih alat medis, masukkan nama institusi penguji (BPFK / Lab KAN), nomor sertifikat, tanggal uji, masa berlaku, dan hasil uji:
   * Jika **`Laik Pakai`**: Jadwal kalibrasi alat di Master Aset otomatis diperbarui dan status menjadi `Laik Pakai`.
   * Jika **`Tidak Laik Pakai`**: Status alat otomatis dikunci menjadi **`Rusak Berat`** dan sistem otomatis menerbitkan **Tiket WO Kritis** ke IPSRS.

### 7. Mutasi (BAST), Peminjaman & Stock Opname
* **Mutasi / Pinjam:** Buka menu **Mutasi, Pinjam & Opname** → klik **Catat Mutasi / Pinjam**. Sistem otomatis menerbitkan nomor BAST. Jika memilih `Mutasi`, lokasi ruangan alat di Master Aset langsung berpindah; jika memilih `Pinjam`, status alat berubah menjadi `Dipinjamkan`.
* **Stock Opname (Audit Fisik):** Di bagian bawah halaman yang sama, pilih nama ruangan pada dropdown, lalu centang setiap alat yang fisiknya ditemukan di ruangan tersebut. Persentase **Akurasi Inventaris** akan terhitung secara *real-time*.

### 8. Pemantauan Utilitas & APAR (K3RS / MFK)
* Buka menu **Utilitas & APAR (K3RS)** → klik **Catat Inspeksi Utilitas / APAR** untuk mencatat hasil uji beban Genset, tekanan Gas Medis Sentral, suhu ruang server/farmasi, atau pengecekan bulanan tekanan & masa berlaku APAR.

### 9. Audit Trail Log
* Seluruh aktivitas penambahan, pengeditan, penghapusan aset, update WO, kalibrasi, hingga mutasi otomatis tercatat di menu **Audit Trail Log** (dan sheet `audit_logs`) lengkap dengan waktu serta peran pengguna sebagai bukti telusur saat audit akreditasi.

---

## BAGIAN 3: Pemecahan Masalah (Troubleshooting)

| Masalah | Penyebab & Solusi |
| :--- | :--- |
| **Perubahan kode tidak muncul di Web App** | Setiap kali Anda mengedit `Code.gs` atau `Index.html`, Anda wajib memperbarui versi deployment: klik **Terapkan (Deploy)** → **Kelola deployment (Manage deployments)** → klik ikon pensil (Edit) → ubah *Versi* menjadi **Versi baru (New version)** → klik **Terapkan**. |
| **Foto gagal diunggah ke Google Drive** | Pastikan Anda sudah menjalankan fungsi `setupDatabase()` atau `uploadPhotoToDrive` minimal sekali dari editor Apps Script dan menyetujui izin akses **Google Drive**. |
| **Layar kosong saat membuka Web App** | Pastikan nama file HTML di Apps Script adalah persis **`Index`** (huruf `I` besar), bukan `index` atau `samrs_gas_app`. |
| **Aplikasi masih menampilkan "Mode Simulasi Lokal"** | Mode simulasi hanya aktif jika file HTML dibuka langsung dari komputer lokal atau pratinjau. Buka melalui **URL Aplikasi Web (`script.google.com/macros/s/.../exec`)** agar terhubung langsung ke Google Sheets. |
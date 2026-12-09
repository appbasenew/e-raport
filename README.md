# E-Raport Digital — SD Negeri 76 Manado (Kelas V)

Aplikasi web **E-Raport Digital** berbasis HTML/CSS/JavaScript murni (*client-side*, tanpa server backend) yang dirancang untuk dijalankan langsung di **GitHub** maupun **GitHub Pages** dengan tata letak cetak standar kertas **F4 (21,55 cm × 33,02 cm)**, **2 halaman**, dan ukuran huruf cetak **12px**.

## Fitur Utama
- **Dashboard & Pengaturan**: Kelola identitas sekolah, logo kop surat kiri & kanan, bobot komponen nilai (SLM, Praktek, SAS), gaya bahasa deskripsi otomatis, serta KKTP per mata pelajaran.
- **Data Siswa**: Pengelolaan biodata peserta didik (23 siswa Kelas 5A sebagai data awal) dengan pencarian cepat, tambah/hapus siswa, dan penyimpanan otomatis di *browser* (`localStorage`).
- **Tujuan Pembelajaran (TP)**: Pengaturan jumlah TP aktif (1–6) dan rumusan kalimat capaian TP untuk setiap mata pelajaran.
- **Input Nilai Praktek**: Perhitungan rata-rata aspek praktik, predikat, dan keterangan yang terhubung ke nilai mata pelajaran.
- **Analisis SAS**: Analisis butir soal (PG, B/S, Menjodohkan, Isian, Uraian), bobot soal, perolehan skor siswa, dan sinkronisasi nilai SAS ke mata pelajaran.
- **Input Nilai Mapel**: Perhitungan nilai akhir, predikat, status ketuntasan KKTP, serta deskripsi capaian kompetensi otomatis yang dapat disesuaikan manual.
- **Ekskul & Absensi**: Predikat ekstrakurikuler, rekap sakit/izin/alpha, dan catatan wali kelas.
- **Leger Nilai**: Rekapitulasi nilai seluruh mata pelajaran, peringkat kelas, absensi, status ketuntasan, serta ekspor CSV.
- **Cetak Raport (F4)**: Pratinjau dan cetak langsung ke kertas F4 (`21,55 cm × 33,02 cm`, 2 halaman, font `12px`) atau simpan sebagai PDF.
- **Backup & Restore JSON**: Ekspor dan impor seluruh data aplikasi dalam format `.json`.

## Cara Menjalankan di GitHub & GitHub Pages
1. Buat *repository* baru di GitHub (misalnya `eraport-sdn76-manado`).
2. Unggah file `index.html` (di root *repository*) dan file `.nojekyll` (agar GitHub Pages menyajikan file statis tanpa pemrosesan Jekyll).
3. Buka tab **Settings** → **Pages** pada *repository* GitHub.
4. Pada bagian **Build and deployment** → **Source**, pilih **Deploy from a branch**.
5. Pilih *branch* utama (misalnya `main`) dan folder `/(root)`, lalu klik **Save**.
6. Setelah proses *deploy* selesai, akses aplikasi melalui tautan `https://<username-github>.github.io/<nama-repo>/`.

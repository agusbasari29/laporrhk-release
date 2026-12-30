# Panduan Penggunaan LaporRHK

Versi aplikasi: 1.0.0 · Windows 10/11 64-bit

## 1. Pertama Kali Membuka

1. Klik dua kali file **LaporRHK.exe**.
2. Aplikasi terbuka dalam jendela sendiri. Jika muncul peringatan Windows, pilih **More info → Run anyway**.
3. Di halaman awal:
   - **Server URL**: isi alamat server dari admin (contoh: `http://192.168.1.21:8089`).
   - **Email** dan **Password** (minimal 8 karakter).
   - Klik **Daftar** untuk akun baru, atau **Masuk** jika sudah punya akun.
4. Akun baru mendapat **trial 3 laporan gratis**.

## 2. Membuat Laporan

1. Klik **Buat Laporan**.
2. Pilih **Kategori**:
   - 1 — Pengaduan Masyarakat
   - 2 — Sosialisasi dan Edukasi
   - 3 — Laporan Data (PPKS/KPM)
   - 5 — Pelayanan Pendampingan PPKS
   - 6 — Sinergitas Kelembagaan
3. Isi **Narasi** singkat kegiatan (siapa, apa, di mana, kapan). Tidak perlu panjang; aplikasi yang merapikan.
4. Isi **Hari**, **Tanggal** (contoh: `23 Desember 2026`), **Tempat** (akhiri titik), **Jam mulai–selesai**, **Nama PPKS** (jika ada), dan pilih **Foto dokumentasi** (JPEG, opsional).
5. Klik **Lihat Preview**.
6. Di halaman Preview:
   - Semua bagian laporan bisa diedit langsung.
   - Tombol ungu **Rapikan dengan AI · 1 kuota** (opsional) membuat kalimat lebih rapi; sudah termasuk kuota laporan.
   - Klik **Simpan Draft**.

## 3. Membuat File DOCX dan PDF

1. Setelah draft tersimpan, klik **Buat DOCX**. Kuota laporan dipakai di langkah ini (trial dulu, lalu Rp 1.000).
2. Klik tautan **Unduh** untuk menyimpan file Word.
3. Klik **Buat PDF** untuk membuat PDF (memakai WordCraft di dalam aplikasi, tidak perlu Microsoft Word).
4. Mengulang Buat DOCX dengan isi yang sama tidak memotong kuota lagi.

## 4. Mengirim ke Google Drive

1. Buka **Pengaturan Drive**.
2. Isi **OAuth Client ID**, **Client Secret**, dan **Folder ID Drive** (minta bantuan admin bila belum ada).
3. Klik **Hubungkan Google Drive**, izinkan akses, lalu kembali.
4. Di halaman laporan yang sudah punya PDF, klik **Kirim ke Drive**. File akan diunggah ke Drive milik Anda sendiri; tautan Drive muncul di halaman laporan.

## 5. Mencatat ke e-Kinerja

1. Buka **Pengaturan e-Kinerja**.
2. Tempel **Bearer token e-Kinerja** (minta bantuan admin/operator bila perlu), isi **SKP ID**, **Periode ID**, **Bagian renaksi** (biasanya `individu`), dan **Renaksi ID** tiap kategori.
3. Klik **Simpan & Ambil Profil**; nama, NIP, pangkat, jabatan, unit kerja akan terisi otomatis.
4. Di halaman laporan, klik **Catat ke e-Kinerja**. Kegiatan akan dicatat dengan bukti tautan Drive.
5. Untuk membatalkan laporan terakhir: klik **Batalkan laporan terakhir**. Hanya laporan terakhir yang bisa dibatalkan.

## 6. Kuota dan Pembayaran

- Trial 3 laporan gratis.
- Berikutnya Rp 1.000 per laporan berhasil dibuat.
- Cek sisa kuota di menu **Billing**; isi saldo melalui QRIS.
- Jika kuota habis, aplikasi akan memberi pesan dan laporan tidak dibuat sampai paket diisi.

## 7. Pertanyaan Umum

**Apakah butuh Microsoft Word?**
Tidak. Pembuatan PDF sudah memakai komponen di dalam aplikasi.

**Data saya di mana?**
Laporan dan foto tersimpan di laptop Anda (`%LOCALAPPDATA%\LaporRHK`). Salinan final PDF ada di Google Drive milik Anda.

**Lupa password?**
Gunakan tautan lupa password di halaman masuk atau hubungi admin.

**Aplikasi tidak bisa masuk?**
Periksa Server URL, internet, dan pastikan email/password benar.

**Ada pesan error?**
Baca pesan di halaman; aplikasi sudah menjelaskan langkah perbaikannya. Jika tetap gagal, kirim tangkapan layar ke admin.

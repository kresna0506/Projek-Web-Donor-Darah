Proyek ini merupakan aplikasi web berbasis PHP dan MySQL yang memiliki alur autentikasi pengguna, informasi jadwal, artikel edukasi, hingga formulir pendaftaran donor.

* **Saran Nama Repositori:** `sistem-informasi-donor-darah` (menggantikan `ProjectWeb`)[cite: 2]
* **Deskripsi Singkat (Kolom *About* di GitHub):**
  > Aplikasi web sistem informasi layanan donor darah berbasis PHP dan MySQL dengan fitur autentikasi pengguna, jadwal kegiatan, artikel edukasi, dan pendaftaran donor online.
* **Topics (Tag GitHub):** `php`, `mysql`, `web-development`, `crud`, `information-system`

**Draf `README.md` (Siap Salin):**

```markdown
# Sistem Informasi Donor Darah

Aplikasi berbasis web yang dirancang untuk mempermudah masyarakat dalam mengakses informasi jadwal kegiatan donor darah, membaca artikel edukasi kesehatan, serta melakukan pendaftaran calon pendonor secara daring.

## Fitur Utama
* **Autentikasi Pengguna (`login.php`, `register.php`):** Sistem registrasi akun dan login pengguna untuk mengakses layanan pendaftaran.
* **Beranda & Profil Layanan (`beranda.php`, `about.php`):** Informasi utama mengenai alur, syarat, dan manfaat donor darah.
* **Jadwal Donor Darah (`jadwal.php`):** Daftar jadwal dan lokasi kegiatan donor darah yang tersedia.
* **Pendaftaran Donor (`daftar.php`):** Formulir pengisian data calon pendonor yang terhubung langsung ke basis data.
* **Artikel Edukasi (`artikel.php`):** Kumpulan artikel informatif seputar kesehatan dan donor darah.

## Teknologi yang Digunakan
* **Backend:** PHP Native
* **Frontend:** HTML5, CSS3 (`style.css`)
* **Database:** MySQL (`database/donor_darah.sql`)

## Cara Menjalankan di Lokal
1. Clone atau unduh repositori ini ke dalam folder server lokal (`htdocs` pada XAMPP atau `www` pada Laragon).
2. Buka **phpMyAdmin**, buat database baru dengan nama `donor_darah`, lalu impor berkas `database/donor_darah.sql`.
3. Sesuaikan konfigurasi koneksi server, username, dan password database pada berkas `koneksi.php`.
4. Jalankan Apache dan MySQL, lalu akses aplikasi melalui browser di `http://localhost/sistem-informasi-donor-darah/beranda.php`.

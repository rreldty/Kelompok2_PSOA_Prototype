SpendSense - Personal Finance Tracker (DevOps Project)

## Project Overview
SpendSense adalah aplikasi pelacak keuangan pribadi multi-platform yang dibangun menggunakan Flutter dan Supabase. Proyek ini difokuskan untuk menerapkan siklus pengembangan perangkat lunak modern dengan praktik DevOps dan otomatisasi CI/CD secara menyeluruh.

## Perkembangan Progres: Week 3 (Initial Prototype & Documentation)
Pada Minggu ke-3, fokus utama kelompok kami adalah melakukan inisialisasi lingkungan pengembangan (local environment), menyusun arsitektur dasar infrastruktur cloud di Azure, serta membangun prototipe otomatisasi uji kode menggunakan GitHub Actions.

### 1. Prototipe Pipeline Continuous Integration (CI)
Kami telah berhasil mengonfigurasi dan menguji pipeline CI dasar menggunakan GitHub Actions. Pipeline ini akan terpicu secara otomatis setiap kali ada aktivitas `push` maupun `pull request` ke branch `main` dan `develop`.

**Alur Pipeline CI Minggu Ini:**
* **Checkout Repository:** Menarik source code terbaru dari GitHub ke runner.
* **Setup Flutter:** Memasang SDK Flutter versi stabil pada lingkungan server.
* **Install Dependencies:** Menjalankan perintah `flutter pub get`.
* **Static Code Analysis:** Menjalankan `flutter analyze` untuk memindai error penulisan dan code smell.
* **Automated Unit & Widget Testing:** Mengeksekusi instruksi `flutter test` untuk memastikan fungsionalitas dasar aplikasi lolos skenario pengujian.

> 💡 **Status Pipeline:** [LIVE & PASSED] Seluruh tahapan pengujian otomatis di GitHub Actions telah berhasil berjalan dengan status sukses (Centang Hijau).


### ☁️ Setup Arsitektur Cloud & Infrastruktur Azure
Sesuai dengan target rancangan akhir, kami telah melakukan provisioning (setup manual) komponen infrastruktur dasar pada Azure Portal sebagai wadah deployment container di minggu-minggu berikutnya:

* **Resource Group:** `rg-spendsense` (Berfungsi sebagai manajemen grup terpusat seluruh layanan).
* **Azure Container Registry (ACR):** `acr_spendsense` (Berfungsi sebagai registry privat aman untuk menyimpan Docker Image aplikasi setelah dikompilasi).
* **Azure App Service (Web App - OS Linux):** Terbuka secara pasif pada URL penampung resmi kelompok kami. (Layanan ini dikonfigurasi menggunakan arsitektur Linux Container agar dapat melakukan pull otomatis dari ACR).


### 💻 Panduan Menjalankan Proyek di Lingkungan Lokal
Bagi asisten laboratorium atau dosen pengampu yang ingin melakukan verifikasi dan pengujian kode secara manual di lingkungan lokal, silakan ikuti instruksi terminal berikut:

1. Clone repositori ini ke direktori lokal Anda:
   git clone https://github.com/<username>/spendsense.git

2. Masuk ke folder proyek:
   cd spendsense

3. Unduh seluruh package dependencies yang dibutuhkan:
   flutter pub get

4. Jalankan static code analysis secara manual:
   flutter analyze

5. Eksekusi Automated Test Case lokal:
   flutter test

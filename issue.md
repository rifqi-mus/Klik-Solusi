# Epic: MVP Launch - Digital Products & Web Services Platform

## Overview
Membangun platform MVP untuk menjual produk digital (Modul Ajar Guru) dan penawaran jasa (Web, PPT, Formatting) menggunakan Laravel 13, Livewire, Filament, dan MySQL. Fokus utama adalah kecepatan rilis, kode yang bersih, dan fungsionalitas inti tanpa *overengineering*.

---

## Milestone 1: Foundation & Database Architecture
Tujuan: Menyiapkan struktur dasar aplikasi dan skema database yang *scalable*.

- [ ] **Task 1.1: Project Scaffolding**
  - Inisialisasi proyek Laravel 13 dengan database MySQL.
  - Install dan konfigurasi Tailwind CSS, Livewire, dan Filament Admin Panel.
  - Setup autentikasi bawaan Filament untuk akses Administrator.

- [ ] **Task 1.2: Database Schema Design**
  - Buat migrasi untuk tabel `products` (id, title, slug, description, price, Child/SD/SMP category, file_path/download_link, status).
  - Buat migrasi untuk tabel `orders` (id, order_number, customer_name, customer_whatsapp, product_id, total_price, status [pending, completed]).
  - Definisikan relasi Eloquent antara model `Product` dan `Order`.

---

## Milestone 2: Landing Page & Service Showcase (Frontend)
Tujuan: Membangun halaman utama yang responsif untuk mengonversi pengunjung menjadi pembeli atau klien jasa.

- [ ] **Task 2.1: UI/UX Implementation with Blade & Tailwind**
  - Implementasikan struktur *single-page* atau multi-halaman sederhana yang mencakup:
    - Hero Section (Value proposition yang kuat).
    - Jasa Section (Web Dev, PPT, Document Formatting) dengan tombol CTA langsung ke WhatsApp.
    - Testimonial & FAQ Section.

- [ ] **Task 2.2: Livewire Global Component Layout**
  - Pastikan semua komponen frontend menggunakan Livewire untuk transisi yang dinamis dan interaksi yang mulus tanpa *full-page reload*.

---

## Milestone 3: Digital Product Catalog & Filament Admin
Tujuan: Menyediakan antarmuka bagi admin untuk mengelola produk dan halaman katalog bagi pengunjung untuk melihat produk digital yang tersedia.

- [ ] **Task 3.1: Filament Resource Management**
  - Buat `ProductResource` di Filament untuk operasi CRUD produk digital.
  - Tambahkan fitur *file upload* aman atau input tautan (Google Drive) untuk distribusi produk di dalam form Filament.

- [ ] **Task 3.2: Livewire Catalog Component**
  - Buat komponen Livewire `ProductCatalog` pada frontend untuk menampilkan produk digital yang aktif.
  - Implementasikan filter sederhana berdasarkan kategori tingkat pendidikan (TK, SD, SMP).

---

## Milestone 4: Checkout & WhatsApp Integration Pipeline
Tujuan: Memproses pembelian produk digital menggunakan jalur MVP (otomatisasi via WhatsApp redirect) tanpa *payment gateway* pihak ketiga.

- [ ] **Task 4.1: Livewire Checkout Form**
  - Buat modal atau halaman ringkas untuk data pembeli (Nama, WhatsApp, Email).
  - Validasi data input secara *real-time* menggunakan fitur validasi Livewire.

- [ ] **Task 4.2: Order Creation & WhatsApp Redirect Logic**
  - Saat tombol "Beli Sekarang" ditekan:
    - Simpan data transaksi ke tabel `orders` dengan status `pending`.
    - Generate pesan teks otomatis untuk WhatsApp (Detail Order, Total Harga, Instruksi Transfer).
    - Alihkan (*redirect*) pengguna ke URL WhatsApp Web/API menggunakan nomor admin yang dikonfigurasi di `.env`.

---

## Milestone 5: Product Distribution System (Post-Purchase)
Tujuan: Memastikan pelanggan menerima produk digital setelah pembayaran dikonfirmasi secara manual oleh admin.

- [ ] **Task 5.1: Filament Order Verification Control**
  - Buat `OrderResource` di Filament untuk memantau transaksi masuk.
  - Tambahkan *custom action button* di Filament bernama "Confirm & Deliver" untuk mengubah status order dari `pending` menjadi `completed`.

- [ ] **Task 5.2: Secure Delivery Trigger**
  - Ketika admin menekan "Confirm & Deliver":
    - Sistem secara otomatis mengonstruksi pesan WhatsApp atau Email berisi tautan akses aman (Google Drive/Download link) menuju file produk digital terkait untuk dikirimkan ke pelanggan.

---

## Definition of Done (DoD) for Developer/AI
1. Semua fitur di atas lulus uji coba lokal tanpa error penulisan sintaks PHP/Livewire.
2. Form input memiliki validasi yang aman terhadap *SQL Injection* atau data kosong.
3. Alur dari mengklik katalog produk hingga dialihkan ke WhatsApp berjalan 100% mulus.
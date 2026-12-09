# IntegrationTest
Disini adalah jawaban dari test integrasi

# No 1<br>
Pertama saya akan menjelaskan mengenai beberapa komponen yang ada di gambar diagram

<img width="1218" height="718" alt="image" src="https://github.com/user-attachments/assets/f3159caa-5672-416e-88ab-9d1b0a187fad" />

Peran masing-masing komponen:<br>
# Komponen A yaitu Spring Boot<br>
**Penjelasan**: <br>
- Spring boot merepresentasikan implementasi beberapa layanan backend atau microservices berbasis Java yang menangani logika bisnis dan menyediakan REST API bagi aplikasi mobile.<br><br>
  
# Komponen B yaitu Service Worker<br>
**Penjelasan**: <br>
- Bertugas menjalankan proses latar belakang (background processing) secara asinkron—baik di sisi klien (caching, sinkronisasi saat koneksi tidak stabil, push notification) maupun sebagai background worker untuk antrean proses yang tidak membutuhkan respons instan (misalnya pemrosesan dokumen atau pembaruan status).<br><br>

# Komponen C yaitu Service-Oriented Architecture<br>
**Penjelasan**: <br>
- SOA berperan sebagai pendekatan arsitektur yang memecah fungsi bisnis pinjaman online (seperti registrasi/KYC, pengajuan pinjaman, credit scoring, pencairan dana, dan pembayaran cicilan) menjadi layanan-layanan (services) yang modular dan dapat digunakan kembali.<br><br>

# Komponen D yaitu Kibana<br>
**Penjelasan**: <br>
igunakan untuk memvisualisasikan log sistem dan memantau lalu lintas integrasi antar-layanan, sehingga tim dapat mendeteksi error, latency, atau kegagalan transaksi secara real-time.<br><br>

# Komponen E yaitu Jenkins<br>
**Penjelasan**: <br> 
Mengotomatiskan siklus Continuous Integration dan Continuous Delivery (proses build, pengujian otomatis, hingga deployment layanan integrasi) agar pembaruan fitur berjalan cepat, konsisten, dan minim kesalahan manual.<br><br>

# Komponen F yaitu Core Banking System<br>
**Penjelasan**: <br>
Sistem inti perbankan/keuangan yang mengelola data rekening nasabah, saldo, mutasi, transaksi, pencatatan buku besar (ledger), dan status pinjaman utama.<br><br>

# Komponen G yaitu OpenAI 3.1<br>
**Penjelasan**: <br>
Merupakan sistem inti pencatatan finansial yang mengelola data rekening nasabah, pembentukan fasilitas pinjaman, pencairan dana (disbursement), jadwal angsuran, perhitungan bunga/denda, hingga pembukuan transaksi (ledger).<br><br>

Setelah itu berikut adalah flow chart dari arsitektur design untuk no 1
<img width="572" height="1292" alt="Diagram Tanpa Judul drawio (1)" src="https://github.com/user-attachments/assets/573729ef-e222-4323-83a1-3ad4cdcccac1" /><br><br>

# No 2<br>
Berikut adalah spesifikasi API terkait fungsi pinjaman online:
| Atribut | Detail |
| :--- | :--- |
| **Endpoint** | `POST /v1/loans/repayments` |
| **Tujuan** | Mencatat pembayaran cicilan pinjaman nasabah |
| **Auth & Header** | `Authorization: Bearer <JWT>`, `Idempotency-Key: <UUID>` |
| **Request Body** | `loanAccountNumber` (string, wajib), `amount` (number, wajib, > 0), `paymentMethod` (`VA_TRANSFER`, `EWALLET`, `DEBIT_AUTODEBIT`) |
| **Response Sukses (`200`)** | `paymentId`, `loanAccountNumber`, `remainingPrincipal`, `remainingInstallments`, `status` (`PAID` / `PARTIAL`), `paidAt` |
| **Response Gagal (`400`/`404`/`422`)** | `errorCode`, `message`, `traceId` (mis. `LOAN_NOT_FOUND`, `AMOUNT_EXCEEDS_OUTSTANDING`) |

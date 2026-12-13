# 💰 MoneyBot / DompetPintar — Backend Showcase

> 🔒 **Private Source Code — Public Showcase Only**  
> Source code untuk proyek ini disimpan di **private repository**. Repo publik ini hanya berisi ringkasan arsitektur, fitur, dan dokumentasi API sebagai portofolio sehingga kode inti tidak dapat dilihat atau di-clone secara publik.

![Status](https://img.shields.io/badge/Repository-Private%20Source%20Code-red?style=flat)
![Go Version](https://img.shields.io/badge/Go-1.25-00ADD8?style=flat&logo=go)
![Framework](https://img.shields.io/badge/Framework-Gin-00ADD8?style=flat&logo=go)
![Database](https://img.shields.io/badge/Database-SQLite-003B57?style=flat&logo=sqlite)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Online-brightgreen?style=flat)](https://dompetpintar.a76labs.online)

**MoneyBot / DompetPintar** adalah sistem manajemen keuangan personal hybrid berkinerja tinggi yang menggabungkan kecepatan **Telegram Bot** dengan kelengkapan **Web Dashboard**. Dibangun menggunakan **Go (Golang)** untuk efisiensi dan skalabilitas, backend ini menangani pencatatan transaksi real-time, manajemen langganan, serta verifikasi pembayaran otomatis berbasis **OCR (Optical Character Recognition)**.

🔗 **Live Demo:** https://dompetpintar.a76labs.online

---

## 🚀 Motivasi Proyek

Alat pencatat pengeluaran tradisional sering lambat, manual, dan terfragmentasi. MoneyBot dibuat untuk menyederhanakan pelacakan keuangan lewat otomasi dan interaksi instan:

- **Instant Input:** Catat pemasukan dan pengeluaran langsung dari chat Telegram berbasis webhook.
- **Automated Subscription Verification:** Tanpa validasi admin manual — bukti transfer diverifikasi otomatis menggunakan OCR.
- **Data Ownership:** Pengguna dapat mengekspor laporan keuangan ke Excel kapan saja.

---

## 🌟 Fitur Utama

### 1. 🤖 Integrasi Telegram Bot (Webhook-Based)
- **Smart Parsing:** Format input cepat seperti `+50000 Salary` atau `-20000 Lunch`.
- **Interactive UI:** Tombol inline untuk pemilihan kategori dan konfirmasi hapus.
- **Real-Time Feedback:** Notifikasi instan saat transaksi tersimpan atau batas harian terlampaui.

### 2. 💳 Verifikasi Pembayaran Otomatis (OCR-Powered)
- **AI OCR Integration:** Memanfaatkan **OCR.Space API** untuk mengekstrak teks dari tangkapan layar bukti transfer.
- **Validation Logic:** Mendeteksi kata kunci sukses (*SUCCESS*, *COMPLETED*), bank/e-wallet yang didukung (BCA, DANA, GoPay), serta nominal transfer.
- **Auto Activation:** Pembayaran valid otomatis mengaktifkan status langganan pengguna (`active`).

### 3. 📊 Dashboard-Ready REST API
- **Analytics Endpoints:** Data grafik keuangan harian dan rincian per kategori.
- **Excel Export:** Pembuatan laporan `.xlsx` menggunakan **Excelize**.
- **Budget Control:** Middleware pembatas transaksi jika pengeluaran harian melebihi limit.

### 4. 🔐 Security & Role-Based Access Control
- **JWT Authentication:** Autentikasi stateless berbasis token.
- **User Roles:** Pemisahan hak akses antara pengguna standar dan `Super Admin`.
- **Subscription Middleware:** `RequireActiveOrTrial` memastikan hanya akun aktif/trial yang dapat mengakses fitur premium.

---

## 🛠️ Tech Stack & Arsitektur

Menggunakan **Monolithic Architecture** demi kesederhanaan deployment dan keandalan:

| Komponen | Teknologi | Deskripsi |
| :--- | :--- | :--- |
| **Language** | Go (Golang) | Logika bisnis inti dengan konkurensi tinggi |
| **Framework** | Gin Gonic | HTTP web framework yang cepat dan ringan |
| **Database** | SQLite | Database ringan tanpa konfigurasi eksternal |
| **ORM** | GORM | Operasi database yang aman dan ekspresif |
| **Authentication** | JWT | Autentikasi stateless |
| **OCR Service** | OCR.Space API | Ekstraksi teks otomatis dari gambar bukti bayar |
| **Reporting** | Excelize | Generator laporan Excel berkinerja tinggi |

### 📂 Ringkasan Struktur Modul

```text
backend-gin/
├── handlers/      # Controller logic (Transactions, Payments, Telegram Webhook)
├── middleware/    # JWT auth & subscription guards
├── models/        # GORM database models
├── utils/         # Helper utilities (JWT, parsing, helpers)
└── main.go        # Application entry point & router setup
```

---

## 🔌 Ringkasan API Endpoints

| Method | Endpoint | Deskripsi | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/login` | Autentikasi dan penerbitan JWT | ❌ |
| `POST` | `/telegram/webhook` | Penerima webhook Telegram | ❌ |
| `POST` | `/api/transactions` | Membuat transaksi baru | ✅ |
| `GET` | `/api/chart/daily` | Data grafik keuangan harian | ✅ |
| `GET` | `/api/export` | Unduh laporan keuangan Excel | ✅ |
| `POST` | `/api/verify-payment` | Unggah bukti pembayaran (cek OCR otomatis) | ✅ |

---

## 📌 Status Akses Source Code

- Repository ini **hanya berisi dokumentasi showcase**.
- Source code lengkap tidak dipublikasikan dan tidak tersedia untuk `git clone`.
- Untuk mencoba aplikasinya, kunjungi **Live Demo**: https://dompetpintar.a76labs.online

# 🛡️ BaGi BE Auth Service (gRPC)

**BaGi BE Auth Service** adalah microservice **autentikasi** dan **otorisasi** berbasis **gRPC** untuk aplikasi **BaGi (Barang Gratis)**.  
Service ini bertanggung jawab untuk:
- Registrasi user baru.
- Login user.
- Mengirim & memverifikasi OTP.
- Menghasilkan & memvalidasi **JWT token**.

Dengan gRPC, komunikasi antar service menjadi lebih cepat, efisien, dan strongly-typed.

---

## 🚀 Fitur Utama

- **📱 Register User** — Registrasi via nomor telepon/email.
- **🔑 Login User** — Autentikasi menggunakan kredensial valid.
- **📨 OTP Service** — Mengirim & memvalidasi kode OTP.
- **🗝️ JWT Token** — Token-based session untuk keamanan antar service.
- **🔄 Refresh Token** — Memperbarui token yang hampir kedaluwarsa.

---

## 🏗️ Arsitektur Singkat

Arsitektur **Clean Architecture** untuk gRPC:

```

.
├── proto/                # Definisi .proto file
│   └── auth.proto
├── service/              # Business logic
│   └── auth\_service.go
├── repository/           # Data access layer
│   └── user\_repository.go
├── config/               # Konfigurasi env & koneksi DB
├── main.go                # Entry point gRPC server
└── go.mod

````

Flow kerja:
1. Client memanggil RPC di `auth.proto`.
2. gRPC server menerima request → memproses business logic di `service`.
3. `service` memanggil `repository` untuk query database.
4. Hasil diproses dan dikirim balik ke client dalam format gRPC response.

---

## ⚙️ Teknologi

- **Golang** — Bahasa utama.
- **gRPC** — Framework komunikasi antar service.
- **Protocol Buffers** — Definisi struktur data.
- **PostgreSQL** — Database user & token.
- **Redis** — Cache OTP & session.
- **JWT** — Autentikasi berbasis token.
- **Docker** — Containerization.

---

### 3. Generate gRPC Code

```bash
protoc --go_out=. --go-grpc_out=. proto/auth.proto
```

### 4. Jalankan Service

```bash
go run main.go
```

---

## 📌 Catatan

* Semua password di-*hash* dengan bcrypt sebelum disimpan.
* OTP disimpan di Redis dan akan kadaluwarsa sesuai `OTP_EXPIRATION`.
* Gunakan **TLS** untuk keamanan komunikasi gRPC.

---

## 📜 Lisensi

FebOrg. License © 2025 — **BaGi Team**

```

---
```

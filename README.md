<div align="center">

# Kostify

**Sistem Manajemen Kost / Boarding House**

Proyek Object Oriented Programming — Java, JavaFX, dan MySQL

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/JavaFX-Launcher-007396?style=for-the-badge&logo=java&logoColor=white" alt="JavaFX"/>
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Docker-Database-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/HTML%20%7C%20CSS%20%7C%20JS-Antarmuka-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML CSS JS"/>
  <img src="https://img.shields.io/badge/OOP-Project-6C63FF?style=for-the-badge" alt="OOP"/>
</p>

</div>

---

## 📖 Tentang Aplikasi

**Kostify** adalah aplikasi desktop untuk membantu pengelola kost mengurus kamar, penghuni, dan pembayaran sewa dalam satu tempat. Aplikasi ini dikembangkan oleh **Kelompok 5** sebagai tugas kelompok mata kuliah Pemrograman Berorientasi Objek (OOP) di Universitas Syiah Kuala.

Cara kerjanya: saat dijalankan, aplikasi menampilkan jendela kecil "Kostify Server Aktif" dan menyalakan server lokal di komputer Anda, lalu otomatis membuka antarmuka Kostify di browser. Seluruh data tersimpan di database MySQL.

## 🎯 Tujuan

Pengelola kost yang masih mencatat secara manual sering kesulitan melacak kamar yang kosong, penghuni yang menunggak, dan cicilan yang sudah masuk. Kostify dibuat untuk:

- 🛏️ memantau status kamar (terisi / kosong) secara real-time;
- 👥 mendata penghuni, mulai dari masuk sampai keluar;
- 💳 membuat tagihan sewa bulanan otomatis dan mencatat pembayarannya, termasuk sistem 50/50 dan cicilan, lengkap dengan foto bukti transfer;
- 📊 menampilkan ringkasan pendapatan dan tunggakan di dashboard.

Dari sisi akademik, proyek ini menjadi sarana menerapkan konsep OOP (enkapsulasi, pemisahan kelas berdasarkan tanggung jawab, dan arsitektur berlapis) pada aplikasi berbasis basis data.

## ✨ Fitur

| Fitur | Deskripsi |
| --- | --- |
| 🔐 Login pengelola | Masuk dengan email dan password admin |
| 📊 Dashboard | Jumlah kamar terisi dan kosong, total pendapatan, dan total tunggakan |
| 🛏️ Manajemen kamar | Tambah, ubah, hapus, cari, dan filter kamar berdasarkan status |
| 👥 Manajemen penghuni | Tambah, ubah, tandai keluar, dan hapus penghuni; status kamar ikut berubah otomatis |
| 🧾 Tagihan otomatis | Satu tagihan per penghuni aktif setiap bulan, jatuh tempo tanggal 10, kode berformat `INV-yyyyMM-XXXXXX` |
| 💳 Tiga metode pembayaran | **Lunas langsung**, **50/50** (2 termin), dan **Cicil** (bebas) |
| 📷 Bukti transfer | Setiap input pembayaran wajib melampirkan foto (JPG/PNG, maks. 5 MB) |
| ✅ Tandai lunas manual | Untuk metode cicil, admin menekan tombol "Tandai Lunas" saat cicilan selesai |
| ⏰ Status otomatis | Tagihan berstatus *Belum Lunas*, *Sebagian*, *Lunas*, atau *Jatuh Tempo* |
| 🕘 Riwayat pembayaran | Daftar setiap input pembayaran, nominal, tanggal, dan thumbnail bukti per tagihan |

### Aturan Metode Pembayaran

| Metode | Jumlah input | Bukti transfer | Status Lunas |
| --- | --- | --- | --- |
| **Lunas langsung** | 1 kali, nominal penuh | Wajib | Otomatis |
| **50/50** | 2 kali, masing-masing 50% | Wajib di setiap input | Otomatis setelah input ke-2 |
| **Cicil** | Bebas berapa kali, nominal bebas (tidak boleh melebihi sisa tagihan) | Wajib di setiap input | Manual, admin menekan "Tandai Lunas" |

Metode dipilih pada input pertama dan terkunci untuk tagihan tersebut.

## 🛠️ Teknologi

| Teknologi | Kegunaan |
| --- | --- |
| ☕ Java | Bahasa pemrograman utama |
| 🖼️ JavaFX (`javafx.controls`) | Jendela peluncur aplikasi |
| 🌐 `com.sun.net.httpserver` | Server HTTP lokal bawaan JDK yang menyajikan antarmuka dan API |
| 🎨 HTML, CSS, JavaScript | Antarmuka pengguna (di `src/main/resources/ui`) |
| 🐬 MySQL 8.0 | Basis data |
| 🔌 MySQL Connector/J 8.4.0 | Koneksi JDBC |
| 🐳 Docker | Menjalankan MySQL tanpa instalasi manual |
| 🔧 Make | Otomatisasi unduh dependensi, kompilasi, dan menjalankan aplikasi |

## 🧱 Arsitektur

```mermaid
flowchart LR
    B["Browser<br/>HTML / CSS / JS"] -->|"HTTP /api/..."| M["MainApp<br/>(JavaFX + HTTP server)"]
    M --> F["FrontendBridge"]
    F --> S["KostService<br/>TagihanOtomatisService"]
    S --> D["DAO<br/>(JDBC)"]
    D --> DB[("MySQL<br/>kostify_db")]
    S --> U["uploads/bukti<br/>(foto bukti transfer)"]
```

## 📁 Struktur Proyek

```text
Kostify/
├── Makefile                      # perintah: deps, compile, run, db-up, db-down, clean
├── database/
│   └── schema.sql                # skema database + data awal
├── lib/                          # MySQL Connector/J (diunduh oleh make deps)
├── uploads/bukti/                # foto bukti transfer (dibuat otomatis saat dipakai)
└── src/main/
    ├── java/com/kostify/
    │   ├── MainApp.java          # peluncur JavaFX + server HTTP + routing API
    │   ├── config/               # DatabaseConfig, DatabaseMigration
    │   ├── model/                # Pengelola, Kamar, Penghuni, Pembayaran, PembayaranDetail
    │   ├── dao/                  # akses data (JDBC) per entitas
    │   ├── service/              # KostService, TagihanOtomatisService, BuktiTransferStorage
    │   └── bridge/               # FrontendBridge (penghubung API dan service, keluaran JSON)
    └── resources/ui/             # index.html, css/styles.css, js/app.js
```

## 🧰 Persyaratan

- ☕ **JDK 21 atau lebih baru.** Pastikan juga memenuhi syarat minimum versi JavaFX yang dipakai (default `25.0.1`; ubah dengan `make run JFX_VER=<versi>` bila JDK Anda lebih lama).
- 🐳 **Docker** untuk menjalankan MySQL (atau MySQL 8.0 yang sudah terpasang sendiri).
- 🔧 **make** dan **curl**.
- 🌐 Browser modern (Chrome, Firefox, Safari, atau Edge).
- 🖥️ Perintah `make deps` secara bawaan mengunduh JavaFX untuk **macOS Apple Silicon** (`mac-aarch64`). Untuk sistem lain, ganti `mac-aarch64` di `Makefile` dengan `win` (Windows) atau `linux` (Linux).

## 🚀 Instalasi dan Menjalankan

**1. Ambil kode**

```bash
git clone https://github.com/yuenothingelse/Kostify.git
cd Kostify
```

**2. Unduh dependensi** (MySQL Connector dan JavaFX, cukup sekali)

```bash
make deps
```

**3. Jalankan database MySQL**

```bash
make db-up
```

Perintah ini membuat container `kostify-mysql` (password root `rootpass`, database `kostify_db`, port `3306`). Tunggu beberapa detik sampai MySQL siap.

**4. Impor skema dan data awal** (cukup sekali untuk database baru)

```bash
docker exec -i kostify-mysql mysql -uroot -prootpass < database/schema.sql
```

**5. Jalankan aplikasi**

```bash
make run
```

Jendela "Kostify Server Aktif" akan muncul dan browser terbuka otomatis. Tutup jendela tersebut untuk menghentikan aplikasi.

Perintah lain:

| Perintah | Fungsi |
| --- | --- |
| `make help` | Menampilkan daftar perintah |
| `make compile` | Kompilasi kode dan salin resources |
| `make db-down` | Menghentikan container MySQL |
| `make clean` | Menghapus folder hasil kompilasi (`out`) |

> **Catatan:** pengaturan koneksi database ada di `src/main/java/com/kostify/config/DatabaseConfig.java`. Sesuaikan jika port, username, atau password MySQL Anda berbeda. Skema dari versi sebelumnya akan diperbarui otomatis saat aplikasi dijalankan.

## 🔑 Akun Demo

| Email | Password |
| --- | --- |
| `admin@kostify.id` | `admin123` |

Data awal juga berisi enam kamar contoh (A1–A4, B1–B2).

## 💡 Contoh Penggunaan

### 1. Masuk dan menambah penghuni

1. Login dengan akun demo di atas.
2. Buka menu **Penghuni** lalu tekan tombol tambah.
3. Isi nama, nomor HP, alamat asal, pilih kamar yang kosong, dan tanggal masuk, lalu **Simpan**.
4. Kamar otomatis berubah menjadi *Terisi* dan tagihan bulan itu langsung dibuat di menu **Pembayaran**.

### 2. Membayar dengan metode 50/50

Contoh: kamar A1 dengan tagihan **Rp 1.500.000**.

1. Menu **Pembayaran** → pada tagihan, tekan **Input Pembayaran**.
2. Pilih metode **50/50**. Nominal terisi otomatis **Rp 750.000**.
3. Pilih tanggal bayar, unggah foto bukti transfer, lalu **Simpan Pembayaran**. Status menjadi *Sebagian*.
4. Tekan **Bayar Termin 2/2**. Nominal terisi sisa **Rp 750.000**, unggah bukti kedua, lalu simpan. Status menjadi *Lunas*.

### 3. Membayar dengan metode Cicil

Contoh: tagihan **Rp 1.500.000**.

1. Pilih metode **Cicil**, isi nominal **Rp 500.000**, unggah bukti, lalu simpan (status *Sebagian*).
2. Tekan **Tambah Cicilan** dan ulangi, misalnya **Rp 400.000** dan **Rp 600.000**, masing-masing dengan bukti transfernya.
3. Setelah cicilan selesai, tekan **Tandai Lunas** untuk menutup tagihan.

### 4. Membayar lunas langsung

Pilih metode **Lunas Langsung**, nominal terisi penuh, unggah bukti, dan simpan. Status langsung *Lunas*.

## 🗄️ Dokumentasi Pendukung

- **Skema database:** [`database/schema.sql`](database/schema.sql)

```mermaid
erDiagram
    KAMAR ||--o{ PENGHUNI : "dihuni oleh"
    PENGHUNI ||--o{ PEMBAYARAN : "memiliki tagihan"
    PEMBAYARAN ||--o{ PEMBAYARAN_DETAIL : "dicicil / diinput"
    PENGELOLA {
        int id_pengelola PK
        string email
    }
    KAMAR {
        int id_kamar PK
        string nomor
        decimal harga
        enum status
    }
    PENGHUNI {
        int id_penghuni PK
        int id_kamar FK
        date tanggal_masuk
        enum status_aktif
    }
    PEMBAYARAN {
        int id_pembayaran PK
        int id_penghuni FK
        string periode
        decimal nominal
        enum metode
        enum status
    }
    PEMBAYARAN_DETAIL {
        int id_detail PK
        int id_pembayaran FK
        date tanggal_bayar
        decimal nominal
        string bukti_path
    }
```

## 👥 Tim Pengembang

Proyek ini dikembangkan oleh **Kelompok 5** untuk mata kuliah Pemrograman Berorientasi Objek, Universitas Syiah Kuala.

| 👨‍💻 Anggota | 🎓 NIM |
| --- | --- |
| _Nama anggota 1_ | _NIM_ |
| _Nama anggota 2_ | _NIM_ |
| _Nama anggota 3_ | _NIM_ |
| _Nama anggota 4_ | _NIM_ |

## 📦 Maintainer Repositori

GitHub: [@yuenothingelse](https://github.com/yuenothingelse)

## 📄 Lisensi

Lihat berkas [LICENSE](LICENSE).

<div align="center">

**Dibuat dengan Java ☕ untuk memudahkan pengelolaan kost**

</div>

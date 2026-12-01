<div align="center">
# Kostify

**Sistem Manajemen Kost**

Aplikasi desktop untuk membantu pengelola kost mengelola kamar, penghuni, dan pembayaran sewa dalam satu sistem.

Proyek Object Oriented Programming — Universitas Syiah Kuala

\<p align="center">   \<img src="[https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white](https://img.shields.io/badge/Java-ED8B00?style=flat-square\&logo=openjdk\&logoColor=white)" alt="Java"/>   \<img src="[https://img.shields.io/badge/JavaFX-007396?style=flat-square&logo=java&logoColor=white](https://img.shields.io/badge/JavaFX-007396?style=flat-square\&logo=java\&logoColor=white)" alt="JavaFX"/>   \<img src="[https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square\&logo=mysql\&logoColor=white)" alt="MySQL"/>   \<img src="[https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-2496ED?style=flat-square\&logo=docker\&logoColor=white)" alt="Docker"/>   \<img src="[https://img.shields.io/badge/OOP-Project-6C63FF?style=flat-square](https://img.shields.io/badge/OOP-Project-6C63FF?style=flat-square)" alt="OOP"/> \</p>
</div>

---

## Tentang Aplikasi

Kostify adalah aplikasi desktop yang dikembangkan untuk membantu pengelola kost dalam mengelola kamar, data penghuni, serta pembayaran sewa secara terintegrasi.

Aplikasi ini dikembangkan oleh **Kelompok 5** sebagai tugas kelompok mata kuliah Pemrograman Berorientasi Objek (OOP) di Universitas Syiah Kuala.

Saat dijalankan, Kostify menampilkan jendela peluncur JavaFX yang mengaktifkan server lokal dan membuka antarmuka aplikasi melalui browser. Seluruh data utama disimpan dalam database MySQL.

## Tujuan

Pengelolaan kost secara manual dapat menyulitkan pengelola dalam memantau ketersediaan kamar, mencatat penghuni, serta melacak pembayaran dan tunggakan.

Kostify dikembangkan untuk membantu proses tersebut melalui beberapa fungsi utama:

- Memantau status kamar, baik terisi maupun kosong.
- Mengelola data penghuni dari awal masuk hingga keluar.
- Membuat tagihan sewa bulanan secara otomatis.
- Mencatat pembayaran lunas, pembayaran 50/50, dan cicilan.
- Menyimpan bukti pembayaran.
- Menampilkan ringkasan pendapatan dan tunggakan.

Dari sisi akademik, proyek ini menjadi sarana penerapan konsep Object Oriented Programming, seperti enkapsulasi, pemisahan tanggung jawab kelas, dan arsitektur berlapis dalam aplikasi berbasis database.

## Fitur

| Fitur              | Deskripsi                                                                  |
| ------------------ | -------------------------------------------------------------------------- |
| Login pengelola    | Autentikasi menggunakan email dan password admin                           |
| Dashboard          | Menampilkan jumlah kamar, pendapatan, dan tunggakan                        |
| Manajemen kamar    | Menambah, mengubah, menghapus, mencari, dan memfilter kamar                |
| Manajemen penghuni | Mengelola data penghuni, termasuk status keluar                            |
| Tagihan otomatis   | Membuat tagihan bulanan untuk penghuni aktif dengan jatuh tempo tanggal 10 |
| Metode pembayaran  | Mendukung pembayaran lunas, 50/50, dan cicilan                             |
| Bukti pembayaran   | Mengunggah bukti transfer dalam format JPG atau PNG                        |
| Status tagihan     | Memantau status belum lunas, sebagian, lunas, dan jatuh tempo              |
| Riwayat pembayaran | Menampilkan nominal, tanggal, dan bukti pembayaran                         |

### Metode Pembayaran

| Metode         | Ketentuan                                  | Status Lunas                       |
| -------------- | ------------------------------------------ | ---------------------------------- |
| Lunas langsung | Pembayaran penuh dalam satu kali input     | Otomatis                           |
| 50/50          | Dua termin, masing-masing 50% dari tagihan | Otomatis setelah termin kedua      |
| Cicil          | Nominal dan jumlah cicilan fleksibel       | Manual melalui tombol Tandai Lunas |

Setiap input pembayaran wajib menyertakan bukti transfer. Metode pembayaran dipilih pada input pertama dan tidak dapat diubah untuk tagihan tersebut.

## Teknologi

| Teknologi             | Kegunaan                                                    |
| --------------------- | ----------------------------------------------------------- |
| Java                  | Bahasa pemrograman utama                                    |
| JavaFX                | Jendela peluncur aplikasi                                   |
| Java HTTP Server      | Server HTTP lokal untuk antarmuka dan API                   |
| HTML, CSS, JavaScript | Antarmuka pengguna                                          |
| MySQL 8.0             | Penyimpanan data                                            |
| MySQL Connector/J     | Koneksi database melalui JDBC                               |
| Docker                | Menjalankan database MySQL                                  |
| Make                  | Otomatisasi dependensi, kompilasi, dan menjalankan aplikasi |

## Arsitektur

```mermaid
flowchart LR
    B["Browser<br/>HTML / CSS / JS"] -->|"HTTP /api/..."| M["MainApp<br/>JavaFX + HTTP Server"]
    M --> F["FrontendBridge"]
    F --> S["KostService<br/>TagihanOtomatisService"]
    S --> D["DAO<br/>JDBC"]
    D --> DB[("MySQL<br/>kostify_db")]
    S --> U["uploads/bukti<br/>Bukti Transfer"]
```

## Struktur Proyek

```text
Kostify/
├── Makefile
├── database/
│   └── schema.sql
├── lib/
├── uploads/
│   └── bukti/
└── src/main/
    ├── java/com/kostify/
    │   ├── MainApp.java
    │   ├── config/
    │   ├── model/
    │   ├── dao/
    │   ├── service/
    │   └── bridge/
    └── resources/
        └── ui/
            ├── index.html
            ├── css/
            └── js/
```

## Persyaratan

Sebelum menjalankan aplikasi, pastikan perangkat telah memiliki:

- JDK 21 atau lebih baru.
- Docker untuk menjalankan MySQL, atau MySQL 8.0 yang sudah terpasang.
- Make dan curl.
- Browser modern seperti Chrome, Firefox, Safari, atau Edge.

JavaFX versi default yang digunakan adalah `25.0.1`. Sesuaikan versi JavaFX jika menggunakan JDK yang lebih lama.

Dependensi JavaFX pada Makefile secara default ditujukan untuk macOS Apple Silicon (`mac-aarch64`). Untuk Windows atau Linux, sesuaikan platform pada Makefile.

## Instalasi dan Menjalankan

### 1. Clone repository

```bash
git clone https://github.com/yuenothingelse/Kostify.git
cd Kostify
```

### 2. Unduh dependensi

```bash
make deps
```

Perintah ini mengunduh JavaFX dan MySQL Connector/J yang diperlukan.

### 3. Jalankan database

```bash
make db-up
```

Perintah tersebut menjalankan container MySQL dengan konfigurasi berikut:

| Konfigurasi | Nilai           |
| ----------- | --------------- |
| Container   | `kostify-mysql` |
| Database    | `kostify_db`    |
| Username    | `root`          |
| Password    | `rootpass`      |
| Port        | `3306`          |

Tunggu hingga MySQL siap menerima koneksi.

### 4. Impor database

Untuk database baru, jalankan:

```bash
docker exec -i kostify-mysql mysql -uroot -prootpass < database/schema.sql
```

Langkah ini cukup dilakukan sekali untuk database baru.

### 5. Jalankan aplikasi

```bash
make run
```

Jendela **Kostify Server Aktif** akan muncul dan browser terbuka secara otomatis.

Untuk menghentikan aplikasi, tutup jendela peluncur tersebut.

### Perintah Makefile

| Perintah       | Fungsi                                   |
| -------------- | ---------------------------------------- |
| `make help`    | Menampilkan daftar perintah              |
| `make deps`    | Mengunduh dependensi                     |
| `make compile` | Mengompilasi kode dan menyalin resources |
| `make run`     | Menjalankan aplikasi                     |
| `make db-up`   | Menjalankan database MySQL               |
| `make db-down` | Menghentikan container MySQL             |
| `make clean`   | Menghapus hasil kompilasi                |

Konfigurasi koneksi database dapat ditemukan pada:

`src/main/java/com/kostify/config/DatabaseConfig.java`

Sesuaikan konfigurasi tersebut apabila port, username, atau password MySQL berbeda dari konfigurasi default.

Skema database dari versi sebelumnya akan diperbarui secara otomatis saat aplikasi dijalankan.

## Akun Demo

| Email              | Password   |
| ------------------ | ---------- |
| `admin@kostify.id` | `admin123` |

Database awal juga menyediakan enam kamar contoh, yaitu A1–A4 dan B1–B2.

## Contoh Penggunaan

### 1. Menambahkan penghuni

1. Login menggunakan akun demo.
2. Buka menu **Penghuni**.
3. Pilih tombol tambah penghuni.
4. Isi nama, nomor HP, alamat asal, kamar, dan tanggal masuk.
5. Simpan data penghuni.

Setelah penghuni ditambahkan, status kamar berubah menjadi Terisi dan tagihan bulan berjalan dibuat pada menu Pembayaran.

### 2. Pembayaran 50/50

Contoh tagihan kamar A1 sebesar Rp1.500.000.

1. Buka menu **Pembayaran**.
2. Pilih tagihan dan tekan Input Pembayaran.
3. Pilih metode 50/50.
4. Nominal pembayaran pertama terisi Rp750.000.
5. Pilih tanggal pembayaran dan unggah bukti transfer.
6. Simpan pembayaran pertama.
7. Lanjutkan dengan termin kedua sebesar Rp750.000.

Setelah kedua termin berhasil dicatat, status tagihan menjadi Lunas.

### 3. Pembayaran cicilan

Contoh tagihan sebesar Rp1.500.000.

1. Pilih metode Cicil.
2. Masukkan pembayaran pertama sebesar Rp500.000.
3. Unggah bukti transfer dan simpan.
4. Tambahkan cicilan berikutnya, misalnya Rp400.000 dan Rp600.000.
5. Setelah seluruh pembayaran selesai, tekan Tandai Lunas.

### 4. Pembayaran lunas langsung

Pilih metode Lunas Langsung, masukkan nominal penuh, unggah bukti transfer, lalu simpan pembayaran.

Status tagihan akan berubah menjadi Lunas secara otomatis.

## Dokumentasi Database

Skema database tersedia pada berkas [`database/schema.sql`](database/schema.sql).

```mermaid
erDiagram
    KAMAR ||--o{ PENGHUNI : "dihuni oleh"
    PENGHUNI ||--o{ PEMBAYARAN : "memiliki tagihan"
    PEMBAYARAN ||--o{ PEMBAYARAN_DETAIL : "memiliki pembayaran"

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

## Tim Pengembang

Proyek ini dikembangkan oleh **Kelompok 5** untuk mata kuliah Pemrograman Berorientasi Objek, Universitas Syiah Kuala.

| Anggota        | NIM |
| -------------- | --- |
| Nama anggota 1 | NIM |
| Nama anggota 2 | NIM |
| Nama anggota 3 | NIM |
| Nama anggota 4 | NIM |

## Maintainer

GitHub: [@yuenothingelse](https://github.com/yuenothingelse)

## Lisensi

Lihat berkas [LICENSE](LICENSE).

---

\<p align="center">
&#x20; \<sub>Developed as an Object Oriented Programming project.\</sub>
\</p>

# JAVA-CRUD_M Rizki Abdullah

<div align="center">

# 🖥️ JAVA-CRUD (Sistem Data Siswa)

🆕 **Tugas Pemrograman Berorientasi Objek (OOP)** Aplikasi manajemen data siswa berbasis Desktop GUI menggunakan Java Swing dan database MySQL.

---

[![Java Version](https://img.shields.io/badge/Java-26--Default-orange?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![IDE](https://img.shields.io/badge/NetBeans-30-green?style=for-the-badge&logo=apache-netbeans&logoColor=white)](https://netbeans.apache.org/)

</div>

---

## 🌟 Fitur Utama
Aplikasi ini sudah mendukung fungsionalitas penuh **CRUD** (Create, Read, Update, Delete) secara *real-time*:
- 📥 **Simpan Data**: Menambahkan data siswa baru ke database MySQL.
- 📋 **Tampil Data**: Menampilkan seluruh data ke dalam komponen `JTable`.
- 🔄 **Update Data**: Mengubah informasi siswa (kecuali NIS sebagai *primary key*).
- 🗑️ **Hapus Data**: Menghapus data terpilih disertai dialog konfirmasi keamanan.
- 🧹 **Reset Form**: Mengosongkan form inputan dalam sekali klik.

---

## 🛠️ Tech Stack & Dependencies
Proyek ini dibangun menggunakan teknologi berikut:
- **Language:** Java Swing UI
- **Database:** MariaDB / MySQL Server
- **IDE:** Apache NetBeans 30
- **Driver:** `mysql-connector-java-8.0.33.jar`

---

## 📂 Struktur Database (`tutorialjava`)
Aplikasi ini terhubung dengan database MySQL bernama `tutorialjava` dan menggunakan tabel `siswa` dengan struktur sebagai berikut:

```sql
CREATE DATABASE tutorialjava;
USE tutorialjava;

CREATE TABLE siswa (
    nis VARCHAR(50) PRIMARY KEY,
    nama VARCHAR(100),
    jurusan VARCHAR(100),
    jk VARCHAR(20),
    alamat TEXT
);

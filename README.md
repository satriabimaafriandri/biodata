# 📱 CRUD Biodata Siswa (Flutter Project)

[![Flutter Version](https://img.shields.io/badge/Flutter-v3.24+-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart Version](https://img.shields.io/badge/Dart-v3.0+-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Maintainer](https://img.shields.io/badge/Maintainer-satriabimaafriandri-indigo)](https://github.com/satriabimaafriandri)

Aplikasi manajemen biodata siswa yang modern dengan antarmuka pengguna (UI) yang elegan menggunakan Flutter. Proyek ini mencakup integrasi API untuk operasi Create, Read, Update, dan Delete (CRUD). #flutterbima1

---

## ✨ Fitur Utama
* **Direktori Siswa**: Tampilan daftar siswa dengan kartu profil yang bersih dan estetik.
* **Formulir Input**: Input data siswa yang divalidasi dengan antarmuka responsif.
* **Profil Detail**: Halaman detail siswa dengan desain header berwarna indigo yang modern dan tombol aksi cepat.
* **Real-time Feedback**: Notifikasi snackbar dan indikator loading yang memberikan pengalaman pengguna lebih baik.

---

## 📸 Preview Output

| 📊 Direktori Siswa | 📝 Tambah Biodata | 👤 Profil Detail |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/27c95b6c-c9f5-4700-84c1-3965d06b5391" width="250" alt="Direktori Siswa" /> | <img src="https://github.com/user-attachments/assets/0663189d-773b-48d6-9cc3-1d0e51357630" width="250" alt="Tambah Biodata" /> | <img src="https://github.com/user-attachments/assets/2f9c4710-8636-476f-9975-f09c7304e287" width="250" alt="Profil Detail" /> |
| *Modern Card List* | *Validated Form* | *Profile Header UI* |

---

## 🚀 Teknologi yang Digunakan

* **Framework**: [Flutter](https://flutter.dev)
* **Language**: [Dart](https://dart.dev)
* **HTTP Client**: `http` package untuk koneksi API.
* **Backend**: PHP & MySQL (via `${Api.baseUrl}`)

---

## 🛠️ Instalasi & Persiapan

1.  **Clone Repository**
    ```bash
    git clone [https://github.com/satriabimaafriandri/biodata.git](https://github.com/satriabimaafriandri/biodata.git)
    cd biodata
    ```

2.  **Install Dependencies**
    ```bash
    flutter pub get
    ```

3.  **Konfigurasi API**
    Buka file `lib/models/api.dart` dan sesuaikan `baseUrl` dengan server lokal atau hosting kamu.

4.  **Jalankan Aplikasi**
    ```bash
    flutter run
    ```

---

## 📂 Struktur Folder Utama
```text
lib/
 ├── models/     # Model data & konfigurasi API
 ├── ui/         # Semua halaman (Dashboard, Form, Detail)
 └── main.dart   # Titik awal aplikasi

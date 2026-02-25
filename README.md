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
| <img width="1919" height="1079" alt="Screenshot 2026-02-25 075957" src="https://github.com/user-attachments/assets/a3dfb7f4-c6af-439e-807d-911edcf72f54" />
 |<img width="1919" height="1079" alt="Screenshot 2026-02-25 080008" src="https://github.com/user-attachments/assets/84d71150-7adc-4799-9936-90c307815169" />
 | <img width="1919" height="1079" alt="Screenshot 2026-02-25 080017" src="https://github.com/user-attachments/assets/fe012827-ff06-4c08-812a-655b6e90f994" />
 |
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

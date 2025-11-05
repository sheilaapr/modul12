# 📍 Modul 12 — Akses Lokasi dengan GPS di Flutter

Laporan implementasi akses lokasi perangkat menggunakan GPS di aplikasi Flutter. Aplikasi ini memanfaatkan paket **geolocator** dan **geocoding** untuk menampilkan lokasi pengguna dalam bentuk teks seperti kecamatan dan kota secara **real-time**.

---

## 🎯 Tujuan Praktikum
1. Mempelajari cara mengambil lokasi perangkat menggunakan GPS.
2. Menangani izin akses lokasi pada aplikasi Android.
3. Mengonversi koordinat GPS menjadi alamat (reverse geocoding).
4. Menerapkan **setState()** untuk memperbarui tampilan secara dinamis sesuai status data.
5. Membuat antarmuka interaktif berdasarkan kondisi aplikasi (awal, loading, berhasil, error).

---

## 🔧 Teknologi & Package yang Digunakan
- **Flutter SDK**
- **Geolocator** → akses koordinat GPS
- **Geocoding** → mengubah koordinat menjadi alamat

Install package:
```sh
flutter pub add geolocator
flutter pub add geocoding

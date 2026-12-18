# IKAPI Jawa Barat - Modul 12

Aplikasi Flutter untuk mengonsumsi REST API Laravel. Mode offline-first: **belum dipakai pada modul ini**.

## Menjalankan
1. Jalankan backend Laravel pada port 8000 dan pastikan alamat di `lib/config/api_config.dart` sesuai perangkat.
2. Jalankan `flutter pub get` lalu `flutter run`.
3. Emulator Android memakai `http://10.0.2.2:8000/api`; perangkat fisik memakai IP LAN komputer.

Token login disimpan di SharedPreferences agar sesi dapat dipulihkan saat aplikasi dibuka kembali.

Modul 12 mengacu pada backend Modul 11. Sampul dikirim sebagai `multipart/form-data`, dengan `_method=PATCH` untuk perubahan.

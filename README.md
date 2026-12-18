# IKAPI Jawa Barat — Modul 12 Tugas Akhir

Satu repo berisi `backend/` (Laravel 12 + Sanctum) dan `mobile/` (Flutter + Cubit). Domain penerbit–buku mengacu pada prototipe IKAPI Jabar sebagai referensi UI/UX dan domain.

## Menjalankan backend

```powershell
cd backend
Copy-Item .env.example .env
# Atur DB_DATABASE=db_ikapi_modul12 dan kredensial database
composer install
php artisan key:generate
php artisan migrate --seed
php artisan serve --host=0.0.0.0 --port=8000
```

## Menjalankan aplikasi

```powershell
cd mobile
flutter pub get
flutter run
```

Emulator Android memakai `http://10.0.2.2:8000/api`. Modul ini memulihkan token dari SharedPreferences dan menyediakan katalog, detail buku, profil penerbit, CRUD bertoken, dan unggah sampul.

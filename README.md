# Aplikasi Notifikasi Firebase Flutter

Aplikasi Flutter untuk login, menerima notifikasi FCM, dan menyimpan token perangkat ke Firestore pada `users/{uid}`. Notifikasi dikirim dari backend Flask memakai FCM HTTP v1.

## Fitur

- Login email/password
- Dashboard user dan FCM token
- Notifikasi foreground dan background
- Detail notifikasi dengan ikon promo
- Subscribe/unsubscribe topic kelas
- Token tersimpan di Firestore

## Tampilan

| Dashboard | Detail promo |
| :---: | :---: |
| <img src="docs/images/dashboard.jpeg" alt="Dashboard" width="260"> | <img src="docs/images/notification-promo.jpeg" alt="Detail notifikasi promo" width="260"> |

| Notifikasi gambar | Data Firestore |
| :---: | :---: |
| <img src="docs/images/notification-image.jpeg" alt="Notifikasi dengan gambar" width="260"> | <img src="docs/images/firestore-users.jpeg" alt="Dokumen users di Firestore" width="260"> |

## Cara Menjalankan

Flutter:

```bash
flutter pub get
flutter run
```

Backend:

```bash
cd backend
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe app.py
```

Backend butuh `service-account.json` di folder `backend/`. File itu tidak ikut di repo.

## Catatan

Token disimpan di dokumen `users/{uid}`. Pengiriman notifikasi memakai FCM HTTP v1.

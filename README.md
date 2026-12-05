# Notification API + Web Admin (Python Flask + MySQL)

Sistem ini merupakan backend RESTful API sekaligus antarmuka Web Admin berbasis **Python Flask** dan **MySQL** untuk **Materi 8 (API Fundamental)** dan **Materi 9 (Flutter + API)**. Aplikasi ini dirancang untuk menjembatani komunikasi antara administrator kampus, database relasional, layanan **Firebase Cloud Messaging (FCM)**, serta aplikasi mobile **Flutter** dalam satu ekosistem terpadu.

### Arsitektur & Alur Kerja Sistem

Satu aplikasi Flask ini melayani dua jenis client dengan mekanisme autentikasi yang berbeda sesuai perannya:

```
 Web Admin (browser) ──fetch + X-API-Key──────────┐
                                                  ▼
                                         Flask  /api/...  ──► MySQL (kampus_notif)
                                                  ▲       └─► FCM ──► HP
 Aplikasi Flutter ──http + Bearer Firebase ID token┘
```

1. **Web Admin (Browser):** Menggunakan JavaScript (`fetch`) untuk berinteraksi dengan API. Autentikasi diamankan menggunakan header `X-API-Key`. Admin dapat mengelola data mahasiswa/dosen (users), memantau perangkat terdaftar (devices), serta mengirimkan _push notification_ ke target tertentu maupun secara massal.
2. **Aplikasi Mobile (Flutter):** Menggunakan paket HTTP client dengan autentikasi berbasis `Authorization: Bearer <Firebase ID token>`. Ketika pengguna login di Flutter menggunakan Firebase Auth, token tersebut dikirim ke Flask untuk divalidasi, menyinkronkan profil ke MySQL, mendaftarkan _FCM Token_ perangkat, dan mengambil riwayat notifikasi (kotak masuk).
3. **Database & FCM:** Flask menyimpan seluruh data profil, token perangkat, riwayat notifikasi, dan status baca (_read/unread_) ke dalam database MySQL (`kampus_notif`), sekaligus meneruskan perintah pengiriman pesan ke server Firebase Cloud Messaging (FCM) agar muncul di layar HP pengguna.

---

## Struktur Proyek & Fungsi File

Berikut adalah struktur direktori proyek `notification_api/` beserta penjelasan fungsi dari masing-masing folder dan file:

```
notification_api/
├── app.py              ← titik masuk: daftar blueprint, error handler JSON
├── config.py           ← membaca .env
├── db.py               ← koneksi MySQL (PyMySQL) + query_all / query_one / execute
├── auth.py             ← @require_api_key (web admin) & @require_firebase_user (Flutter)
├── fcm.py              ← kirim ke FCM HTTP v1 (service account)
├── responses.py        ← format JSON seragam {success, message, data}
├── routes/
│   ├── admin_api.py    ← /api/users, /api/devices, /api/notifications, /api/stats
│   ├── mobile_api.py   ← /api/me/...  (profil, device, kotak masuk)
│   └── web.py          ← halaman HTML web admin
├── templates/          ← send, users, devices, history (data diambil via fetch)
├── static/api.js       ← fungsi api() untuk memanggil API dari browser
├── schema.sql          ← struktur database
├── seed.sql            ← data contoh (opsional)
├── Dockerfile, docker-compose.yml  ← alternatif menjalankan dengan Docker
└── API_Postman_Collection.json
```

### Penjelasan Detail File & Direktori

- **`app.py`**: File utama (_entry point_) aplikasi Flask. Bertugas menginisialisasi aplikasi, mendaftarkan seluruh _Blueprint_ rute (`admin_api`, `mobile_api`, `web`), mengatur CORS, serta menangani error HTTP (seperti 404 atau 500) agar selalu mengembalikan respons berformat JSON yang rapi.
- **`config.py`**: Mengelola konfigurasi aplikasi dengan memuat variabel lingkungan (_environment variables_) dari file `.env` (seperti kredensial host/user/password database, port, dan `ADMIN_API_KEY`).
- **`db.py`**: Lapisan abstraksi akses database menggunakan library `PyMySQL`. Menyediakan fungsi pembantu (_helper_) seperti `query_all()`, `query_one()`, dan `execute()` untuk mengeksekusi perintah SQL dengan aman dan mencegah _SQL Injection_.
- **`auth.py`**: Modul keamanan yang berisi _decorator_ autentikasi:
  - `@require_api_key`: Memverifikasi kunci API pada header `X-API-Key` untuk melindungi endpoint khusus Web Admin.
  - `@require_firebase_user`: Memverifikasi keaslian `Firebase ID Token` dari aplikasi Flutter menggunakan Firebase Admin SDK.
- **`fcm.py`**: Modul integrasi dengan **Firebase Cloud Messaging (FCM) HTTP v1 API**. Menggunakan kredensial dari `service-account.json` untuk mengirimkan _push notification_ ke satu token perangkat, banyak perangkat, maupun topik tertentu.
- **`responses.py`**: Standarisasi format respons JSON API agar konsisten di seluruh endpoint dengan struktur `{ "success": true/false, "message": "...", "data": ... }`.
- **Direktori `routes/`**:
  - `admin_api.py`: Menyediakan endpoint REST API khusus admin untuk operasi CRUD user (`/api/users`), manajemen perangkat (`/api/devices`), pengiriman serta riwayat notifikasi (`/api/notifications`), dan statistik dashboard (`/api/stats`).
  - `mobile_api.py`: Menyediakan endpoint REST API khusus aplikasi Flutter (`/api/me/...`) untuk proses login/sinkronisasi profil, registrasi/hapus FCM token perangkat, melihat kotak masuk notifikasi, serta menandai notifikasi telah dibaca.
  - `web.py`: Mengatur _routing_ untuk merender halaman antarmuka HTML Web Admin.
- **Direktori `templates/`**: Berisi file template HTML (`send.html`, `users.html`, `devices.html`, `history.html`) untuk tampilan Web Admin. Halaman-halaman ini bersifat dinamis karena datanya diambil secara asinkron melalui API.
- **Direktori `static/api.js`**: Skrip JavaScript sisi klien yang membungkus fungsi `fetch()` menjadi fungsi `api()` agar otomatis menyisipkan header `X-API-Key` saat Web Admin memanggil endpoint backend.
- **`schema.sql` & `seed.sql`**: File SQL untuk membangun skema tabel database `kampus_notif` (`users`, `devices`, `notifications`, `notification_recipients`) beserta data dummy awal (`seed.sql`) untuk keperluan pengujian.
- **`Dockerfile` & `docker-compose.yml`**: Konfigurasi kontainerisasi untuk menjalankan layanan MySQL dan Flask secara otomatis menggunakan Docker tanpa perlu instalasi manual.
- **`API_Postman_Collection.json`**: File koleksi request API siap pakai yang dapat diimpor ke aplikasi Postman untuk menguji seluruh endpoint backend.

---

## Menjalankan (Menggunakan Server Lokal Laragon)

1. **MySQL**: buka Laragon → _Start All_. Import `schema.sql`, lalu `seed.sql` (opsional),
   lewat HeidiSQL/phpMyAdmin, atau:
   ```bash
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```
2. **Konfigurasi**: salin `.env.example` menjadi `.env`, lalu isi `ADMIN_API_KEY`.
3. **Service account**: memakai `../notification_sender/service-account.json` (materi 7) secara otomatis,
   atau taruh `service-account.json` di folder ini.
4. **Install & jalankan**:
   ```bash
   cd notification_api
   python -m venv venv
   venv\Scripts\activate          # Windows  (Linux/macOS: source venv/bin/activate)
   pip install -r requirements.txt
   python app.py
   ```
5. Buka http://localhost:5000, isi **API Key** di kanan atas, lalu klik **Simpan**.

Saat start, terminal mencetak alamat untuk emulator (`10.0.2.2`) dan untuk HP fisik (IP WiFi laptop).

---

## Alternatif: Docker Compose (tanpa Laragon & venv)

Cukup **Docker Desktop**. MySQL, API, dan web admin berjalan dalam container.

```bash
cd notification_api
copy .env.example .env          # Linux/macOS: cp .env.example .env  → isi ADMIN_API_KEY
docker compose up --build       # Ctrl+C untuk berhenti
```

| Service | Isi                                                                           | Dari laptop                                                                       |
| ------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `db`    | MySQL 8.4. `schema.sql` + `seed.sql` di-import **otomatis** saat pertama kali | `127.0.0.1:3307`, user `root`, password `MYSQL_ROOT_PASSWORD` (default `rahasia`) |
| `api`   | Flask `app.py` (API + web admin)                                              | http://localhost:5000, emulator `http://10.0.2.2:5000/api`                        |

- Folder ini di-mount ke container, jadi perubahan file `.py`/`html`/`js` langsung terpakai (Flask auto-restart).
- `service-account.json` diberikan sebagai _Docker secret_ (default `../notification_sender/service-account.json`, ubah lewat `SERVICE_ACCOUNT_PATH`), jadi tidak ikut masuk image. `.env` juga tidak ikut masuk image.
- Port 3307 dipakai agar tidak bentrok dengan MySQL Laragon. Matikan `python app.py` lokal dulu karena sama-sama memakai port 5000.

| Perintah                                                     | Fungsi                                                                                   |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `docker compose up -d --build`                               | Jalankan di background                                                                   |
| `docker compose logs -f api`                                 | Lihat log Flask                                                                          |
| `docker compose down`                                        | Hentikan (data MySQL tetap ada)                                                          |
| `docker compose down -v`                                     | Hentikan + **hapus data**. Saat `up` berikutnya, `schema.sql`/`seed.sql` di-import ulang |
| `docker compose exec db mysql -uroot -prahasia kampus_notif` | Masuk ke console MySQL                                                                   |

---

## Endpoint

| Untuk     | Header                                      | Endpoint                                                                                                                                                                             |
| --------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Umum      | –                                           | `GET /api/health`                                                                                                                                                                    |
| Web admin | `X-API-Key`                                 | `GET /api/stats`, `GET/PUT/DELETE /api/users[/<id>]`, `GET /api/prodi`, `GET/DELETE /api/devices[/<id>]`, `GET/POST /api/notifications`, `GET /api/notifications/<id>`               |
| Aplikasi  | `Authorization: Bearer <Firebase ID token>` | `POST /api/me/login`, `GET/PUT /api/me`, `POST/DELETE /api/me/devices`, `GET /api/me/notifications`, `PATCH /api/me/notifications/<id>/read`, `PATCH /api/me/notifications/read-all` |

Rincian tiap endpoint ada di docstring `routes/admin_api.py` dan `routes/mobile_api.py`,
dan contoh request ada di `API_Postman_Collection.json`.

> ⚠️ `.env` dan `service-account.json` berisi rahasia. Keduanya sudah ada di `.gitignore`, jadi jangan dibagikan.

---

## Penjelasan File `Latihan API.postman_collection.json`

File `Latihan API.postman_collection.json` merupakan koleksi latihan dasar penggunaan **REST API** menggunakan Postman sebelum menguji API lokal. File ini menggunakan layanan publik dummy (`https://jsonplaceholder.typicode.com/posts`) untuk mempraktikkan 6 operasi fundamental HTTP (_CRUD & Query_):

1. **Daftar Data (`GET /posts`)**: Mengambil seluruh daftar data postingan yang tersedia di server.
2. **Satu Data (`GET /posts/30`)**: Mengambil detail satu data spesifik berdasarkan parameter ID (`30`).
3. **Filter Data (`GET /posts?userId=5`)**: Mengambil data dengan kriteria penyaringan tertentu menggunakan _Query Parameter_ (`userId=5`).
4. **Create Data (`POST /posts`)**: Mengirimkan data baru ke server dalam format JSON melalui _Request Body_ (`title`, `body`, `userId`).
5. **Meletakkan Data (`PUT /posts/31`)**: Memperbarui/mengganti keseluruhan isi data yang sudah ada pada ID spesifik (`31`) menggunakan payload JSON.
6. **Hapus Data (`DELETE /posts/4`)**: Menghapus data spesifik berdasarkan ID (`4`) dari server.

---

## Hasil Uji Coba (Dokumentasi Screenshot)

Bagian ini digunakan untuk mendokumentasikan hasil pengujian sistem menggunakan server lokal (**Laragon**).

### 1. Tahap Setup Lokal Server (Laragon & Flask)

- **Menjalankan Service Apache & MySQL di Laragon:**
  _(Letakkan screenshot jendela Laragon dalam kondisi Start All aktif di bawah ini)_
  ![Setup Laragon](images/setup_laragon.png)

- **Import Database `kampus_notif` (`schema.sql`):**
  _(Letakkan screenshot HeidiSQL / phpMyAdmin yang menampilkan struktur tabel `users`, `devices`, `notifications`, dan `notification_recipients` berhasil dibuat)_
  ![Import Database](images/setup_database.png)

- **Menjalankan Server Flask (`python app.py`) & Akses Web Admin:**
  _(Letakkan screenshot terminal saat Flask berjalan serta tampilan halaman awal Web Admin setelah memasukkan `ADMIN_API_KEY`)_
  ![Menjalankan Flask](images/setup_flask_webadmin.png)

---

### 2. Hasil Uji Coba Pengiriman Notifikasi & Data Database (`kampus_notif`)

- **Penambahan Data User (Tabel `users`):**
  _(Letakkan screenshot hasil pengujian penambahan data user baru baik melalui endpoint `/api/me/login` maupun tampilan tabel `users` di Web Admin / HeidiSQL)_
  ![Data User](images/hasil_data_user.png)

- **Penambahan & Registrasi Data Device (Tabel `devices`):**
  _(Letakkan screenshot token FCM perangkat yang berhasil tersimpan pada tabel `devices` di Web Admin / HeidiSQL)_
  ![Data Device](images/hasil_data_device.png)

- **Pengiriman Notifikasi ke Device (Web Admin & Perangkat Target):**
  _(Letakkan screenshot form pengiriman notifikasi di Web Admin, riwayat pada tabel `notifications` / `notification_recipients`, serta tampilan notifikasi yang masuk ke layar HP/Emulator)_
  ![Pengiriman Notifikasi](images/hasil_kirim_notifikasi.png)

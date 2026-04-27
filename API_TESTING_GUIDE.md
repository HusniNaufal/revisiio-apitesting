# Panduan Pengujian API Revisi.io (Untuk Postman / Thunder Client)

Dokumen ini berisi panduan lengkap untuk melakukan pengujian Endpoint API dari aplikasi Revisi.io. Seluruh *endpoint* telah diselaraskan dengan proses pada **DFD Level 1** untuk memenuhi kebutuhan tugas/laporan.

---

## 🌐 Base URL (Alamat Utama)
Karena aplikasi sudah di-*deploy* secara *online*, kamu bisa menggunakan URL produksi (bukan localhost lagi) agar pengujian lebih nyata!

**Gunakan URL ini di Postman:**
👉 `https://revisiio.vercel.app`

*(Catatan: Jika sewaktu-waktu ingin menguji secara offline/lokal, ganti URL di atas menjadi `http://localhost:3000`)*

---

## 🛠️ Daftar Endpoint Berdasarkan DFD Level 1

### P1.0 - Auth & User Management
Endpoint ini digunakan untuk memvalidasi data *login* pengguna ke dalam sistem.

*   **Metode:** `POST`
*   **URL:** `https://revisiio.vercel.app/api/auth`
*   **Body (raw JSON):**
    ```json
    {
      "username": "admin",
      "password": "admin123"
    },
    ```
    *Akun content-creator*
    ```json
    {
      "username": "akmal",
      "password": "akmal123"
    },
    ```
    *Akun client*
    ```json
    {
      "username": "husni",
      "password": "husni123"
    }
    ```
    *(Silakan sesuaikan dengan kombinasi akun yang valid di databasemu. Jika benar, akan muncul respon "Login berhasil")*

---

### P2.0 - Manajemen Konten & Versi
Endpoint ini melayani fungsi penarikan data (*fetch*) dan pembuatan *project* / penugasan konten baru.

*   **Metode:** `GET`
*   **URL:** `https://revisiio.vercel.app/api/contents`
*   **Body:** *(Kosongkan)*
*   **Aksi:** Langsung klik **Send**. Ini akan mengembalikan seluruh daftar konten yang ada di *database* dengan respon 200 OK.

---

### P3.0 - Review & Feedback
Endpoint ini mewakili proses pemberian umpan balik (komentar/revisi) dari *Client/Reviewer* terhadap suatu versi konten.

*   **Metode:** `POST`
*   **URL:** `https://revisiio.vercel.app/api/feedbacks`
*   **Body (raw JSON):**
    ```json
    {
      "version_id": "MASUKKAN-UUID-VERSI-DISINI",
      "user_name": "Pak Dosen",
      "text": "Tolong revisi di bagian tipografinya ya, kurang terbaca."
    }
    ```
    *(Kamu bisa mengisi `version_id` secara acak jika hanya untuk memicu error, atau salin UUID asli dari tabel `project_versions` mu di Supabase untuk hasil simulasi sukses 201 Created)*

---

### P4.0 - Workflow & Status Update
Endpoint ini berfungsi untuk memicu perpindahan fase konten (misal: dari *Review* menjadi *Approved*).

*   **Metode:** `PATCH`
*   **URL:** `https://revisiio.vercel.app/api/workflows`
*   **Body (raw JSON):**
    ```json
    {
      "project_id": "MASUKKAN-UUID-PROJECT-DISINI",
      "new_status": "Approved"
    }
    ```

---

### P5.0 - Notification & Reminder
Endpoint cerdas yang men-*generate* daftar peringatan *deadline* secara otomatis tanpa perlu di-*trigger* manual.

*   **Metode:** `GET`
*   **URL:** `https://revisiio.vercel.app/api/notifications`
*   **Body:** *(Kosongkan)*
*   **Aksi:** Langsung klik **Send**. Sistem akan melakukan pengecekan ke tabel konten dan mendeteksi mana saja tugas yang sudah melewati *deadline* waktu hari ini, membalas dengan status "URGENT" atau "REMINDER".

---

## 📸 Panduan Dokumentasi Untuk Laporan
1. Buka aplikasi **Postman** (Atau Thunder Client di VS Code).
2. Lakukan ke-5 *request* di atas satu per satu.
3. Ambil *Screenshot* yang menampilkan **Jendela Body Request** sekaligus **Jendela Hasil (Response) JSON** di bagian bawah.
4. Lampirkan di Word/PDF dengan caption *"Gambar X: Pengujian API untuk Proses Y"*.

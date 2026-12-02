# Postspace Frontend

Aplikasi web untuk membuat dan mengelola post secara sederhana. Frontend ini dibangun dengan React dan terhubung ke REST API CodeIgniter 4 melalui autentikasi JWT.

## Fitur

- Registrasi dan login pengguna
- Menyimpan token autentikasi secara lokal
- Menampilkan daftar post
- Mencari post berdasarkan judul atau isi
- Membuat post baru
- Mengubah post
- Menghapus post dengan konfirmasi
- Antarmuka responsif dengan dark UI

## Teknologi

- React 19
- Vite
- Tailwind CSS v4
- Axios
- Zustand
- CodeIgniter 4 REST API

## Preview

Aplikasi tersedia di:

https://my-react-app-jeandra.vercel.app

![App Preview](./public/assets/1.png)

## Menjalankan secara lokal

### Persyaratan

- Node.js
- Backend CodeIgniter 4 berjalan di lokal atau server yang dapat diakses

### Instalasi

```powershell
npm ci
```

Buat file `.env` jika aplikasi menggunakan konfigurasi environment, lalu atur URL API sesuai backend. Jalankan server pengembangan:

```powershell
npm run dev
```

Aplikasi biasanya tersedia di `http://localhost:5173`.

## Build dan pemeriksaan

```powershell
npm run lint
npm run build
npm run preview
```

## Integrasi backend

Frontend menggunakan API CodeIgniter 4 untuk autentikasi dan operasi CRUD post. Pastikan backend telah berjalan dan CORS mengizinkan origin frontend.

Backend terkait:

https://github.com/jeandra/my-ci4-api

## Struktur utama

```text
src/
  components/       # Komponen UI
  store/            # Zustand store untuk autentikasi
  App.jsx           # Halaman dashboard dan operasi post
  api.js            # Konfigurasi request API
public/             # Asset statis
```

## Lisensi

Proyek ini menggunakan lisensi MIT jika tercantum pada repository terkait.

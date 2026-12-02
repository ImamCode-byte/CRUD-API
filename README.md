# Catatan Praktikum: CRUD Terintegrasi API

Aplikasi web sederhana untuk mengelola catatan (tambah, lihat, ubah, hapus). Semua operasi data berjalan lewat REST API publik [JSONPlaceholder](https://jsonplaceholder.typicode.com).

Dibuat dengan HTML, CSS, dan JavaScript murni (tanpa framework dan tanpa instalasi).

## Fitur

- Menampilkan daftar catatan dari API
- Menambah catatan baru
- Mengedit catatan
- Menghapus catatan (dengan konfirmasi)
- Mencari catatan berdasarkan judul atau isi
- Pesan status saat memuat, berhasil, atau gagal

## Endpoint API yang dipakai

| Operasi | Method | Endpoint |
| --- | --- | --- |
| Read (daftar) | GET | `/posts?_limit=12` |
| Create | POST | `/posts` |
| Update | PUT | `/posts/{id}` |
| Delete | DELETE | `/posts/{id}` |

Base URL: `https://jsonplaceholder.typicode.com`

## Cara menjalankan

1. Download atau clone repo ini.
2. Buka file `index.html` di browser (butuh koneksi internet untuk memanggil API).

Alternatif lewat server lokal:

```powershell
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Struktur file

```
.
├── index.html   # struktur halaman
├── style.css    # tampilan
├── script.js    # logika CRUD dan pemanggilan API
└── README.md
```

## Catatan

JSONPlaceholder adalah API tiruan: request POST, PUT, dan DELETE dibalas sukses, tetapi data di server tidak benar-benar berubah. Karena itu:

- Data awal diambil lewat GET ke API (id dan struktur data), lalu judul dan isinya diganti dengan 10 catatan harian santri yang ditulis di `script.js` (`SANTRI_NOTES`), karena data bawaan JSONPlaceholder berupa teks Latin acak.
- Hasil tambah, edit, dan hapus disimpan di `localStorage` browser sehingga tetap ada setelah halaman di-refresh.
- Catatan baru diberi id lokal mulai dari 101 dan ditandai "baru".
- Edit dan hapus pada catatan baru hanya diterapkan di tampilan (server tidak mengenal id tersebut).
- Tombol "Reset data" menghapus data lokal dan mengambil ulang data awal dari API.
- Karena memakai `localStorage`, data hanya tersimpan di browser dan perangkat yang sama. Untuk penyimpanan permanen lintas perangkat, perlu backend sungguhan seperti Supabase atau Firebase.

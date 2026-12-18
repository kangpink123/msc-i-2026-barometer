# Barometer Pramuka MSC I 2026

Situs statis untuk melihat barometer nilai, memasukkan nilai lomba, mencatat adab, dan membuat piagam.

## Halaman

- `index.html` — barometer dan rincian nilai.
- `lomba.html` — formulir penilaian lomba.
- `juri.html` — pencatatan indikator adab.
- `piagam.html` — pembuat piagam yang bisa dicetak atau disimpan sebagai PDF.

Data nilai dan fitur juri terhubung ke Google Sheets dan Apps Script yang dikonfigurasi di berkas HTML. Fitur tersebut memerlukan koneksi internet.

## Menjalankan secara lokal

Jalankan server statis dari folder ini, misalnya:

```sh
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

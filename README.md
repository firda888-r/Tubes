# DBMS Swiper Jangan Mencuri

Program DBMS (Database Management System) sederhana berbasis terminal yang ditulis dengan bahasa C. Program ini mengelola data kasus korupsi dan para pelakunya, yang disimpan dalam file teks dan dihubungkan melalui *foreign key*.

Dibuat sebagai Tugas Masa Depan (Tubes) mata kuliah **Dasar-dasar Pemrograman**.

## Janji
Saya Firda Ridzki Utami dengan nim 2401626 mengerjakan Tugas Besar Struktur Data untuk keberkahannya maka saya tidak melakukan kecurangan seperti yang telah di spesifikasikan. Aaminn

## Fitur

- **Animasi pembuka** saat program dijalankan
- **Mesin kata** untuk memecah masukan perintah dari pengguna menjadi kata per kata
- **Read**: membaca data dari file teks ke dalam array struct
- **Insert**: menambah data pelaku atau kasus baru
- **Update**: mengubah data pelaku atau kasus berdasarkan ID
- **Show**: menampilkan data dalam bentuk tabel
- **Join**: menggabungkan data pelaku dan kasus berdasarkan *foreign key*
- **Write**: menyimpan perubahan kembali ke file

## Struktur Data

| Tabel | File | Kolom |
|---|---|---|
| Pelaku | `PelakuComplete.txt` | ID, Nama, Foreign Key (ID kasus), Kerugian |
| Kasus | `DataKasus.txt` | ID Kasus, Nama Kasus, Tahun, Sanksi |

Kolom `Foreign Key` pada tabel Pelaku merujuk ke `ID Kasus` pada tabel Kasus. Setiap file diakhiri penanda `####`.

## Struktur Folder

```
.
├── TMDmain.c            # program utama
├── TMDmesin.c           # implementasi mesin kata dan operasi data
├── header.h             # deklarasi struct dan prosedur
├── PelakuComplete.txt   # data pelaku
├── DataKasus.txt        # data kasus
└── run.exe              # hasil kompilasi
```

## Cara Menjalankan

Pastikan GCC sudah terpasang, lalu jalankan di terminal:

```bash
gcc TMDmain.c TMDmesin.c -o run
./run
```

Di Windows, jalankan dengan `run.exe`.

## Teknologi

- Bahasa C
- Struct dan array
- File handling (`fopen`, `fscanf`, `fprintf`)


# Sistem Parkir Mall

Program Dart sederhana untuk mensimulasikan kendaraan masuk dan keluar dari area parkir mall. Program ini berjalan di terminal dan menampilkan aktivitas melalui log POS.

**Tugas:** Tugas Rutin 4 - Sistem Parkir
**Nama:** Ananda Syafika
**NIM:** 4241250006

## Fitur

- Mendukung kendaraan motor, mobil, dan SUV dengan tarif per jam yang berbeda.
- Menerapkan kapasitas parkir dan menolak kendaraan saat parkiran penuh.
- Mencegah plat nomor yang sama masuk lebih dari sekali.
- Menghitung biaya parkir dengan minimum satu jam.
- Memberikan diskon member 20% untuk SUV member.
- Menampilkan log masuk dan keluar melalui broadcast stream.
- Mencatat pendapatan, slot kosong, jumlah kendaraan masuk, objek yang dibuat, dan kendaraan keluar per jenis.
- Menangani kondisi parkir penuh dan kendaraan yang tidak ditemukan.

## Tarif parkir

| Jenis kendaraan | Tarif per jam |
| --- | ---: |
| Motor | Rp3.000 |
| Mobil | Rp6.000 |
| SUV | Rp8.000 |
| SUV member | Diskon 20% dari tarif SUV |

## Menjalankan program

Pastikan [Dart SDK](https://dart.dev/get-dart) sudah terpasang, lalu jalankan dari root repository:

```bash
dart run parkir_mall.dart
```

Program menggunakan data contoh yang sudah ditentukan di fungsi `main`, termasuk simulasi parkiran penuh dan kendaraan yang tidak ditemukan.

## Contoh hasil

```text
[POS] MASUK  Motor BK 111 A (sisa 3)
[POS] MASUK  Mobil BK 222 B (sisa 2)
[POS] MASUK  SUV (member) BK 333 C (sisa 1)
[POS] MASUK  Motor BK 444 D (sisa 0)
Ditolak: Parkiran penuh (kapasitas 4)
[POS] KELUAR Motor BK 111 A bayar Rp6000 (2 jam)
[POS] KELUAR Mobil BK 222 B bayar Rp24000 (4 jam)
[POS] KELUAR SUV (member) BK 333 C bayar Rp19200 (3 jam)
Gagal: Kendaraan BK 999 Z tidak ditemukan

Pendapatan      : Rp49200
Slot kosong     : 3
Kendaraan masuk : 4
Objek dibuat    : 5
  Motor: 1 kendaraan keluar
  Mobil: 1 kendaraan keluar
  SUV: 1 kendaraan keluar
```

## Struktur kode

Semua implementasi berada di [`parkir_mall.dart`](parkir_mall.dart), termasuk model kendaraan, tarif dan diskon, pengecualian, pengelolaan parkiran, serta simulasi pada fungsi `main`.

> Proyek ini merupakan program terminal Dart, bukan aplikasi Flutter dengan halaman atau tata letak responsif.

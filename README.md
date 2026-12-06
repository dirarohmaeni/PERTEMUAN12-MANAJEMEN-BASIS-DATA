# Praktikum Manajemen Basis Data — Pertemuan 12 (`akademik_p10`)

Repositori ini berisi skrip SQL dan dokumentasi praktikum **Pertemuan 12: Manipulasi Data Lanjutan dan Rekap KRS** pada database **`akademik_p10`** menggunakan **MariaDB (XAMPP)** dan **phpMyAdmin**.

## Tautan Video Demonstrasi (Google Drive)
- **Video Praktikum Pertemuan 12 (9:16):** [Tonton Video di Google Drive](https://drive.google.com/file/d/ISI_ID_FILE_VIDEO_KAMU/view?usp=sharing)
  > *Catatan akses: Pastikan pengaturan berbagi di Google Drive disetel ke **Siapa saja yang memiliki link (Anyone with the link) — Pelihat (Viewer)**.*

## Struktur Repositori

- `sql/pertemuan12_akademik_p10.sql` — Skrip SQL lengkap Pertemuan 12 (persiapan data `P12%`, filter/pengurutan, transaksi InnoDB `COMMIT` & `ROLLBACK`, serta laporan agregasi KRS).
- `diagram/` — File diagram relasi database `akademik_p10` (`.drawio` dari `diagrams.net`) sebagai acuan struktur tabel `mahasiswa`, `mata_kuliah`, dan `krs`.
- `README.md` — Dokumentasi ringkas alur praktikum dan hasil rekap KRS.

## Materi yang Dipraktikkan (Pertemuan 12)

1. **Persiapan Data Latihan (`P12%`)**
   - Menambahkan data mahasiswa (`P1201` Andi Putra, `P1202` Siti Aminah, `P1203` Budi Santoso), mata kuliah (`P12BD` Basis Data, `P12PW` Pemrograman Web), dan data awal KRS periode `2026-Ganjil`.
2. **Seleksi, Penyaringan, dan Pengurutan Data**
   - Filter tepat sasaran menggunakan `WHERE` dan `AND`.
   - Pencarian pola menggunakan `LIKE 'P12%'` dan pengurutan menaik menggunakan `ORDER BY nama_mahasiswa ASC`.
   - Pemeriksaan nilai yang belum terisi menggunakan `IS NULL`.
3. **Manipulasi Data & Transaksi InnoDB (`COMMIT` & `ROLLBACK`)**
   - Mengubah nilai KRS `P12BD` milik `P1201` menjadi `'A'` dan menyimpannya secara permanen menggunakan `START TRANSACTION` $\rightarrow$ `UPDATE` $\rightarrow$ `COMMIT`.
   - Menguji pembatalan perubahan sementara pada `UPDATE` maupun `DELETE` menggunakan `ROLLBACK` sehingga data tetap aman.
4. **Laporan `JOIN`, `LEFT JOIN`, dan Rekap Agregasi KRS**
   - Menampilkan laporan KRS menggunakan `JOIN` dan memastikan mahasiswa tanpa KRS (`P1203`) tetap muncul menggunakan `LEFT JOIN`.
   - Menghitung rekap jumlah KRS, nilai terisi, jumlah mata kuliah, total SKS (`COALESCE(SUM(mk.sks), 0)`), dan penyaringan kelompok hasil agregasi dengan `HAVING COUNT(*) >= 2`.

## Hasil Rekap Akhir (`2026-Ganjil`, Kode `P12%`)

| NIM | Nama Mahasiswa | Jumlah MK | Total SKS | Status Nilai |
| :--- | :--- | :---: | :---: | :--- |
| `P1201` | Andi Putra | 2 | 6 | `P12BD` = `A`, `P12PW` = `NULL` |
| `P1202` | Siti Aminah | 1 | 3 | `P12BD` = `NULL` |
| `P1203` | Budi Santoso | 0 | 0 | Belum mengambil KRS |

## Cara Menjalankan Skrip di MariaDB CMD (XAMPP)

1. Jalankan layanan **MySQL** di **XAMPP Control Panel**.
2. Buka **CMD** dan masuk ke direktori `bin` MariaDB:
   ```cmd
   cd /d C:\xampp\mysql\bin
   mysql -u root

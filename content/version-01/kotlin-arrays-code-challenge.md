---
date: 2026-12-29T13:07:00+07:00
title: "Kotlin Arrays Code Challenge"
group: "Kotlin"
sorts: 2
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Comprehensive documentation regarding the usage, attributes, technical specifications, and implementation examples of Arrays in the Kotlin programming language."
---

## General

**Array** dalam bahasa pemrograman Kotlin adalah struktur data yang digunakan untuk menyimpan sekumpulan nilai dengan tipe data yang sama atau campuran di dalam satu variabel tunggal. Alih-alih mendeklarasikan banyak variabel terpisah untuk setiap data, array memungkinkan pengelompokan data secara terurut berdasarkan indeks.

Pada Kotlin, array direpresentasikan oleh kelas `Array<T>` dan bersifat *fixed-size* (ukuran tetap setelah dibuat), namun elemen di dalamnya bersifat *mutable* (nilainya dapat diubah). Indeks pada array Kotlin selalu dimulai dari angka `0` untuk elemen pertama hingga `n - 1` untuk elemen terakhir.

## Attribute

Berikut adalah properti dan fungsi atribut utama yang melekat pada objek `Array` di Kotlin:

- **`size`**: Mengembalikan jumlah total elemen yang tersimpan di dalam array dalam bentuk nilai `Int`.
- **`indices`**: Mengembalikan rentang indeks yang valid pada array (dari `0` hingga `size - 1`).
- **`lastIndex`**: Mengembalikan nilai indeks terakhir dari array (`size - 1`).
- **`get(index)` / `[index]`**: Mengambil nilai elemen pada posisi indeks tertentu.
- **`set(index, value)` / `[index] = value`**: Mengubah atau menetapkan nilai baru pada posisi indeks tertentu.

## Security and Privacy

- **Bounds Checking (Pencegahan Buffer Overflow)**: Kotlin secara otomatis melakukan pemeriksaan batas indeks pada saat *runtime*. Jika kode mencoba mengakses indeks di luar rentang yang valid, sistem akan langsung melempar pengecualian `ArrayIndexOutOfBoundsException`, sehingga mencegah kerentanan *buffer overflow* yang sering terjadi pada bahasa tingkat rendah.
- **Type Safety**: Deklarasi array dengan tipe spesifik mencegah injeksi tipe data yang tidak sesuai ke dalam alokasi memori array.
- **Manajemen Memori & Privasi Data**: Data yang disimpan dalam array berada di memori *heap* JVM selama siklus hidup objek berlangsung. Untuk data sensitif (seperti kata sandi atau token), disarankan untuk menimpa isi `CharArray` dengan karakter kosong setelah digunakan agar tidak tertinggal di memori sebelum proses *Garbage Collection*.

## Technical Summary

Secara internal di atas Java Virtual Machine (JVM), kelas `Array<T>` di Kotlin dikompilasi menjadi array Java standar (`T[]`). Untuk menghindari pembungkusan objek (*boxing overhead*) pada tipe data primitif yang dapat memperlambat performa, Kotlin menyediakan kelas array primitif khusus seperti `IntArray`, `DoubleArray`, `BooleanArray`, dan `CharArray` yang dikompilasi langsung menjadi array primitif JVM (`int[]`, `double[]`, dll.).

## Spesifications

- **Bahasa Pemrograman**: Kotlin (versi 1.3 hingga 2.0+)
- **Paket Standar**: `kotlin` (otomatis diimpor tanpa deklarasi `import` manual)
- **Alokasi Memori**: Kontigu (*contiguous memory*) pada *Heap* JVM
- **Kompleksitas Waktu Akses (Read/Write)**: $O(1)$ (*Constant Time*) berdasarkan indeks
- **Kompleksitas Waktu Pencarian (Search)**: $O(n)$ (*Linear Time*) untuk array yang tidak terurut
- **Mutabilitas Ukuran**: Statis / Tetap (*Fixed-size*)

## Compability

Tabel berikut menjelaskan kompatibilitas implementasi Kotlin Array di berbagai platform dan teknologi target:

| Platform / Teknologi | Tipe Representasi Kompilasi | Dukungan Array Primitif | Keterangan Kompatibilitas |
| :--- | :--- | :--- | :--- |
| **Kotlin/JVM (Java 8+)** | Java Array (`Object[]` / `int[]`) | Penuh (`IntArray`, dll.) | Sepenuhnya interoperabel dengan kode dan pustaka Java standar. |
| **Android SDK** | Dalvik / ART Bytecode Array | Penuh | Didukung secara *native* di seluruh versi Android API. |
| **Kotlin/JS** | JavaScript `Array` / `TypedArray` | Penuh (`Int32Array`, dll.) | Array primitif dipetakan ke *TypedArray* JavaScript untuk performa optimal. |
| **Kotlin/Native** | Native Memory Buffer | Penuh | Dikelola langsung oleh pengelola memori *runtime* Kotlin/Native (iOS, Linux, Windows). |

## Reference

- JetBrains. (2024). *Arrays – Kotlin programming language documentation*. Kotlin Docs. https://kotlinlang.org
- Refsnes Data. (2024). *Kotlin arrays*. W3Schools. https://w3schools.com

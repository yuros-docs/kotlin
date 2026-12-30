---
date: 2026-12-28T09:00:00+07:00
title: "Kotlin Special Characters"
group: "Kotlin"
sorts: 37
terms: "programming"
owner: Syifa Nayla Putri
description: "Dokumentasi karakter khusus dan raw string pada Kotlin"
---

## General

*String* di Kotlin ditulis di antara tanda kutip ganda. Jika teksnya juga memuat tanda kutip ganda, Kotlin akan menganggap *string* selesai terlalu cepat sehingga terjadi error. Solusinya adalah *escape character*, yaitu garis miring terbalik (`\`) yang diikuti karakter tertentu. Untuk teks banyak baris, tersedia *raw string* yang diapit tiga tanda kutip (`"""`).

## Attribute

| Atribut | Fungsi |
|---|---|
| `\"` | Menampilkan tanda kutip ganda |
| `\n` | Membuat baris baru |
| `\t` | Memberi jarak tab |
| `\\` | Menampilkan satu garis miring terbalik |
| `\$` | Menampilkan tanda dolar sebagai teks biasa |
| `""" """` | *Raw string* untuk teks banyak baris |
| `trimIndent()` | Membuang indentasi bersama serta baris kosong pertama dan terakhir |

## Example

### code snippet 1

Menampilkan tanda kutip.

```kotlin
fun main() {
    val teks = "Buku \"Laskar Pelangi\" tersedia."
    println(teks)
}
```

Output:

```text
Buku "Laskar Pelangi" tersedia.
```

### code snippet 2

Membuat baris baru.

```kotlin
fun main() {
    println("Perpustakaan\nKampus")
}
```

Output:

```text
Perpustakaan
Kampus
```

### code snippet 3

Merapikan kolom dengan tab.

```kotlin
fun main() {
    println("Kode\tJudul")
    println("A01\tKamus")
}
```

Output:

```text
Kode	Judul
A01	    Kamus
```

### code snippet 4

Menampilkan garis miring terbalik dan tanda dolar.

```kotlin
fun main() {
    val nama = "Syifa"
    println("Folder: D:\\Tugas")
    println("Halo, $nama")
    println("Halo, \$nama")
}
```

Output:

```text
Folder: D:\Tugas
Halo, Syifa
Halo, $nama
```

### code snippet 5

Menulis teks banyak baris dengan *raw string*.

```kotlin
fun main() {
    val pesan = """
        Petugas berkata "Selamat datang".
        Silakan isi daftar hadir.
    """.trimIndent()
    println(pesan)
}
```

Output:

```text
Petugas berkata "Selamat datang".
Silakan isi daftar hadir.
```

## Security and Privacy

- *Escape character* hanya mengatur penulisan teks, bukan pengaman data.
- Jangan menyusun perintah SQL dengan menggabungkan input pengguna ke dalam *string*; gunakan *prepared statement*.
- Jangan menyimpan kata sandi atau *API key* di dalam *string* pada kode.

## Technical Summary

- *Escape character* ditulis di dalam *string* biasa dan diproses menjadi karakter yang dimaksud.
- Di dalam *raw string*, *escape character* seperti `\n` tidak diproses.
- Tanda `$` pada *raw string* tetap berfungsi untuk menyisipkan variabel.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Tipe data | `String` |
| Ekstensi file | `.kt` |
| Pembatas *string* biasa | `"..."` |
| Pembatas *raw string* | `"""..."""` |

## Compatibility

| Teknologi | Perbandingan dengan Kotlin |
|---|---|
| Java | `\"`, `\n`, `\t`, dan `\\` sama. Java 15 ke atas memiliki *text block*, tetapi *escape* di dalamnya tetap diproses |
| JavaScript | *Escape* dasar serupa. Penyisipan variabel memakai *template literal* `${nama}` dengan tanda *backtick* |
| Python | *Escape* dasar serupa. Teks banyak baris memakai tiga tanda kutip |

## Reference

- W3Schools. (n.d.). *Kotlin special characters*. Retrieved December 28, 2026, from https://www.w3schools.com/kotlin/kotlin_strings_chars.php

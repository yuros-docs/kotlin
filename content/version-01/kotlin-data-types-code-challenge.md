---
date: 2026-12-26T04:33:00+07:00
title: "Kotlin Data Types"
group: "kotlin"
sorts: 10
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Practice documentation for basic Kotlin data types (String, Int, Double, Char, Float, Short, Long, Byte, Boolean), including variable declarations and output."
---

## General

**Kotlin Data Types** menguji pemahaman dasar penggunaan tipe data dalam bahasa pemrograman Kotlin melalui lima latihan kode. Peserta diminta membuat variabel menggunakan `val` dengan tipe data eksplisit, seperti `String`, `Int`, `Double`, `Char`, `Float`, `Short`, `Long`, `Byte`, dan `Boolean`. Penerapannya meliputi data profil mahasiswa, informasi produk, nilai mata kuliah, serta data koleksi perpustakaan. Hasil setiap variabel ditampilkan menggunakan fungsi `println()`.

## Attribute

- **Judul Halaman:** Kotlin Data Types
- **Bahasa Pemrograman:** Kotlin
- **Topik Utama:** Deklarasi variabel `val`, tipe data dasar, dan fungsi `println()`.
- **Tipe Data:** `String`, `Int`, `Double`, `Char`, `Float`, `Short`, `Long`, `Byte`, `Boolean`.
- **Kata Kunci:** Static Typing, Type Inference, Variable Declaration.
- **Penulis / Penguji:** Noya Shafana Meshia Ave
- **Tanggal Pembaruan:** 2026-12-26
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok **Output**.

## Example

### code snippet 1

Penerapan tipe data dasar untuk menyimpan informasi profil mahasiswa:

```kotlin
fun main() {
    val nama: String = "Noya"
    val umur: Int = 19
    val tinggi: Double = 156.0
    val mahasiswa: Boolean = true

    println(nama)
    println(umur)
    println(tinggi)
    println(mahasiswa)
}
```

**Output**

```text
Noya
19
156.0
true
```

### code snippet 2

Penerapan tipe data untuk menyimpan informasi produk:

```kotlin
fun main() {
    val namaProduk: String = "Kopi Susu"
    val stok: Int = 25
    val harga: Double = 18.5
    val tersedia: Boolean = true

    println(namaProduk)
    println(stok)
    println(harga)
    println(tersedia)
}
```

**Output**

```text
Kopi Susu
25
18.5
true
```

### code snippet 3

Penerapan tipe data `Char`, `Float`, dan `Boolean` untuk menyimpan informasi nilai mata kuliah:

```kotlin
fun main() {
    val mataKuliah: String = "Algoritma"
    val grade: Char = 'A'
    val nilaiAkhir: Float = 92.5f
    val lulus: Boolean = true

    println(mataKuliah)
    println(grade)
    println(nilaiAkhir)
    println(lulus)
}
```

**Output**

```text
Algoritma
A
92.5
true
```

### code snippet 4

Penerapan tipe data numerik `Short`, `Long`, dan `Byte` untuk menyimpan informasi koleksi perpustakaan:

```kotlin
fun main() {
    val kodeBuku: Short = 320
    val nomorKoleksi: Long = 9786020324784L
    val kapasitasRak: Byte = 50
    val statusAktif: Boolean = true

    println(kodeBuku)
    println(nomorKoleksi)
    println(kapasitasRak)
    println(statusAktif)
}
```

**Output**

```text
320
9786020324784
50
true
```

### code snippet 5

Penerapan kombinasi tipe data `String`, `Char`, `Double`, dan `Boolean` untuk menyimpan informasi koleksi:

```kotlin
fun main() {
    val judulKoleksi: String = "Katalogisasi Dasar"
    val inisialRak: Char = 'B'
    val skorAkurasi: Double = 98.75
    val terverifikasi: Boolean = true

    println(judulKoleksi)
    println(inisialRak)
    println(skorAkurasi)
    println(terverifikasi)
}
```

**Output**

```text
Katalogisasi Dasar
B
98.75
true
```

## Security and Privacy

Penggunaan data dalam latihan ini bersifat lokal dan tidak melibatkan komunikasi jaringan maupun pemrosesan data sensitif. Dalam penerapan nyata, hindari menyimpan informasi pribadi mahasiswa atau data identitas lainnya di repositori publik tanpa anonimisasi.

## Technical Summary

Kotlin menerapkan *static typing*, yaitu pemeriksaan tipe data pada saat kompilasi. Deklarasi `val` digunakan untuk membuat referensi read-only, sedangkan tipe data dapat ditentukan secara eksplisit maupun melalui *type inference*. Tipe `Float` memerlukan sufiks `f` atau `F`, tipe `Long` menggunakan sufiks `L`, sedangkan bilangan desimal secara default menggunakan tipe `Double`. Fungsi `println()` digunakan untuk menampilkan nilai variabel ke standar output.

## Specifications

- **Bahasa:** Kotlin
- **Fungsi Utama:** `fun main()`
- **Deklarasi Variabel:** `val`
- **Tipe Data:** `String`, `Int`, `Double`, `Char`, `Float`, `Short`, `Long`, `Byte`, `Boolean`.
- **Fungsi Output:** `println()`
- **Konsep:** Static Typing dan Type Inference.

## Compatibility

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
|---|---|---|
| Kotlin / JVM | Didukung | Berjalan melalui Java Virtual Machine (JVM). |
| Kotlin Multiplatform | Didukung | Tipe data dasar dapat digunakan lintas target yang didukung. |
| Kotlin / Native | Didukung | Mendukung kompilasi ke kode native. |
| Kotlin / JS & Wasm | Didukung | Mendukung target JavaScript dan WebAssembly sesuai dukungan platform. |

## Reference

- JetBrains. (n.d.). *Basic types*. Kotlin Documentation. https://kotlinlang.org/docs/basic-types.html
- JetBrains. (n.d.). *Properties*. Kotlin Documentation. https://kotlinlang.org/docs/properties.html
- W3Schools. (n.d.). *Kotlin data types code challenge*. https://www.w3schools.com/kotlin/kotlin_challenges_data_types.php

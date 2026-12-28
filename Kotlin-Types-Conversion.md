---
date: 2026-12-27T23:20:00+07:00
title: "Kotlin Type Conversion"
group: "Kotlin"
sorts: 11
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to data type conversion in Kotlin programming language."
---

## General

Setiap nilai di dalam Kotlin memiliki tipe data tersendiri, seperti `Int` untuk bilangan bulat dan `Double` untuk bilangan desimal. Terkadang, Anda memiliki sebuah nilai dengan tipe tertentu tetapi membutuhkannya dalam tipe lain—misalnya poin dalam sebuah permainan berupa bilangan bulat, sedangkan rata-rata poin per permainan berupa angka desimal. Proses mengubah suatu nilai dari satu tipe data ke tipe data lainnya disebut **type conversion** (konversi tipe).

## Attribute

Beberapa aturan dan fungsi penting terkait konversi tipe di Kotlin meliputi:

1. **Kotlin Tidak Mengonversi Secara Otomatis**
   Kotlin tidak pernah melakukan konversi tipe angka secara otomatis untuk Anda. Meskipun setiap nilai `Int` secara kapasitas muat ke dalam `Long`, Anda tidak bisa langsung menyimpan variabel `Int` ke dalam variabel `Long` tanpa fungsi konversi karena akan memunculkan error *type mismatch* (`expected 'kotlin.Long', actual 'kotlin.Int'`).

2. **Fungsi Konversi Angka**
   Tersedia fungsi konversi eksplisit untuk setiap tipe angka, seperti `toInt()`, `toLong()`, dan `toDouble()`.

3. **Bilangan Bulat ke Desimal (`toDouble()`)**
   Ketika Anda membagi dua bilangan bulat, Kotlin akan membuang angka di belakang koma. Gunakan `toDouble()` pada salah satu angkanya agar hasil desimalnya tetap terjaga.

4. **Desimal ke Bilangan Bulat (`toInt()`)**
   Gunakan `toInt()` untuk mengubah bilangan desimal menjadi bilangan bulat. Perlu diperhatikan bahwa Kotlin hanya akan memotong/membuang angka desimalnya tanpa melakukan pembulatan (contoh: `9.99` akan menjadi `9`, bukan `10`).

5. **Angka ke Teks (`toString()`)**
   Gunakan `toString()` untuk mengubah sebuah nilai menjadi `String` (teks). Saat sudah menjadi `String`, operator `+` akan menggabungkan teks, bukan menjumlahkan secara matematis.

6. **Teks ke Angka (`toInt()` / `toDouble()`)**
   Input dari pengguna atau dari sebuah file biasanya berbentuk `String`, meskipun isinya adalah angka. Gunakan `toInt()` atau `toDouble()` untuk mengubahnya menjadi angka agar bisa dihitung secara matematis. Jika isi teks bukan angka yang valid (misalnya `"abc"`), konversi akan gagal dan program akan berhenti (*crash*) dengan pesan error `NumberFormatException`.

7. **Karakter dan Angka (`.code` & `toChar()`)**
   Setiap karakter memiliki kode angka unik (contohnya `'A'` bernilai `65` dan `'B'` bernilai `66`). Tambahkan `.code` setelah karakter untuk mendapatkan angkanya, dan gunakan `.toChar()` untuk mengubah angka kembali menjadi karakter.

## Example

Berikut adalah 5 contoh kode Kotlin untuk konversi tipe data beserta output-nya:

### code snipet 1

Konversi eksplisit dari `Int` ke `Long`:

```kotlin
fun main() {
    val x: Int = 5
    val y: Long = x.toLong()
    println(y)
}
```

**Output:**
```text
5
```

### code snipet 2

Konversi bilangan bulat ke desimal saat pembagian:

```kotlin
fun main() {
    val points = 7
    val games = 2

    println(points / games)
    println(points.toDouble() / games)
}
```

**Output:**
```text
3
3.5
```

### code snipet 3

Konversi bilangan desimal ke bilangan bulat (tanpa pembulatan):

```kotlin
fun main() {
    val price = 9.99
    val wholePrice = price.toInt()
    println(wholePrice)
}
```

**Output:**
```text
9
```

### code snipet 4

Konversi angka ke teks (`toString()`) dan teks ke angka (`toInt()`):

```kotlin
fun main() {
    val year = 2025
    val textYear = year.toString()
    println(year + 1)
    println(textYear + 1)

    val textNumber = "100"
    val number = textNumber.toInt()
    println(number + 50)
}
```

**Output:**
```text
2026
20251
150
```

### code snipet 5

Konversi antara karakter (`Char`) dan kode angka (`.code` / `toChar()`):

```kotlin
fun main() {
    val letter = 'A'
    println(letter.code)

    val number = 66
    println(number.toChar())
}
```

**Output:**
```text
65
B
```

## Security and Privacy

Konversi teks (`String`) ke angka tanpa validasi berisiko menyebabkan aplikasi *crash* karena `NumberFormatException` ketika menerima input tidak valid dari pengguna atau file eksternal. Untuk keamanan dan stabilitas aplikasi yang lebih baik, Kotlin menyediakan pendekatan aman seperti `toIntOrNull()` (dibahas pada bab *Null Safety*) agar kegagalan konversi dapat ditangani tanpa menghentikan program secara paksa.

## Technical Summary

Tidak seperti bahasa pemrograman yang mendukung konversi implisit antar tipe numerik, Kotlin mewajibkan developer memanggil fungsi konversi secara eksplisit. Hal ini menghilangkan potensi bug halus akibat hilangnya presisi atau perubahan tipe yang tidak disadari. Selain fungsi numerik (`toByte()`, `toShort()`, `toInt()`, `toLong()`, `toFloat()`, `toDouble()`), Kotlin menyediakan properti `.code` pada `Char` dan fungsi `toChar()` pada angka untuk konversi berbasis kode karakter.

## Spesifications

| Asal Konversi | Tujuan Konversi | Fungsi / Properti | Catatan Perilaku |
| :--- | :--- | :--- | :--- |
| `Int` | `Long` | `.toLong()` | Harus eksplisit; tidak bisa langsung `=` |
| `Int` | `Double` | `.toDouble()` | Menjaga angka desimal saat pembagian |
| `Double` | `Int` | `.toInt()` | Membuang angka desimal tanpa pembulatan |
| Angka | `String` | `.toString()` | Operator `+` menjadi penggabungan teks |
| `String` | `Int` / `Double` | `.toInt()` / `.toDouble()` | Lempar `NumberFormatException` jika teks tidak valid |
| `Char` | `Int` | `.code` | Mengembalikan kode angka karakter |
| `Int` | `Char` | `.toChar()` | Mengembalikan karakter dari kode angka |

## Compability

| Fitur Konversi | Kotlin | Java |
| :--- | :--- | :--- |
| Konversi `Int` ke `Long` | Wajib eksplisit menggunakan `.toLong()` | Otomatis (*implicit widening*) |
| Konversi `String` gagal ke `Int` | Melempar `java.lang.NumberFormatException` | Melempar `java.lang.NumberFormatException` |
| Konversi aman tanpa *crash* | Tersedia bawaan seperti `.toIntOrNull()` | Memerlukan blok `try-catch` manual |
| Pengambilan kode karakter | Properti `.code` | *Type casting* `(int) ch` |

## Reference

- W3Schools. (n.d.). *Kotlin Type Conversion*. Retrieved December 27, 2026, from https://www.w3schools.com/kotlin/kotlin_type_conversion.php

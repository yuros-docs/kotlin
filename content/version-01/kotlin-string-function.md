---
date: 2026-12-26T12:00:00+07:00
title: "Kotlin Strings"
group: "Kotlin"
sorts: 38
terms: "programing"
owner: "Davina Shafa Malika"
description: "Kotlin built-in functions for tidying up, checking, and modifying text"
---

## General

Selain `length`, `uppercase()`, `lowercase()`, dan `indexOf()`, Kotlin punya banyak fungsi bawaan untuk merapikan, memeriksa, dan mengubah teks. Fungsi-fungsi ini tidak mengubah string asli. Jika menghasilkan teks, hasilnya berupa string baru.

### Menghapus Spasi: `trim()`
Membuang spasi di awal dan akhir teks.

```kotlin
val kota = "   Bekasi   "
println("[" + kota.trim() + "]")   // [Bekasi]
```

### Mencari Teks: `contains()`, `startsWith()`, `endsWith()`
Memeriksa apakah teks mengandung, diawali, atau diakhiri kata tertentu. Hasilnya `true` atau `false`, dan huruf besar-kecil dibedakan.

```kotlin
val kalimat = "Saya belajar Kotlin"
println(kalimat.contains("belajar"))   // true
println(kalimat.startsWith("Saya"))    // true
println(kalimat.endsWith("kotlin"))    // false
```

### Mengganti Teks: `replace()`
Mengganti semua teks yang cocok dengan teks lain.

```kotlin
val menu = "teh panas, kopi panas"
println(menu.replace("panas", "dingin"))   // teh dingin, kopi dingin
```

### Mengambil Sebagian Teks: `substring()`
Mengambil potongan teks berdasarkan indeks (dimulai dari 0). Karakter pada indeks akhir tidak ikut diambil. Jika hanya diberi indeks awal, teks diambil sampai habis.

```kotlin
val teks = "Selamat Pagi"
println(teks.substring(0, 7))   // Selamat
println(teks.substring(8))      // Pagi
```

### Memeriksa Teks Kosong: `isEmpty()`, `isBlank()`
`isEmpty()` bernilai `true` jika tidak ada karakter sama sekali. `isBlank()` juga bernilai `true` jika isinya hanya spasi.

```kotlin
val isian = "  "
println(isian.isEmpty())   // false
println(isian.isBlank())   // true
```

### Mengulang dan Membalik: `repeat()`, `reversed()`
`repeat(n)` mengulang teks sebanyak n kali, sedangkan `reversed()` membalik urutan karakternya.

```kotlin
println("=".repeat(10))    // ==========
println("Buku".reversed()) // ukuB
```

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Fungsi String |
| Bahasa | Kotlin |
| Tingkat | Pemula |
| Prasyarat | Dasar variabel dan string di Kotlin |
| Jalur materi | KOTLIN TUTORIAL → Kotlin Strings → String Functions |

## Example

###  code snipet 1: Merapikan Nama Pendaftar
```kotlin
fun main() {
    val input = "  davina shafa  "
    println(input.trim().uppercase())   // DAVINA SHAFA
}
```

###  code snipet 2: Mengecek Format Email
Pengecekan sederhana, belum menjamin email benar-benar valid.
```kotlin
fun main() {
    val email = "siswa@gmail.com"
    val sesuai = email.contains("@") && email.endsWith(".com")
    println("Format sesuai: $sesuai")   // Format sesuai: true
}
```

###  code snipet 3: Menyensor Kata Kasar
```kotlin
fun main() {
    val komentar = "Dasar bodoh, kamu bodoh"
    println(komentar.replace("bodoh", "***"))   // Dasar ***, kamu ***
}
```

###  code snipet 4: Menyamarkan Nomor HP
```kotlin
fun main() {
    val nomor = "081234567890"
    val awal = nomor.substring(0, 4)
    val akhir = nomor.substring(nomor.length - 3)
    println(awal + "*".repeat(nomor.length - 7) + akhir)   // 0812*****890
}
```

###  code snipet 5: Mengecek Kata Palindrom
```kotlin
fun main() {
    val kata = "Katak".lowercase()
    println(kata == kata.reversed())   // true
}
```

## Security and Privacy

- Validasi input tidak cukup hanya dengan `trim()` atau `contains()`. Data penting perlu diperiksa lebih ketat, termasuk di sisi server.
- Menyamarkan nomor HP hanya mengubah tampilannya. Data aslinya tetap tersimpan di variabel dan harus dilindungi.
- Sensor dengan `replace()` mudah dilewati, misalnya dengan mengubah huruf besar-kecil atau menyisipkan spasi.

## Technical Summary

- `String` di Kotlin bersifat *immutable* (tidak bisa diubah), jadi fungsi pengubah teks menghasilkan string baru.
- Indeks dimulai dari 0. `substring()` dengan indeks di luar batas akan menimbulkan error.
- `contains()` dan `replace()` membedakan huruf besar-kecil, kecuali diberi `ignoreCase = true`.
- `repeat()` menimbulkan error jika jumlah ulangannya negatif.

## Spesifications

- Bahasa: Kotlin
- Pustaka: Kotlin Standard Library, paket `kotlin.text`
- Tipe data: `String`
- Pemasangan tambahan: tidak perlu, sudah bawaan

## Compability

| Platform / teknologi | Dukungan | Keterangan |
|---|---|---|
| Kotlin/JVM | Ya | Bisa dipakai bersama kode Java |
| Android | Ya | Untuk pengolahan input aplikasi |
| Kotlin/JS | Ya | Untuk web |
| Kotlin/Native | Ya | Tanpa JVM |
| Kotlin/Wasm | Ya | Target WebAssembly |

## Reference

- JetBrains. (n.d.). *Package kotlin.text*. Kotlin. Retrieved December 28, 2026, from https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/
- JetBrains. (n.d.). *String*. Kotlin. Retrieved December 28, 2026, from https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/
- W3Schools. (n.d.). *Kotlin string functions*. Retrieved December 28, 2026, from https://www.w3schools.com/kotlin/kotlin_strings_functions.php

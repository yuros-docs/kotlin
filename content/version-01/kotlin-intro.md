---
date: 2026-12-27 22:45:00 +0700
title: Kotlin Intro
group: Kotlin
sorts: 27
terms: programing
owner: Salma Talitha Hidayat
description: An introduction to Kotlin, its uses, and reasons to use it
---

## General

### Apa itu Kotlin?

Kotlin adalah bahasa pemrograman modern yang populer. JetBrains merilisnya pada tahun 2016. Kotlin banyak digunakan karena kompatibel dengan Java, sehingga kode dan pustaka Java bisa dipakai dalam program Kotlin.

### Kegunaan Kotlin

- Aplikasi seluler, terutama Android
- Pengembangan web
- Aplikasi sisi server
- Sains data
- Dan masih banyak lagi

### Mengapa Menggunakan Kotlin?

- Sepenuhnya kompatibel dengan Java
- Berjalan di berbagai platform (Windows, Mac, Linux, Raspberry Pi, dll.)
- Ringkas dan aman
- Mudah dipelajari, terutama bagi yang sudah menguasai Java
- Gratis digunakan
- Memiliki komunitas yang besar

## Attribute

| Atribut | Keterangan |
|---|---|
| Nama bahasa | Kotlin |
| Pengembang | JetBrains |
| Tahun rilis | 2016 |
| Ekstensi file | `.kt` |

## Example

### code snipet 1

Menampilkan teks ke layar.

```kotlin
fun main() {
    println("Hello World")
}
```

### code snipet 2

`val` tidak bisa diisi ulang, sedangkan `var` bisa.

```kotlin
fun main() {
    val bahasa = "Kotlin"
    var tahun = 2016
    tahun = 2026
    println("$bahasa, $tahun")
}
```

### code snipet 3

Memakai pustaka Java di dalam Kotlin.

```kotlin
import java.time.LocalDate

fun main() {
    println(LocalDate.now())
}
```

### code snipet 4

Menangani nilai null dengan aman.

```kotlin
fun main() {
    val nama: String? = null
    println(nama?.length ?: 0)
}
```

### code snipet 5

Menyimpan data secara ringkas dengan `data class`.

```kotlin
data class Mahasiswa(val nama: String, val kelas: String)

fun main() {
    val mahasiswa = Mahasiswa("Salma", "3A")
    println(mahasiswa)
}
```

## Security and Privacy

Halaman pengenalan ini tidak berdampak langsung pada keamanan dan privasi. Fitur *null safety* Kotlin membantu mengurangi kesalahan akibat nilai null.

## Technical Summary

Kotlin adalah bahasa bertipe statis yang dapat memakai kode dan pustaka Java. Sintaksnya ringkas dan memeriksa nilai null saat kompilasi.

## Spesifications

Halaman pengenalan ini tidak memiliki spesifikasi teknis khusus.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Java | Kode dan pustaka Java dapat digunakan |
| Android | Digunakan untuk membuat aplikasi Android |
| Server | Digunakan untuk aplikasi sisi server |
| Windows, Mac, Linux, Raspberry Pi | Kotlin dapat berjalan di platform ini |

## Reference

- W3Schools. (n.d.). *Kotlin introduction*. https://www.w3schools.com/kotlin/kotlin_intro.php

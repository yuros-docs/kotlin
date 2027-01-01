---
date: 2026-12-26T04:33:00+07:00
title: "Kotlin Booleans"
group: "kotlin"
sorts: 5
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation on using Boolean types, type inference, comparison expressions, and logical operators in Kotlin, complete with application examples and output."
---

## General

**Kotlin Booleans** menguji pemahaman dasar penggunaan tipe data Boolean dalam bahasa pemrograman Kotlin melalui lima latihan kode. Peserta diminta membuat variabel menggunakan `val` untuk menyimpan nilai logika `true` dan `false`, melakukan perbandingan menggunakan operator `>=`, serta menerapkan operator logika `&&` dan `!`. Penerapannya meliputi status kegiatan belajar, kondisi toko, keanggotaan perpustakaan, kelulusan mahasiswa, dan hak akses akun. Hasil setiap variabel ditampilkan menggunakan fungsi `println()`.

## Attribute

- **Judul Halaman:** Kotlin Booleans
- **Bahasa Pemrograman:** Kotlin
- **Topik Utama:** Tipe data Boolean, Type Inference, operator perbandingan, dan operator logika.
- **Nilai Boolean:** `true` dan `false`.
- **Operator:** `>=`, `&&`, `!`.
- **Fungsi Output:** `println()`.
- **Kata Kunci:** Boolean, Logical Operators, Comparison Operators, Type Inference.
- **Penulis / Penguji:** Noya Shafana Meshia Ave
- **Tanggal Pembaruan:** 2026-12-26
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok **Output**.

## Example

### code snippet 1

Penerapan nilai Boolean untuk menunjukkan status kegiatan belajar:

```kotlin
fun main() {
    val sedangBelajar = true
    val sudahSelesai = false

    println(sedangBelajar)
    println(sudahSelesai)
}
```

**Output**

```text
true
false
```

### code snippet 2

Penerapan nilai Boolean untuk menunjukkan kondisi operasional toko:

```kotlin
fun main() {
    val tokoBuka = true
    val hariLibur = false

    println(tokoBuka)
    println(hariLibur)
}
```

**Output**

```text
true
false
```

### code snippet 3

Penerapan nilai Boolean untuk menunjukkan status keanggotaan dan denda perpustakaan:

```kotlin
fun main() {
    val punyaKartuAnggota = true
    val adaDenda = false

    println(punyaKartuAnggota)
    println(adaDenda)
}
```

**Output**

```text
true
false
```

### code snippet 4

Penerapan operator perbandingan `>=` untuk menentukan kelulusan mahasiswa berdasarkan nilai minimal:

```kotlin
fun main() {
    val nilaiMinimalLulus = 75
    val nilaiMahasiswa = 85
    val lulus = nilaiMahasiswa >= nilaiMinimalLulus

    println(lulus)
}
```

**Output**

```text
true
```

### code snippet 5

Penerapan operator logika `&&` dan `!` untuk menentukan hak akses akun:

```kotlin
fun main() {
    val loginBerhasil = true
    val akunTerblokir = false
    val bolehAkses = loginBerhasil && !akunTerblokir

    println(bolehAkses)
}
```

**Output**

```text
true
```

## Security and Privacy

Status operasional, aktivitas pengguna, dan informasi autentikasi sebaiknya tidak mengekspos metadata sensitif secara langsung pada log publik. Dalam penerapan nyata, informasi status akun perlu dikelola dengan memperhatikan keamanan dan privasi pengguna.

## Technical Summary

Kotlin menggunakan tipe data Boolean untuk merepresentasikan dua nilai logika, yaitu `true` dan `false`. Melalui *type inference*, compiler dapat menentukan tipe Boolean secara otomatis berdasarkan nilai literal maupun hasil ekspresi perbandingan dan logika tanpa perlu menuliskan `: Boolean`. Operator `>=` digunakan untuk membandingkan dua nilai, sedangkan `&&` merupakan operator logika AND dan `!` merupakan operator logika NOT. Nilai Boolean tidak menggunakan tanda kutip karena penulisan `"true"` atau `"false"` akan menghasilkan tipe data String.

## Specifications

- **Bahasa:** Kotlin
- **Fungsi Utama:** `fun main()`
- **Deklarasi Variabel:** `val`
- **Tipe Data:** `Boolean`
- **Nilai Valid:** `true`, `false`
- **Operator Perbandingan:** `>=`
- **Operator Logika:** `&&`, `!`
- **Fungsi Output:** `println()`
- **Konsep:** Static Typing dan Type Inference.

## Compatibility

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
|---|---|---|
| Kotlin / JVM | Didukung | Tipe Boolean didukung melalui Java Virtual Machine (JVM). |
| Kotlin Multiplatform | Didukung | Operasi Boolean dasar dapat digunakan lintas target yang didukung. |
| Kotlin / Native | Didukung | Mendukung operasi logika dan perbandingan pada kode native. |
| Kotlin / JS & Wasm | Didukung | Mendukung operasi Boolean pada target JavaScript dan WebAssembly sesuai dukungan platform. |

## Reference

- JetBrains. (n.d.). *Booleans*. Kotlin Documentation. https://kotlinlang.org/docs/booleans.html
- W3Schools. (n.d.). *Kotlin booleans*. https://www.w3schools.com/kotlin/kotlin_booleans.php

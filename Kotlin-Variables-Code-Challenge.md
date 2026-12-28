---
date: 2026-12-27T00:41:00+07:00
title: "Kotlin Variables Code Challenge"
group: "kotlin"
sorts: 1
terms: "programming"
owner: Aylaffaiqa
description: "Tantangan variabel di Kotlin beserta penyelesaian utama dan lima contoh penerapan kode beserta output-nya."
---

## General

**Kotlin Variables Code Challenge** menguji pemahaman dasar penggunaan variabel di Kotlin melalui latihan menghitung luas persegi panjang di dalam fungsi `main()`. Peserta diminta membuat variabel `length` dan `width`, mengalikan keduanya ke dalam `area`, lalu menampilkan hasilnya menggunakan `println()`.

## Attribute

- **Judul Halaman:** Kotlin Variables Code Challenge
- **Bahasa Pemrograman:** Kotlin
- **Topik Utama:** `val`, `var`, tipe data numerik (`Int`, `Double`), operator `*`, `println()`
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Penyelesaian utama tantangan menghitung luas persegi panjang:

```kotlin
fun main() {
    val length = 8
    val width = 2
    val area = length * width
    println(area)
}
```

**Output**

```text
16
```

### code snipet 2

Menggunakan tipe data eksplisit `Int`:

```kotlin
fun main() {
    val length: Int = 10
    val width: Int = 5
    val area: Int = length * width
    println("Luas persegi panjang: $area")
}
```

**Output**

```text
Luas persegi panjang: 50
```

### code snipet 3

Menggunakan `var` agar nilai dapat diubah:

```kotlin
fun main() {
    var length = 3
    var width = 7
    println("Luas awal: ${length * width}")

    length = 6
    println("Luas baru: ${length * width}")
}
```

**Output**

```text
Luas awal: 21
Luas baru: 42
```

### code snipet 4

Menggunakan bilangan desimal (`Double`):

```kotlin
fun main() {
    val length: Double = 8.5
    val width: Double = 4.0
    val area = length * width
    println("Luas persegi panjang: $area")
}
```

**Output**

```text
Luas persegi panjang: 34.0
```

### code snipet 5

Menghitung total luas dua persegi panjang:

```kotlin
fun main() {
    val area1 = 5 * 3
    val area2 = 4 * 2
    val total = area1 + area2
    println("Total luas: $total")
}
```

**Output**

```text
Total luas: 23
```

## Security and Privacy

Perhitungan lokal di dalam `fun main()` tidak melibatkan data sensitif maupun komunikasi jaringan. Dalam penerapan nyata, hindari menyimpan konfigurasi rahasia di variabel sumber terbuka dan manfaatkan `val` untuk meminimalkan perubahan nilai yang tidak disengaja.

## Technical Summary

Kotlin menerapkan *type inference* pada inisialisasi variabel, dengan `val` sebagai referensi *read-only* dan `var` sebagai referensi yang dapat di-*reassign*. Operator `*` mengalikan nilai numerik, sementara `println()` mencetak hasil ke standar output.

## Spesifications

* **Bahasa:** Kotlin
* **Fungsi Utama:** `fun main()`
* **Kata Kunci Variabel:** `val`, `var`
* **Tipe Data:** `Int`, `Double`
* **Fungsi Output:** `println()`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Kotlin / JVM | Penuh | Berjalan di atas bytecode JVM |
| Kotlin Multiplatform | Penuh | Sintaks variabel dan aritmetika dasar didukung lintas target |
| Kotlin/Native | Penuh | Kompilasi native tanpa dependensi JVM |
| Kotlin/JS & Wasm | Penuh | Mendukung eksekusi berbasis browser/Node.js |

## Reference

* JetBrains. (2025). *Basic syntax: Variables*. Kotlin Documentation. https://kotlinlang.org/docs/basic-syntax.html
* JetBrains. (2025). *Properties: val and var*. Kotlin Documentation. https://kotlinlang.org/docs/properties.html
* W3Schools. (2025). *Kotlin variables*. W3Schools Online Web Tutorials. https://www.w3schools.com/kotlin/kotlin_variables.asp

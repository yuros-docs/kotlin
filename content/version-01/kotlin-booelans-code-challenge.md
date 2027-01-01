---
date: 2026-12-29T08:51:00+07:00
title: "Kotlin Booleans Code Challenge"
group: "kotlin"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the Kotlin Booleans coding challenge (Check the Minimum Age) using age and minAge variables, the >= comparison operator, and println()."
---

## General
Tantangan *Check the Minimum Age* pada Kotlin melatih evaluasi ekspresi boolean di dalam fungsi `main()` dengan membandingkan dua variabel numerik (`age` dan `minAge`) memakai operator `>=`, lalu mencetak hasilnya (`true` atau `false`) menggunakan `println()`.

## Attribute

| Atribut / Elemen | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `main()` | Function | Titik masuk utama program Kotlin. |
| `age` | Int | Variabel usia yang diuji. |
| `minAge` | Int | Variabel batas usia minimum. |
| `>=` | Operator | Operator perbandingan lebih besar dari atau sama dengan; mengembalikan `Boolean`. |
| `println()` | Function | Mencetak nilai hasil evaluasi ke keluaran standar. |

## Example

### 1. Solusi Dasar Tantangan Minimum Age
Membandingkan `age` dan `minAge` lalu mencetak hasil boolean.

```kotlin
fun main() {
    val age = 20
    val minAge = 18
    println(age >= minAge) // true
}
```

### 2. Kasus Batas Sama dengan `minAge`
Memastikan kondisi `>=` bernilai `true` saat nilai sama persis.

```kotlin
fun main() {
    val age = 18
    val minAge = 18
    println(age >= minAge) // true
}
```

### 3. Kasus di Bawah Batas Minimum
Menampilkan hasil `false` ketika usia lebih kecil dari `minAge`.

```kotlin
fun main() {
    val age = 15
    val minAge = 18
    println(age >= minAge) // false
}
```

### 4. Menyimpan Hasil Perbandingan ke Variabel `Boolean`
Memisahkan evaluasi kondisi ke variabel `isAllowed` sebelum dicetak.

```kotlin
fun main() {
    val age = 21
    val minAge = 18
    val isAllowed: Boolean = age >= minAge
    println("Allowed: $isAllowed") // Allowed: true
}
```

### 5. Penggunaan di Dalam Percabangan `if`
Menerapkan hasil evaluasi boolean untuk alur keputusan sederhana.

```kotlin
fun main() {
    val age = 17
    val minAge = 18
    if (age >= minAge) {
        println("Akses diberikan")
    } else {
        println("Akses ditolak")
    }
}
```

## Security and Privacy
Validasi nilai usia (`age` dan `minAge`) agar berada pada rentang numerik yang masuk akal sebelum dipakai untuk kontrol akses, serta hindari mencatat data identitas pengguna secara berlebihan ke log.

## Technical Summary
Operator `>=` pada tipe numerik Kotlin mengevaluasi relasi urutan secara langsung dan menghasilkan nilai primitif `Boolean` (`true` atau `false`) tanpa alokasi tambahan.

## Spesifications
Bahasa Kotlin dengan fungsi `main()`, tipe primitif `Int`/`Boolean`, operator relasional `>=`, dan fungsi standar `kotlin.io.println`.

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Kotlin / JVM | Didukung penuh | Standar kompilasi utama Kotlin. |
| Android | Didukung penuh | Kompatibel dengan runtime Android. |
| Kotlin Multiplatform (JS / Native) | Didukung penuh | Perilaku operator `>=` dan `println()` konsisten. |

## Reference
- W3Schools. (n.d.). *Kotlin Booleans Code Challenge*. Retrieved December 29, 2026, from https://www.w3schools.com/kotlin/kotlin_challenges_booleans.php
- JetBrains. (n.d.). *Kotlin Basic types — Booleans*. Retrieved December 29, 2026, from https://kotlinlang.org/docs/booleans.html

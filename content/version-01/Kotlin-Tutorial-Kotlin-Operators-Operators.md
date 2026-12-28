---
date: 2026-12-28T08:00:00+07:00
title: "Kotlin Operators"
group: "kotlin"
sorts: 30
terms: "programing"
owner: Andini Aida Ramadhani
reviewer: "Sulfar0"
description: "An explanation of the functions, types, original documentation code, and implementation of arithmetic, assignment, comparison, and logical operators in Kotlin."
---

## General

Dalam bahasa pemrograman Kotlin, **operator** merupakan simbol khusus yang digunakan untuk menjalankan operasi perhitungan maupun manipulasi terhadap variabel dan nilai. Nilai yang dikenai operasi disebut sebagai **operan** (*operand*), sedangkan simbol yang menentukan jenis operasinya disebut **operator**.

Berikut adalah contoh kode asli dari dokumentasi W3Schools yang menunjukkan penggunaan operator `+` pada nilai langsung maupun pada variabel:

```kotlin
var x = 100 + 50
```

```kotlin
var sum1 = 100 + 50        // 150 (100 + 50)
var sum2 = sum1 + 250      // 400 (150 + 250)
var sum3 = sum2 + sum2     // 800 (400 + 400)
```

## Attribute

Kotlin mengelompokkan operator bawaan ke dalam empat kategori utama berdasarkan fungsinya:

1. **Arithmetic Operators (Operator Aritmatika):** Digunakan untuk perhitungan matematika dasar, meliputi penjumlahan (`+`), pengurangan (`-`), perkalian (`*`), pembagian (`/`), sisa bagi/modulus (`%`), penambahan nilai satu (`++`), dan pengurangan nilai satu (`--`).
2. **Assignment Operators (Operator Penugasan):** Digunakan untuk memberikan atau memperbarui nilai ke dalam variabel (`=`, `+=`, `-=`, `*=`, `/=`, `%=`). Contoh kode asli penugasan nilai dari W3Schools:
   ```kotlin
   var x = 10
   x += 5
   ```
3. **Comparison Operators (Operator Perbandingan):** Digunakan untuk membandingkan dua nilai dan menghasilkan nilai boolean (`true` atau `false`), yakni `==`, `!=`, `>`, `<`, `>=`, dan `<=`.
4. **Logical Operators (Operator Logika):** Digunakan untuk menentukan hubungan logika antar kondisi, yaitu `&&` (Logical AND), `||` (Logical OR), dan `!` (Logical NOT).

## Example

Berikut adalah lima contoh penerapan berbagai jenis operator dalam bahasa Kotlin beserta hasil keluarannya:

### code snipet 1

```kotlin
fun main() {
    val a = 15
    val b = 4
    println("Penjumlahan: ${a + b}")
    println("Perkalian: ${a * b}")
    println("Sisa bagi: ${a % b}")
}
```

**Output:**
```text
Penjumlahan: 19
Perkalian: 60
Sisa bagi: 3
```

### code snipet 2

```kotlin
fun main() {
    var skor = 50
    skor += 25
    skor -= 10
    println("Skor akhir: $skor")
}
```

**Output:**
```text
Skor akhir: 65
```

### code snipet 3

```kotlin
fun main() {
    val nilaiUjian = 85
    val kkm = 75
    println("Apakah lulus? ${nilaiUjian >= kkm}")
    println("Apakah nilai sama persis? ${nilaiUjian == kkm}")
}
```

**Output:**
```text
Apakah lulus? true
Apakah nilai sama persis? false
```

### code snipet 4

```kotlin
fun main() {
    val hadir = true
    val tugasSelesai = false
    println("Syarat AND: ${hadir && tugasSelesai}")
    println("Syarat OR: ${hadir || tugasSelesai}")
}
```

**Output:**
```text
Syarat AND: false
Syarat OR: true
```

### code snipet 5

```kotlin
fun main() {
    var hitung = 9
    hitung++
    val aktif = true
    println("Nilai setelah increment: $hitung")
    println("Kebalikan dari aktif: ${!aktif}")
}
```

**Output:**
```text
Nilai setelah increment: 10
Kebalikan dari aktif: false
```

## Security and Privacy

Penggunaan operator di Kotlin secara umum aman karena sistem pemeriksaan tipe statis (*static type checking*) mencegah operasi antar tipe yang tidak kompatibel secara tidak sengaja. Namun, pengembang tetap perlu mewaspadai risiko **Arithmetic Overflow** pada perhitungan bilangan bulat besar serta **Division by Zero** (`ArithmeticException`) pada pembagian integer dengan nol yang dapat menghentikan aplikasi secara mendadak jika tidak divalidasi. Untuk privasi data sensitif (seperti pencocokan token atau kata sandi), hindari menggunakan operator `==` standar guna mencegah serangan *timing attack*.

## Technical Summary

Secara teknis, hampir seluruh operator di Kotlin diimplementasikan sebagai pemanggilan fungsi anggota atau fungsi ekstensi dengan konvensi nama khusus (*operator overloading*). Ketika kompilator Kotlin memproses ekspresi `a + b`, kode tersebut diterjemahkan di balik layar menjadi `a.plus(b)`. Untuk operator perbandingan `a == b`, Kotlin menerjemahkannya menjadi pengecekan keamanan null terlebih dahulu (`a?.equals(b) ?: (b === null)`), sehingga mencegah *NullPointerException* saat membandingkan variabel bernilai `null`.

## Spesifications

* **Bahasa Pemrograman:** Kotlin (Statically Typed Programming Language)
* **Paradigma:** Berorientasi Objek (OOP) dan Pemrograman Fungsional
* **Target Kompilasi:** Kotlin/JVM, Kotlin/JS, dan Kotlin/Native
* **Mekanisme Operator:** *Operator Overloading* berbasis konvensi fungsi (`plus`, `minus`, `times`, `div`, `rem`, `compareTo`, `equals`)

## Compability

| Platform / Lingkungan | Dukungan Operator Kotlin | Keterangan |
| :--- | :--- | :--- |
| **JVM (Java 8 – Java 21+)** | Didukung Penuh | Dikompilasi langsung menjadi instruksi bytecode JVM standar. |
| **Android (API Level 21+)** | Didukung Penuh | Bahasa resmi pengembangan aplikasi Android melalui Android Studio. |
| **Kotlin/JS (Browser & Node.js)** | Didukung Penuh | Ditranspilasi ke kode JavaScript dengan perilaku aritmatika yang disesuaikan. |
| **Kotlin/Native (Linux, Windows, macOS, iOS)** | Didukung Penuh | Dikompilasi langsung menjadi kode biner mesin asli tanpa mesin virtual. |

## Reference

- JetBrains. (2024). *Operator overloading — Kotlin Documentation*. Kotlin Official Documentation. https://kotlinlang.org
- Refsnes Data. (2024). *Kotlin Operators*. W3Schools. https://w3schools.com

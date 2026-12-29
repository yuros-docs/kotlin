---
date: 2026-12-27T00:45:00+07:00
title: "Kotlin Exceptions"
group: "kotlin"
sorts: 1
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi exceptions di Kotlin beserta lima contoh penerapan kode dan outputnya."
---

## General

**Kotlin Exceptions** membahas penanganan *runtime error* di Kotlin agar program tidak langsung berhenti saat terjadi kesalahan, seperti pembagian dengan nol, akses indeks di luar batas, atau konversi string ke angka yang gagal. Melalui `try`, `catch`, `finally`, dan `throw`, pengembang dapat menangkap error, membaca pesan lewat `e.message`, serta memakai `try` sebagai ekspresi yang mengembalikan nilai.

## Attribute

- **Judul Halaman:** Kotlin Exceptions
- **Bahasa Pemrograman:** Kotlin
- **Topik Utama:** `try`, `catch`, `finally`, `throw`, `e.message`, *try expression*
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snippet 1
Menangkap error akses indeks array agar eksekusi tetap berlanjut:
```kotlin
fun main() {
    try {
        val numbers = arrayOf(1, 2, 3)
        println(numbers[5])
    } catch (e: Exception) {
        println("Terjadi kesalahan saat mengakses array.")
    }
    println("Program tetap berjalan.")
}
```
**Output**

```text
Terjadi kesalahan saat mengakses array.
Program tetap berjalan.
```
### code snippet 2
Menampilkan pesan error menggunakan properti `e.message`:
```kotlin
fun main() {
    try {
        val values = arrayOf(10, 20)
        println(values[4])
    } catch (e: Exception) {
        println(e.message)
    }
}
```
**Output**

```text
Index 4 out of bounds for length 2
```
### code snippet 3
Menggunakan `try`, `catch`, dan `finally` untuk pembersihan proses:
```kotlin
fun main() {
    val a = 10
    val b = 0
    try {
        println(a / b)
    } catch (e: Exception) {
        println("Tidak bisa membagi dengan nol.")
    } finally {
        println("Proses perhitungan selesai.")
    }
}
```
**Output**

```text
Tidak bisa membagi dengan nol.
Proses perhitungan selesai.
```
### code snippet 4
Melempar exception secara eksplisit dengan `throw`:
```kotlin
fun checkAge(age: Int) {
    if (age < 18) {
        throw ArithmeticException("Akses ditolak - Umur belum cukup.")
    } else {
        println("Akses diterima.")
    }
}

fun main() {
    try {
        checkAge(15)
    } catch (e: Exception) {
        println(e.message)
    }
}
```
**Output**
```text
Akses ditolak - Umur belum cukup.
```
### code snippet 5
Menggunakan `try` sebagai ekspresi untuk menyediakan nilai *fallback*:
```kotlin
fun main() {
    val input = "dua puluh"
    val number = try {
        input.toInt()
    } catch (e: NumberFormatException) {
        -1
    }
    println("Hasil: $number")
}
```
**Output**

```text
Hasil: -1
```
## Security and Privacy
Menampilkan `e.message` secara mentah ke pengguna akhir berisiko membocorkan detail jalur berkas, struktur internal, atau informasi sensitif. Dalam aplikasi produksi, catat detail exception di log internal yang aman dan tampilkan pesan yang ramah pengguna.

## Technical Summary
Semua exception di Kotlin merupakan turunan `Throwable` tanpa perbedaan *checked* dan *unchecked exception* seperti di Java. Blok `finally` selalu dieksekusi setelah `try`/`catch` (kecuali proses terhenti paksa), dan *try expression* mengevaluasi ekspresi terakhir pada blok yang aktif.

## Specifications
- **Konstruksi Penanganan:** `try`, `catch`, `finally`, `throw`
- **Tipe Exception Terkait:** `Exception`, `IllegalArgumentException`, `ArithmeticException`, `NumberFormatException`
- **Properti Pesan:** `Throwable.message`

## Compatibility
| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
|---|---|---|
| Kotlin / JVM | Penuh | `ArrayIndexOutOfBoundsException`, `ArithmeticException`, dan `NumberFormatException` mengikuti runtime JVM |
| Kotlin Multiplatform | Penuh | Sintaks `try`/`catch`/`finally`/`throw` didukung lintas target |
| Kotlin/Native | Penuh | Penanganan exception native didukung penuh |
| Kotlin/JS & Wasm | Penuh | Dipetakan ke mekanisme error runtime target |

## Reference
- JetBrains. (2025). *Exceptions*. Kotlin Documentation. https://kotlinlang.org/docs/exceptions.html
- JetBrains. (2025). *Throwable*. Kotlin API Reference. https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/
- W3Schools. (2025). *Kotlin exceptions*. W3Schools Online Web Tutorials. https://www.w3schools.com/kotlin/kotlin_exceptions.asp

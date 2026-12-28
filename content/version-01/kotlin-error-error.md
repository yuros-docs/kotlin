---
date: 2026-12-28T23:51:00+07:00
title: "Kotlin Errors"
group: "Kotlin"
sorts: 68
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of common error types in Kotlin (compile error and runtime error) and how to read error messages."
---

## General

Kesalahan dalam penulisan kode program disebut *bug* atau *error*. Pada bahasa pemrograman Kotlin, terdapat dua jenis *error* utama:

* **Compile Error**: Kesalahan yang ditemukan oleh kompilator Kotlin sebelum program dijalankan sehingga program tidak dapat dieksekusi.
* **Runtime Error**: Kesalahan yang terjadi saat program sedang berjalan sehingga menyebabkan program berhenti secara tiba-tiba (*crash*).

Pesan *error* pada Kotlin umumnya menampilkan lokasi kesalahan dengan format nama berkas, nomor baris, posisi karakter, serta deskripsi kesalahannya.

## Attribute

* **Unresolved reference**: Terjadi saat memanggil variabel atau fungsi yang belum dideklarasikan atau salah ketik.
* **Compile-time check**: Validasi sintaks dan tipe data sebelum program dieksekusi.
* **Format lokasi error**: `<nama_file>:<baris>:<kolom>`.

## Example

### code snipet 1

Contoh *compile error* akibat salah ketik nama variabel (`usernaem` seharusnya `username`).

```kotlin
fun main() {
    val username = "haikal"
    println("Halo " + usernaem)
}
```

**Output:**

```text
error: unresolved reference 'usernaem'.
```

### code snipet 2

Perbaikan dari *compile error* pada contoh pertama dengan penulisan nama variabel yang benar.

```kotlin
fun main() {
    val username = "haikal"
    println("Halo " + username)
}
```

**Output:**

```text
Halo haikal
```

### code snipet 3

Contoh *compile error* akibat ketidakcocokan tipe data (*type mismatch*).

```kotlin
fun main() {
    val price: Int = "50000"
    println(price)
}
```

**Output:**

```text
error: type mismatch: inferred type is String but Int was expected
```

### code snipet 4

Contoh *runtime error* akibat pembagian bilangan dengan nol (`ArithmeticException`).

```kotlin
fun main() {
    val total = 100
    val divider = 0
    println(total / divider)
}
```

**Output:**

```text
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

### code snipet 5

Contoh *runtime error* akibat mengakses indeks *array* di luar batas (`ArrayIndexOutOfBoundsException`).

```kotlin
fun main() {
    val cities = arrayOf("Jakarta", "Bandung")
    println(cities[4])
}
```

**Output:**

```text
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 2
```

## Security and Privacy

Pesan *error* yang tidak ditangani dapat membocorkan informasi struktur kode kepada pengguna.

## Technical Summary

*Compile error* dicegah pada tahap kompilasi menjadi *bytecode*, sedangkan *runtime error* muncul sebagai *exception* saat eksekusi di dalam JVM.

## Spesifications

* Deteksi *error* dilakukan oleh kompilator Kotlin (`kotlinc`).
* Pesan kesalahan menampilkan nama berkas, baris, kolom, dan jenis kesalahan.

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Kotlin/JVM & Android | Kompatibel | Menggunakan mekanisme *error* dan *exception* standar JVM. |

## Reference

* W3Schools. (n.d.). *Kotlin Errors*. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/kotlin/kotlin_errors.php

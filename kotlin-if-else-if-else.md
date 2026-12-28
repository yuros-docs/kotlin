---
date: 2026-12-28T23:50:00+07:00
title: "Kotlin If...Else"
group: "Kotlin"
sorts: 23
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of conditional statements using if, else if, else, and expression usage in Kotlin."
---

## General

Kotlin menggunakan kondisi logika standar untuk mengatur alur eksekusi program, seperti `<`, `<=`, `>`, `>=`, `==`, dan `!=`. Struktur percabangan yang tersedia meliputi:

* **`if`**: Menjalankan blok kode apabila kondisi bernilai benar (`true`). Penulisan wajib menggunakan huruf kecil.
* **`else`**: Menjalankan blok kode apabila kondisi sebelumnya bernilai salah (`false`).
* **`else if`**: Menguji kondisi baru jika kondisi pertama bernilai salah.
* **`when`**: Alternatif percabangan untuk banyak pilihan kondisi.

Pada Kotlin, `if..else` juga dapat digunakan sebagai *expression* untuk langsung mengembalikan nilai ke dalam variabel. Pada penggunaan ini, blok `else` wajib disertakan. Apabila isi blok hanya satu baris, tanda kurung kurawal `{}` dapat dihilangkan.

## Attribute

* Bersifat *case-sensitive* (`if`, `else`, `else if` wajib huruf kecil).
* Mendukung operator perbandingan: `<`, `<=`, `>`, `>=`, `==`, `!=`.
* Blok `else` wajib disertakan saat `if` digunakan sebagai *expression*.
* Tanda kurung kurawal `{}` opsional untuk blok satu baris.

## Example

### code snipet 1

Memeriksa apakah suhu ruangan melebihi batas tertentu menggunakan `if`.

```kotlin
fun main() {
    val temperature = 32
    if (temperature > 30) {
        println("Suhu ruangan panas")
    }
}
```

**Output:**

```text
Suhu ruangan panas
```

### code snipet 2

Membandingkan saldo dengan total belanja menggunakan dua buah variabel.

```kotlin
fun main() {
    val balance = 150000
    val totalPurchase = 120000
    if (balance >= totalPurchase) {
        println("Transaksi dapat dilanjutkan")
    }
}
```

**Output:**

```text
Transaksi dapat dilanjutkan
```

### code snipet 3

Penggunaan `if..else` untuk menentukan status kelulusan berdasarkan nilai.

```kotlin
fun main() {
    val score = 68
    if (score >= 75) {
        println("Lulus")
    } else {
        println("Tidak Lulus")
    }
}
```

**Output:**

```text
Tidak Lulus
```

### code snipet 4

Penggunaan `if..else if..else` untuk menentukan kategori nilai huruf.

```kotlin
fun main() {
    val score = 82
    if (score >= 85) {
        println("Grade A")
    } else if (score >= 70) {
        println("Grade B")
    } else {
        println("Grade C")
    }
}
```

**Output:**

```text
Grade B
```

### code snipet 5

Penggunaan `if..else` sebagai *expression* satu baris untuk menentukan status anggota.

```kotlin
fun main() {
    val isActive = true
    val status = if (isActive) "Aktif" else "Nonaktif"
    println("Status akun: $status")
}
```

**Output:**

```text
Status akun: Aktif
```

## Security and Privacy

Tidak ada dampak langsung terhadap keamanan dan privasi.

## Technical Summary

`if..else` adalah struktur kontrol alur (*control flow*) yang mengevaluasi nilai Boolean (`true` atau `false`). Pada mode *expression*, nilai pada cabang yang terpilih akan dikembalikan ke variabel tujuan.

## Spesifications

* Sintaks dasar bahasa pemrograman Kotlin.
* Blok `else` bersifat wajib pada mode *expression*.

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Kotlin/JVM & Android | Kompatibel | Sintaks standar Kotlin. |

## Reference

* W3Schools. (n.d.). *Kotlin If ... Else Expressions*. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/kotlin/kotlin_conditions.php

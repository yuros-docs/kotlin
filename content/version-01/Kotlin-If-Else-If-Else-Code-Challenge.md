---
date: 2026-12-29T09:00:00+07:00
title: "Kotlin If...Else Code Challenge"
group: "Kotlin"
sorts: 22
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of if, else, and else if in Kotlin along with code examples."
---

## General

Kotlin mendukung kondisi perbandingan untuk menjalankan aksi yang berbeda sesuai keputusan. if dipakai saat kondisi benar, else saat kondisi salah, dan else if untuk menguji kondisi baru jika kondisi sebelumnya salah. Untuk banyak pilihan, Kotlin juga menyediakan when.

Berbeda dengan Java, if..else di Kotlin bisa dipakai sebagai pernyataan maupun ekspresi yang menghasilkan nilai. Saat dipakai sebagai ekspresi, else wajib ada. Kurung { } boleh dihilangkan jika isinya hanya satu pernyataan.

Pada Code Challenge, kita berlatih mengambil keputusan dengan if dan else, yaitu memeriksa apakah umur sudah 18 tahun atau lebih, lalu mencetak Allowed atau Not allowed.

## Attribute

| Elemen | Fungsi |
|---|---|
| if | Dijalankan jika kondisi benar |
| else | Dijalankan jika kondisi salah |
| else if | Kondisi baru jika kondisi sebelumnya salah |
| <, <= | Kurang dari, kurang dari atau sama dengan |
| >, >= | Lebih dari, lebih dari atau sama dengan |
| ==, != | Sama dengan, tidak sama dengan |

## Example

Bentuk umum:

```kotlin
if (kondisi1) {
    // kondisi1 benar
} else if (kondisi2) {
    // kondisi1 salah, kondisi2 benar
} else {
    // keduanya salah
}
```

### code snipet 1

If sederhana.

```kotlin
fun main() {
    val saldo = 20000
    if (saldo >= 15000) {
        println("Saldo cukup")
    }
}
```

Output:

```
Saldo cukup
```

### code snipet 2

Cek umur (sesuai tema Code Challenge).

```kotlin
fun main() {
    val umur = 16
    if (umur >= 18) {
        println("Allowed")
    } else {
        println("Not allowed")
    }
}
```

Output:

```
Not allowed
```

### code snipet 3

Else if.

```kotlin
fun main() {
    val baterai = 35
    if (baterai >= 80) {
        println("Baterai penuh")
    } else if (baterai >= 30) {
        println("Baterai cukup")
    } else {
        println("Segera isi daya")
    }
}
```

Output:

```
Baterai cukup
```

### code snipet 4

If sebagai ekspresi.

```kotlin
fun main() {
    val belanja = 75000
    val ongkir = if (belanja >= 50000) {
        0
    } else {
        10000
    }
    println("Total: Rp${belanja + ongkir}")
}
```

Output:

```
Total: Rp75000
```

### code snipet 5

Ekspresi tanpa kurung kurawal.

```kotlin
fun main() {
    val suhu = 31
    val cuaca = if (suhu > 30) "Panas" else "Sejuk"
    println(cuaca)
}
```

Output:

```
Panas
```

## Security and Privacy

Halaman referensi tidak membahas dampak khusus terhadap keamanan dan privasi.

## Technical Summary

- if dan else ditulis dengan huruf kecil. If atau IF menyebabkan error.
- if sebagai ekspresi harus disertai else.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Kata kunci | `if`, `else`, `else if` |
| Penulisan | Huruf kecil |
| Sebagai ekspresi | `else` wajib ada |

## Compability

| Perbandingan | Kotlin | Keterangan |
|---|---|---|
| if..else sebagai pernyataan | Ya | Sama seperti Java |
| if..else sebagai ekspresi | Ya | Berbeda dengan Java |
| Pengganti operator ternary | Ya | if..else satu baris |

## Reference

- W3Schools. (n.d.-a). Kotlin conditions code challenge. Retrieved December 29, 2026, from https://www.w3schools.com/kotlin/kotlin_challenges_conditions.php
- W3Schools. (n.d.-b). Kotlin if ... else expressions. Retrieved December 29, 2026, from https://www.w3schools.com/kotlin/kotlin_conditions.php

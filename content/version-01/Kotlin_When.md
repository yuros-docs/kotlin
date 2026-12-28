---
date: 2026-12-25T09:55:00+07:00
title: "Kotlin When"
group: "Kotlin"
sorts: 49
terms: "programing"
owner: Rio Surya Saputra
description: "Percabangan dengan when di Kotlin"
---

## General
`when` dipakai untuk memilih satu dari banyak kemungkinan. Bentuknya lebih ringkas daripada deretan `if..else if` dan mirip `switch` pada Java.

- Nilai di dalam kurung dievaluasi satu kali, lalu dicocokkan dengan tiap cabang.
- Setiap cabang ditulis `nilai -> hasil`.
- Beberapa nilai bisa digabung dalam satu cabang dengan koma.
- `else` dijalankan jika tidak ada cabang yang cocok.
- `when` bisa menghasilkan nilai, sehingga dapat langsung disimpan ke variabel.

## Attribute
- `when` : ekspresi yang diperiksa
- `->` : pemisah kondisi dan hasil
- `else` : cabang bawaan
- `in` dan `is` : memeriksa rentang dan tipe

## Example
### code snipet 1: Menentukan nama hari

```kotlin
fun main() {
    val hari = 3
    val nama = when (hari) {
        1 -> "Senin"
        2 -> "Selasa"
        3 -> "Rabu"
        else -> "Hari lain"
    }
    println(nama)
}
```

**Output:**

```text
Rabu
```

### code snipet 2: Beberapa nilai dalam satu cabang

```kotlin
fun main() {
    val bulan = 4
    when (bulan) {
        1, 3, 5, 7, 8, 10, 12 -> println("31 hari")
        4, 6, 9, 11 -> println("30 hari")
        2 -> println("28 atau 29 hari")
        else -> println("Bulan tidak valid")
    }
}
```

**Output:**

```text
30 hari
```

### code snipet 3: Memeriksa rentang nilai

```kotlin
fun main() {
    val nilai = 82
    val huruf = when (nilai) {
        in 80..100 -> "A"
        in 70..79 -> "B"
        in 60..69 -> "C"
        else -> "D"
    }
    println("Nilai huruf: $huruf")
}
```

**Output:**

```text
Nilai huruf: A
```

### code snipet 4: when tanpa argumen

```kotlin
fun main() {
    val suhu = 33
    val cuaca = when {
        suhu > 30 -> "Panas"
        suhu > 20 -> "Sejuk"
        else -> "Dingin"
    }
    println(cuaca)
}
```

**Output:**

```text
Panas
```

### code snipet 5: Memeriksa tipe data

```kotlin
fun main() {
    val data: Any = "Perpustakaan"
    when (data) {
        is Int -> println("Angka")
        is String -> println("Teks sepanjang ${data.length} huruf")
        else -> println("Tipe lain")
    }
}
```

**Output:**

```text
Teks sepanjang 12 huruf
```

## Security and Privacy
Tidak mengolah data pribadi. Selalu sediakan `else` untuk menangani masukan tak terduga.

## Technical Summary
Cabang diperiksa dari atas ke bawah; hanya cabang pertama yang cocok yang dijalankan.

## Spesifications
Bagian dari bahasa Kotlin. Contoh dijalankan dengan Kotlin 2.1.21.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Java | switch |
| JavaScript | switch |
| Rust | match |
| PHP | switch dan match |

## Reference
- W3Schools. (2026). *Kotlin When*. https://www.w3schools.com/kotlin/kotlin_when.php

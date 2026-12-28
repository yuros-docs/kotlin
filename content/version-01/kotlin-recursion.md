---
date: 2026-12-24 09:00:00+07:00
title: "Kotlin Recursion"
group: "Kotlin"
sorts: 19
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to implementing recursive functions, halting conditions, and return values in Kotlin."
---

## General
**Recursion** adalah teknik pemrograman di mana sebuah fungsi memanggil dirinya sendiri untuk menyelesaikan salinan masalah yang lebih kecil. Fungsi rekursif melakukan satu langkah kecil, lalu memanggil dirinya sendiri untuk menyelesaikan sisanya.

Agar tidak terjadi pemanggilan tanpa henti, setiap fungsi rekursif wajib memiliki **halting condition** (kondisi berhenti), yaitu kondisi di mana fungsi berhenti memanggil dirinya sendiri. Jika kondisi ini tidak ada atau tidak pernah tercapai, setiap pemanggilan akan memakan memori *call stack* hingga penuh dan menyebabkan program berhenti dengan error `StackOverflowError`.

Fungsi rekursif tidak hanya untuk mencetak output, tetapi juga dapat mengembalikan nilai (*return value*), seperti pada perhitungan penjumlahan deret, faktorial, atau pangkat.

## Attribute
Atribut dan komponen penting dalam implementasi rekursi di Kotlin:

- **Fungsi Rekursif**: Fungsi yang memanggil namanya sendiri di dalam badannya.
- **Halting Condition / Base Case**: Kondisi batas (`if`/`else`) yang menghentikan rekursi.
- **Recursive Case**: Bagian yang memanggil fungsi dengan argumen yang lebih kecil/mendekati base case.
- **`return`**: Mengembalikan nilai hasil perhitungan dari setiap tingkat rekursi.
- **Call Stack**: Tumpukan memori yang menyimpan setiap pemanggilan fungsi yang belum selesai.
- **`StackOverflowError`**: Error runtime yang muncul akibat kedalaman rekursi melebihi batas memori stack.
- **Tipe Pengembalian (`: Int`, `: String`, dll.)**: Mendefinisikan tipe nilai yang dikembalikan fungsi rekursif.

## Example

###  code snipet 1

```kotlin
fun jumlahDigit(n: Int): Int {
    if (n == 0) {
        return 0
    }
    return (n % 10) + jumlahDigit(n / 10)
}

fun main() {
    println(jumlahDigit(1234))
}
```

Output:

```text
10
```

###  code snipet 2

```kotlin
fun pangkat(basis: Int, eksponen: Int): Int {
    if (eksponen == 0) {
        return 1
    }
    return basis * pangkat(basis, eksponen - 1)
}

fun main() {
    println(pangkat(2, 5))
}
```

Output:

```text
32
```

###  code snipet 3

```kotlin
fun hitungVokal(teks: String): Int {
    if (teks.isEmpty()) {
        return 0
    }
    val huruf = teks[0].lowercaseChar()
    val tambahan = if (huruf in "aiueo") 1 else 0
    return tambahan + hitungVokal(teks.substring(1))
}

fun main() {
    println(hitungVokal("Kotlin Dasar"))
}
```

Output:

```text
4
```

###  code snipet 4

```kotlin
fun fibonacci(n: Int): Int {
    if (n <= 1) {
        return n
    }
    return fibonacci(n - 1) + fibonacci(n - 2)
}

fun main() {
    println(fibonacci(7))
}
```

Output:

```text
13
```

###  code snipet 5

```kotlin
fun persiapanRoket(detik: Int) {
    if (detik == 0) {
        println("Luncur!")
    } else {
        println("Detik ke-$detik")
        persiapanRoket(detik - 1)
    }
}

fun main() {
    persiapanRoket(3)
}
```

Output:

```text
Detik ke-3
Detik ke-2
Detik ke-1
Luncur!
```

## Security and Privacy
- **Pencegahan Stack Overflow (DoS)**: Hindari menerima input pengguna secara langsung sebagai parameter kedalaman rekursi tanpa batas maksimum. Input besar dapat memicu `StackOverflowError` yang menjatuhkan aplikasi.
- **Validasi Base Case**: Pastikan kondisi berhenti selalu dapat dicapai dari semua jalur input untuk mencegah *infinite recursion*.
- **Manipulasi String Rekursif**: Pada rekursi yang memotong string (`substring`), string yang sangat panjang dapat menyebabkan konsumsi memori dan waktu berlebih.

## Technical Summary
- Setiap pemanggilan rekursif dialokasikan satu *stack frame* di memori hingga mencapai halting condition.
- Setelah base case tercapai, hasil dikembalikan secara berurutan ke pemanggil sebelumnya (proses *unwinding*).
- Rekursi tanpa optimasi (seperti Fibonacci naif) memiliki kompleksitas eksponensial \(O(2^n)\) karena perhitungan berulang.
- Untuk kasus sederhana yang berurutan (seperti hitung mundur), perulangan (`for`/`while`) lebih hemat memori dibanding rekursi.
- Rekursi lebih tepat digunakan pada struktur data bercabang/bersarang (seperti pohon/tree, graf, atau struktur folder).

## Spesifications
- **Bahasa**: Kotlin (Multiplatform: JVM, JS, Native).
- **Mekanisme Memori**: *Call Stack* per thread; ukuran default stack bergantung pada platform (JVM umumnya ~512KB–1MB).
- **Error Runtime**: `java.lang.StackOverflowError` (pada JVM) atau error serupa di target lain.
- **Fitur Terkait**: Kotlin mendukung modifier `tailrec` untuk optimasi *tail recursion* pada kasus tertentu.
- **Standar Input/Output**: `println()` untuk mencetak hasil ke konsol.

## Compability

| Aspek | Kotlin | Catatan Kompatibilitas |
|---|---|---|
| Eksekusi Rekursi Standar | Didukung penuh | Berjalan di JVM, JS, dan Native. |
| `StackOverflowError` | JVM: `java.lang.StackOverflowError` | Di JS dapat berupa `RangeError: Maximum call stack size exceeded`. |
| Optimasi Tail Call (`tailrec`) | Didukung via modifier `tailrec` | Hanya bekerja untuk pemanggilan rekursif di posisi terakhir (*tail position*). |
| Rekursi vs Loop | Keduanya tersedia | Loop lebih efisien untuk iterasi linear; rekursi lebih alami untuk struktur pohon. |
| Kedalaman Stack | Terbatas pada memori stack | Tidak cocok untuk rekursi sangat dalam tanpa optimasi tail call. |

## Reference

- W3Schools. (n.d.). *Kotlin recursion*. W3Schools. https://www.w3schools.com/kotlin/kotlin_recursion.php

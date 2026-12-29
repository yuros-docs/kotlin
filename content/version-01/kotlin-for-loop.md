---
date: 2026-12-27T09:00:00+07:00
title: "Kotlin for Loop"
group: "Kotlin"
sorts: 12
terms: "programing"
owner: Ghina Tsawab
description: "A guide to the for loop in Kotlin, covering its syntax, attributes, code examples, security considerations, and platform compatibility."
---

## General

Perulangan `for` digunakan untuk memproses elemen satu per satu, misalnya isi array, rentang nilai (*range*), string, atau koleksi. Di Kotlin, `for` dipasangkan dengan operator `in`.

```kotlin
for (item in kumpulanData) {
    // kode yang dijalankan untuk setiap item
}
```

Berbeda dari Java dan beberapa bahasa lain, Kotlin tidak memiliki `for` gaya tradisional seperti `for (i = 0; i < n; i++)`. Perulangan `for` di Kotlin selalu menelusuri sesuatu yang menyediakan *iterator*.

## Attribute

| Atribut | Fungsi | Contoh |
|---|---|---|
| `in` | Menentukan data yang ditelusuri | `for (x in data)` |
| `..` | Range yang mencakup nilai akhir | `1..5` menghasilkan 1 sampai 5 |
| `..<` | Range tanpa nilai akhir | `1..<5` menghasilkan 1 sampai 4 |
| `until` | Sama seperti `..<` dalam bentuk fungsi infix | `0 until 5` |
| `downTo` | Menghitung mundur | `5 downTo 1` |
| `step` | Menentukan besar lompatan (harus positif) | `0..10 step 2` |
| `indices` | Range indeks dari array atau list | `for (i in data.indices)` |
| `withIndex()` | Mengambil indeks sekaligus nilai | `for ((i, v) in data.withIndex())` |
| `break` | Menghentikan perulangan | `if (x == 3) break` |
| `continue` | Melompat ke iterasi berikutnya | `if (x == 3) continue` |

## Example

Berikut lima contoh penggunaan perulangan `for`.

###  code snipet 1

Menampilkan angka dari sebuah range.

```kotlin
fun main() {
    for (i in 1..5) {
        println("Pertemuan ke-$i")
    }
}
```

Output:

```
Pertemuan ke-1
Pertemuan ke-2
Pertemuan ke-3
Pertemuan ke-4
Pertemuan ke-5
```

###  code snipet 2

Hitung mundur dengan `downTo` dan `step`.

```kotlin
fun main() {
    for (i in 10 downTo 2 step 2) {
        print("$i ")
    }
}
```

Output:

```
10 8 6 4 2
```

###  code snipet 3

Menampilkan indeks dan isi array.

```kotlin
fun main() {
    val buah = arrayOf("Apel", "Mangga", "Jeruk")
    for ((index, nama) in buah.withIndex()) {
        println("${index + 1}. $nama")
    }
}
```

Output:

```
1. Apel
2. Mangga
3. Jeruk
```

###  code snipet 4

Menjumlahkan nilai dan menghitung rata-rata.

```kotlin
fun main() {
    val nilai = intArrayOf(80, 75, 90, 85)
    var total = 0
    for (n in nilai) {
        total += n
    }
    println("Total: $total")
    println("Rata-rata: ${total.toDouble() / nilai.size}")
}
```

Output:

```
Total: 330
Rata-rata: 82.5
```

###  code snipet 5

Perulangan bersarang untuk membuat segitiga.

```kotlin
fun main() {
    for (baris in 1..4) {
        for (kolom in 1..baris) {
            print("*")
        }
        println()
    }
}
```

Output:

```
*
**
***
****
```

## Security and Privacy

- **Batas indeks.** Gunakan `indices` atau iterasi elemen langsung agar tidak terjadi `IndexOutOfBoundsException`. Hindari `0..data.size`, karena indeks terakhir adalah `size - 1`.
- **Mengubah koleksi saat iterasi.** Menambah atau menghapus elemen list di dalam `for` dapat memicu `ConcurrentModificationException` (pada JVM). Gunakan `removeAll { }` atau buat list baru dengan `filter`.
- **Input dari pengguna.** Batasi jumlah iterasi yang ditentukan oleh input luar agar aplikasi tidak macet atau kehabisan sumber daya.
- **Data pribadi.** Jangan mencetak data sensitif (kata sandi, token, nomor identitas) ke log saat menelusuri data.
- **Overflow.** Penjumlahan dalam perulangan dapat melampaui batas `Int`. Gunakan `Long` untuk nilai yang besar.

## Technical Summary

- Secara konsep, `for` memanggil `iterator()` pada data, lalu mengulang `next()` selama `hasNext()` bernilai `true`.
- Tipe apa pun dapat dipakai dalam `for` jika menyediakan fungsi operator `iterator()`.
- Pada Kotlin/JVM, iterasi atas range bilangan bulat dan array umumnya dioptimalkan compiler menjadi perulangan berbasis indeks tanpa membuat objek iterator.
- Kompleksitas waktu satu perulangan adalah O(n). Perulangan bersarang dua tingkat umumnya O(n²).
- Variabel perulangan bersifat *read-only* (seperti `val`) dan hanya berlaku di dalam blok `for`.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Versi stabil terbaru | 2.5.0 (dirilis 2 Desember 2026) |
| Pengembang | JetBrains dan kontributor |
| Jenis konstruksi | *For-loop statement* (gaya *foreach*) |
| Sintaks | `for (variabel in ekspresi) { ... }` |
| Syarat tipe data | Memiliki operator `iterator()` |
| Ekstensi file | `.kt`, `.kts` |

## Compability

| Teknologi | Dukungan `for` | Catatan |
|---|---|---|
| Kotlin/JVM | Ya | Dapat menelusuri koleksi Java seperti `ArrayList` |
| Android | Ya | Melalui Kotlin/JVM |
| Kotlin/JS | Ya | Dikompilasi ke JavaScript |
| Kotlin/Native | Ya | Termasuk target iOS, Linux, macOS, dan Windows |
| Kotlin/Wasm | Ya | Berstatus stabil sejak Kotlin 2.5.0 |
| Kotlin Multiplatform | Ya | Dapat ditulis pada kode bersama (*common code*) |
| Operator `..<` | Ya | Stabil sejak Kotlin 1.9.0 |

## Reference

- Akhin, M., & Belyaev, M. (n.d.). *Kotlin language specification: Statements*. JetBrains. https://kotlinlang.org/spec/statements.html
- JetBrains. (n.d.). *Conditions and loops*. Kotlin Documentation. https://kotlinlang.org/docs/control-flow.html
- JetBrains. (n.d.). *Ranges and progressions*. Kotlin Documentation. https://kotlinlang.org/docs/ranges.html
- JetBrains. (n.d.). *Kotlin release process*. Kotlin Documentation. https://kotlinlang.org/docs/releases.html

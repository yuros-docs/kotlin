---
date: 2026-12-26T09:00:00+07:00
title: "Kotlin Break dan Continue"
group: "kotlin"
sorts: 7
terms: "programing"
owner: Nayla Farah Nursetyowati 
description: "Penjelasan dan contoh penggunaan break serta continue pada Kotlin"
---

## General

Kotlin menyediakan dua perintah untuk mengatur jalannya perulangan:

- `break` menghentikan perulangan.
- `continue` melewati putaran yang sedang berjalan dan lanjut ke putaran berikutnya.

## Attribute

| Atribut | Fungsi | Cakupan |
|---|---|---|
| `break` | Keluar dari loop | Loop terdekat |
| `continue` | Lanjut ke putaran berikutnya | Loop terdekat |
| `nama@` | Menandai sebuah loop | Ditulis di depan loop |
| `break@nama` | Keluar dari loop berlabel | Loop `nama` |
| `continue@nama` | Lanjut ke putaran berikutnya | Loop `nama` |

## Example

Semua contoh dikompilasi dan dijalankan dengan Kotlin 2.2.21 (JVM, Java 21). Snipet 1 dan 2 mengikuti contoh W3Schools, sedangkan snipet 3 sampai 5 adalah pengembangan.

###  code snipet 1

**Break pada perulangan `while`**

**Parafrase:** `break` dipakai untuk menghentikan perulangan sepenuhnya. Begitu dijalankan, program keluar dari loop dan melanjutkan ke baris setelahnya.

Pada contoh ini, perulangan berhenti saat `i` bernilai 4.

```kotlin
fun main() {
    var i = 0
    while (i < 10) {
        println(i)
        i++
        if (i == 4) {
            break
        }
    }
}
```

Output:

```text
0
1
2
3
```

Angka 4 sampai 9 tidak tercetak karena loop sudah berhenti.

###  code snipet 2

**Continue pada perulangan `while`**

**Parafrase:** `continue` hanya melewati satu putaran ketika kondisi tertentu terpenuhi, lalu perulangan berlanjut ke putaran berikutnya.

Pada contoh ini, nilai 4 dilewati. `i++` harus ditulis sebelum `continue`; jika tidak, `i` tetap 4 dan loop tidak pernah selesai.

```kotlin
fun main() {
    var i = 0
    while (i < 10) {
        if (i == 4) {
            i++
            continue
        }
        println(i)
        i++
    }
}
```

Output:

```text
0
1
2
3
5
6
7
8
9
```

Semua angka 0 sampai 9 tercetak kecuali 4.

###  code snipet 3

**Break pada perulangan `for` (pengembangan)**

Mencari buah pertama yang habis, lalu berhenti memeriksa.

```kotlin
fun main() {
    val stok = listOf("apel" to 5, "jeruk" to 0, "mangga" to 3)
    for ((buah, jumlah) in stok) {
        if (jumlah == 0) {
            println("$buah habis, berhenti memeriksa")
            break
        }
        println("$buah tersedia: $jumlah")
    }
}
```

Output:

```text
apel tersedia: 5
jeruk habis, berhenti memeriksa
```

`mangga` tidak diperiksa.

###  code snipet 4

**Continue pada perulangan `for` (pengembangan)**

Mencetak angka ganjil dengan melewati angka genap.

```kotlin
fun main() {
    for (angka in 1..7) {
        if (angka % 2 == 0) continue
        println("Ganjil: $angka")
    }
}
```

Output:

```text
Ganjil: 1
Ganjil: 3
Ganjil: 5
Ganjil: 7
```

Pada `for`, penghitung maju otomatis sehingga tidak perlu `i++`.

###  code snipet 5

**Break dan continue berlabel (pengembangan)**

Label seperti `luar@` menentukan loop mana yang dikendalikan pada perulangan bersarang.

```kotlin
fun main() {
    luar@ for (baris in 1..3) {
        for (kolom in 1..3) {
            if (kolom == 3) continue@luar
            if (baris == 3) break@luar
            println("baris=$baris kolom=$kolom")
        }
    }
    println("Selesai")
}
```

Output:

```text
baris=1 kolom=1
baris=1 kolom=2
baris=2 kolom=1
baris=2 kolom=2
Selesai
```

`continue@luar` pindah ke baris berikutnya, sedangkan `break@luar` menghentikan kedua loop.

## Security and Privacy

`break` dan `continue` hanya mengatur alur program dan tidak mengakses data, jaringan, atau berkas. Risiko yang perlu diperhatikan:

- Loop tanpa akhir akibat `continue` yang melewati pembaruan penghitung dapat menghabiskan CPU.
- `continue` atau `break` yang salah posisi dapat melewati langkah penting, misalnya validasi atau pencatatan log.
- Jangan mencetak data pribadi atau rahasia saat melakukan debugging di dalam loop.

## Technical Summary

- Keduanya adalah *jump expression* bertipe `Nothing`.
- Tanpa label, keduanya berlaku pada loop terdekat.
- `forEach` adalah fungsi, bukan loop. Untuk meniru `continue` di dalamnya, gunakan `return@forEach`.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Jenis fitur | Kontrol alur (*control flow*) |
| Kata kunci | `break`, `continue` |
| Loop yang didukung | `for`, `while`, `do..while` |
| Versi pengujian | Kotlin 2.2.21, OpenJDK 21 |

## Compability

| Teknologi | `break` / `continue` | Label pada loop |
|---|---|---|
| Kotlin | Ya | `break@nama` |
| Java | Ya | `break nama;` |
| JavaScript | Ya | `break nama;` |
| Rust | Ya | `break 'nama;` |
| C (C23) | Ya | Tidak ada |
| Python | Ya | Tidak ada |

Catatan: sejak Kotlin 2.2.0, `break` dan `continue` juga dapat dipakai di dalam lambda milik fungsi `inline` yang berada di dalam loop.

## Reference

- JetBrains. (n.d.). *Returns and jumps*. Kotlin Documentation. https://kotlinlang.org/docs/returns.html
- Kotlin. (n.d.). *Non-local break and continue* [Design proposal]. GitHub. https://github.com/Kotlin/KEEP/blob/master/proposals/break-continue-in-inline-lambdas.md
- W3Schools. (n.d.). *Kotlin break and continue*. https://www.w3schools.com/kotlin/kotlin_break.php

---
date: 2026-12-28T20:00:00+07:00
title: "Nested Loops"
group: "Kotlin"
sorts: 14
terms: "kotlin for loop"
owner: "Divania Choirunnisa"
description: "explains nested loops in Kotlin, including how inner and outer loops work, how to calculate loop iterations, and how to use nested loops to create multiplication tables."
---

## General
### Perulangan Bersarang (Nested Loops)
Perulangan di dalam perulangan disebut perulangan bersarang.

Sudah digunakan di halaman <u>Multidimensional Arrays<u>, untuk menelusuri baris dan kolom. Perulangan bersarang juga berguna untuk menggabungkan setiap nilai di satu array dengan nilai di array lain.

Semua perulangan dalam dijalankan untuk setiap perulangan luar. **Contoh, sebuah toko menjual kaos dengan 2 warna dan 3 ukuran:**
```
val colors = arrayOf("Red", "Blue")
val sizes = arrayOf("S", "M", "L")

for (color in colors) {
    for (size in sizes) {
        println("$color $size")
    }
}
```
Perulangan luar memilih warna. Lalu perulangan dalam menelusuri semua ukuran untuk warna tersebut. Pertama kamu dapat Merah dalam 3 ukuran, lalu Biru dalam 3 ukuran juga.

### Berapa Kali Perulangan Dalam Berjalan?
Perulangan luar berjalan 2 kali, satu kali untuk setiap warna. Setiap kali perulangan luar berjalan, perulangan dalam berjalan sebanyak 3 kali, satu kali untuk setiap ukuran.
Jadi total berjalannya perulangan dalam adalah 2 x 3 = 6. 6 kali.

Perhitungan perulangannya dapat dicek dengan variabel berikut:
```
val colors = arrayOf("Red", "Blue")
val sizes = arrayOf("S", "M", "L")

for (color in colors) {
    for (size in sizes) {
        count++
    }
}
println("The inner loop ran $count times")
```
### Tabel Perkalian
Perulangan bersarang juga berfungsi untuk mencetak baris dan kolom. Perulangan luar memilih baris, sedangkan perulangan dalam mencetak angka-angka pada baris tersebut.
**Contoh:**
```
val numbers = arrayOf(1,2,3)

for (row in numbers) {
    for (column in numbers) {
        print(row * column)
        print(" ")
    }
    println()
}
```
```print()``` berfungsi agar angka-angka tetap berada pada baris yang sama. ```println()``` yang tidak berisi apa-apa berfungsi untuk mengakhiri baris agar baris berikutnya dimulai pada baris baru.

## Attribute
Perulangan bersarang memungkinkan penggunaan perulangan di dalam perulangan lainnya. Teknik ini dapat digunakan untuk menelusuri baris dan kolom, menggabungkan nilai dari dua array, menghitung jumlah iterasi, serta mencetak tabel perkalian.

## Example
# Contoh Kode
###  code snipet 1 - Kode Perulangan Bersarang
Sebuah toko menjual 3 album LNGSHOT dengan 4 versi.
```
    val albums = arrayOf("SHOTCALLERS", "SWISH", "4SHOVILLE")
val versions = arrayOf("OHYUL VER", "RYUL VER", "WOOJIN VER", "LOUIS VER")

for (album in albums) {
    for (version in versions) {
        println("$album $version")
    }
}
```
###  code snipet 2 -Kode Perulangan Bersarang
Sebuah toko menjual casing handphone dengan 3 motif untuk 2 tipe handphone.
```
val motif = arrayOf("Polkadot", "Tulip", "Macan")
val hp = arrayOf("Vivo y05", "iPhone 18 pro max") 

for (mtf in motif) {
    for (hp in hp) {
        println("$mtf $hp")
    }
}
```
###  code snipet 3 - Kode perhitungan berapa kali perulangan dalam berjalan
Sebuah toko menjual 3 album LNGSHOT dengan 4 versi.
```
val albums = arrayOf("SHOTCALLERS", "SWISH", "4SHOVILLE")
val versions = arrayOf("OHYUL VER", "RYUL VER", "WOOJIN VER", "LOUIS VER")
var count = 0

for (album in albums) {
    for (version in versions) {
        count++
    }
}
println("$count kali perulangan dalam dijalankan ^^")
```
###  code snipet 4 - Kode perhitungan berapa kali perulangan dalam berjalan
Sebuah toko menjual casing handphone dengan 3 motif untuk 2 tipe handphone.
```
val motif = arrayOf("Polkadot", "Tulip", "Macan")
val hp = arrayOf("Vivo y05", "iPhone 18 pro max") 
var count = 0

for (mtf in motif) {
    for (hp in hp) {
        count++
    }
}
println("$count kali perulangan dalam dijalankan :3")
```
###  code snipet 5 - Tabel perkalian
```
val numbers = arrayOf(1, 21, 19, 20)
for (row in numbers) {
    for (column in numbers) {
        print(row * column)
        print (" ")
    }
    println()
}
```

## Security and Privacy

Tidak ada pembahasan khusus dalam halaman ini


## Technical Summary

Pada nested loops, perulangan dalam dijalankan setiap kali perulangan luar berjalan. Jumlah keseluruhan iterasi perulangan dalam diperoleh dengan mengalikan jumlah iterasi perulangan luar dengan jumlah iterasi perulangan dalam.

## Spesifications

Tidak ada pembahasan khusus dalam halaman ini

## Compability

| **Aspek** | **Keterangan** |
| ----------|--------------- |
| Sintaks | Kotlin `for loop` |
| Library tambahan | Tidak diperlukan |

Perulangan bersarang (nested loops) tetap kompatibel dengan sintaks dasar tanpa perlu library tambahan.

## Reference

W3Schools. (n.d.). *Kotlin for nested loops*. https://www.w3schools.com/kotlin/kotlin_for_loop_nested.php

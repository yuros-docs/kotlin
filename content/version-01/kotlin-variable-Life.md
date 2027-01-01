---
date: 2026-12-28T09:00:00+07:00
title: "Kotlin Variables Real-Life Examples"
group: "Kotlin"
sorts: 46
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Using Kotlin variables in simple, everyday scenarios"
---
## General
Contoh latihan sering memakai nama variabel pendek seperti `x` atau `y` agar ringkas. Pada program sungguhan, variabel menyimpan data nyata, sehingga namanya sebaiknya menjelaskan isinya, misalnya `namaAnggota` atau `totalDenda`.

Dengan variabel, program dapat mengingat nilai, menghitung nilai baru, lalu menampilkan hasilnya.
## Attribute
| Atribut | Fungsi | Contoh |
|---|---|---|
| `val` | Variabel yang nilainya tidak dapat diganti | `val nama = "Alya"` |
| `var` | Variabel yang nilainya dapat diubah | `var poin = 0` |
| `=` | Memberi atau memperbarui nilai | `poin = poin + 10` |
| `+` | Menjumlahkan angka atau menggabungkan teks | `"Poin: " + poin` |
| `println()` | Menampilkan output lalu pindah baris | `println(poin)` |
## Example
### code snippet 1: Profil pemain
Variabel dapat menyimpan data pemain. Nama tetap, sedangkan level dan poin berubah setelah pemain menang.
```kotlin
fun main() {
    val namaPemain = "Alya"
    var level = 1
    var poin = 0
    // Alya memenangkan satu ronde
    poin = poin + 100
    level = level + 1
    println("Pemain: " + namaPemain)
    println("Level: " + level)
    println("Poin: " + poin)
}
```
Output:
```text
Pemain: Alya
Level: 2
Poin: 100
```
### code snippet 2: Perbedaan val dan var
Gunakan `val` untuk data yang tetap dan `var` untuk data yang akan berubah.
```kotlin
fun main() {
    val judulBuku = "Dasar Katalogisasi"
    var stok = 5
    stok = stok - 1   // satu buku dipinjam
    println("Judul: " + judulBuku)
    println("Sisa stok: " + stok)
}
```
Output:
```text
Judul: Dasar Katalogisasi
Sisa stok: 4
```
### code snippet 3: Memperbarui nilai
Pada `poin = poin + 10`, bagian kanan dihitung lebih dulu memakai nilai lama, lalu hasilnya disimpan kembali ke `poin`.
```kotlin
fun main() {
    var poin = 50
    println("Poin awal: " + poin)
    poin = poin + 10
    println("Poin baru: " + poin)
}
```
Output:
```text
Poin awal: 50
Poin baru: 60
```
### code snippet 4: Total belanja
Variabel dipakai untuk menyimpan data, menghitungnya, lalu menampilkan hasil. Semua nilai di sini tidak berubah setelah dibuat, sehingga memakai `val`.
```kotlin
fun main() {
    val barang = "Pulpen"
    val harga = 3000
    val jumlah = 4
    val total = harga * jumlah
    println("Barang: " + barang)
    println("Jumlah: " + jumlah)
    println("Total harga: " + total)
}
```
Output:
```text
Barang: Pulpen
Jumlah: 4
Total harga: 12000
```
### code snippet 5: Suhu sepanjang hari
Nilai `var` dapat diubah berkali-kali selama program berjalan.
```kotlin
fun main() {
    var suhu = 24
    println("Pagi: " + suhu + " derajat")
    suhu = suhu + 8
    println("Siang: " + suhu + " derajat")
    suhu = suhu - 6
    println("Malam: " + suhu + " derajat")
}
```
Output:
```text
Pagi: 24 derajat
Siang: 32 derajat
Malam: 26 derajat
```
## Security and Privacy
Variabel tidak otomatis melindungi data. `val` hanya mencegah variabel diisi ulang, bukan mengenkripsi isinya. Hindari menulis kata sandi atau kunci API langsung di kode, dan jangan mencetak data pribadi ke log.
## Technical Summary
- Tipe data dapat ditebak otomatis oleh Kotlin (*type inference*), misalnya `var poin = 0` bertipe `Int`.
- Tipe variabel `var` tidak dapat diganti: variabel `Int` tidak bisa diisi teks.
- Mengisi ulang variabel `val` menyebabkan error saat kompilasi.
- Objek yang disimpan dalam `val` masih bisa berubah isinya, contohnya `MutableList`.
## Spesifications
Variabel adalah bagian dari bahasa Kotlin, bukan teknologi terpisah. Kotlin bertipe statis, dan contoh di atas memakai `fun main()` sebagai titik awal program.
## Compability
| Teknologi | Keterangan |
|---|---|
| Java (JVM) | Kotlin dapat dipakai bersama kode Java |
| Android | Didukung resmi untuk pengembangan aplikasi |
| JavaScript | Melalui Kotlin/JS |
| Native (misalnya iOS) | Melalui Kotlin/Native |
## Reference
- W3Schools. (n.d.). *Kotlin variables real-life examples*. Retrieved December 28, 2026, from https://www.w3schools.com/kotlin/kotlin_variables_reallife.php

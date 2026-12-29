---
date: 2026-12-30T00:13:00+07:00
title: "HTML Elements Code Challenge"
group: "HTML"
sorts: 28
terms: "programing"
owner: Ayu Kamila
description: "Understanding HTML elements, including opening tags, closing tags, and empty elements such as br and hr, with practical code examples." 
---

## General
Dalam pemrograman, statement merupakan intruksi yang diberikan kepada komputer untuk dijalankan. Sebuah program biasanya tersusun dari satu atau beberapa statement yang mengatur tindakan apa saja yang harus dilakukan oleh komputer. 
Pada Kotlin, intruksi ditulis didalam fungsi main(). Ketika program dijalankan, statement yang berada di dalam fungsi tersebut akan dieksekusi. 

### Satu Statement
  Program Kotlin dapat dimulai dengan satu statement sederhana. Misalnya, fungsi println() digunakan untuk menampilkan teks ke layar.
``` 
fun main() {
    println("Belajar Kotlin itu menyenangkan!")
}
``` 
Pada kode tersebut, println("Belajar Kotlin itu menyenangkan!") merupakan satu statement. Saat program dijalankan, teks tersebut akan ditampilkan.

### Banyak Statement
Program umumnya tidak hanya memiliki satu instruksi. Kita dapat menuliskan beberapa statement untuk menjalankan beberapa perintah sekaligus.
Setiap statement biasanya ditempatkan pada baris tersendiri. Kotlin akan menjalankannya secara berurutan, dimulai dari instruksi paling atas hingga paling bawah.
```
fun main() {
    println("Selamat pagi!")
    println("Selamat datang.")
    println("Mari belajar Kotlin.")
}
```
Dalam contoh tersebut, terdapat tiga statement. Program akan menampilkan "Selamat pagi!" terlebih dahulu, dilanjutkan dengan "Selamat datang.", kemudian "Mari belajar Kotlin.".

### Penggunaan Titik Koma
Berbeda dari beberapa bahasa pemrograman lain yang mengharuskan setiap statement diakhiri titik koma (;), Kotlin tidak mewajibkan penggunaan tanda tersebut.
Pada Kotlin, pergantian baris umumnya sudah menandakan bahwa sebuah statement telah selesai. Karena itu, menulis satu statement pada setiap baris membuat kode lebih mudah dibaca.
Dua statement yang ditulis berdampingan dalam satu baris tanpa pemisah dapat menyebabkan kesalahan sintaks.
Contoh penulisan yang keliru:
```
fun main() {
    println("Halo") println("Dunia")
}
```
Kode tersebut tidak dapat dijalankan dengan benar karena Kotlin tidak mengenali batas antara kedua statement.
Titik koma tetap boleh digunakan untuk memisahkan dua statement dalam satu baris. Namun, cara ini tidak umum digunakan dalam penulisan Kotlin sehari-hari.
```
fun main() {
    println("Halo"); println("Dunia")
}
```

## Attribute
- Satu Statement
- Banyak Statement
- Penggunaan Titik Koma

## Example
###  code snipet 1: Menampilkan Satu Pesan
Contoh ini memperlihatkan program Kotlin yang hanya memiliki satu statement untuk menampilkan sebuah kalimat.
```
fun main() {
    println("Halo, Kotlin!")
}
```
**Output:**
```
Halo, Kotlin!
```
**Penjelasan:** println() merupakan statement yang bertugas menampilkan teks ke layar. Karena hanya ada satu instruksi, program akan menampilkan satu kalimat saja.

###  code snipet 2: Menampilkan Beberapa Pesan
Beberapa statement dapat ditulis secara berurutan. Setiap instruksi akan dijalankan sesuai letaknya di dalam program.
```
fun main() {
    println("Nama: Ayu")
    println("Program Studi: Ilmu Perpustakaan")
    println("Universitas: UIN Jakarta")
}
```
**Output:**
```
Nama: Ayu
Program Studi: Ilmu Perpustakaan
Universitas: UIN Jakarta
```
**Penjelasan:** Program memiliki tiga statement println(). Hasilnya ditampilkan satu per satu mengikuti urutan penulisan kode.

###  code snipet 3: Menghitung Dua Angka
Statement tidak hanya digunakan untuk menampilkan teks, tetapi juga dapat menjalankan operasi perhitungan dan menampilkan hasilnya.
```
fun main() {
    val angkaPertama = 10
    val angkaKedua = 5
    val hasil = angkaPertama + angkaKedua

    println("Hasil penjumlahan: $hasil")
}
```
**Output:**
```
Hasil penjumlahan: 15
```
**Penjelasan:** Program menjalankan beberapa statement secara berurutan. Pertama, nilai dua variabel dibuat. Berikutnya, kedua nilai dijumlahkan dan disimpan ke dalam variabel hasil. Terakhir, hasil perhitungan ditampilkan.

###  code snipet 4: Penulisan Statement pada Baris Terpisah
Kotlin tidak mengharuskan titik koma pada akhir setiap instruksi. Pemisahan baris sudah cukup untuk membedakan statement.
```
fun main() {
    val nama = "Ayu"
    val umur = 20

    println("Nama saya $nama")
    println("Umur saya $umur tahun")
}
```
**Output:**
```
Nama saya Ayu
Umur saya 20 tahun
```
**Penjelasan:** Setiap instruksi ditulis pada baris yang berbeda tanpa tanda titik koma. Kotlin dapat mengenali masing-masing statement dan menjalankannya secara berurutan.

###  code snipet 5: Dua Statement dalam Satu Baris dengan Titik Koma
Walaupun tidak diwajibkan, Kotlin memperbolehkan penggunaan titik koma untuk memisahkan beberapa statement yang ditulis dalam satu baris.
```
fun main() {
    println("Selamat datang"); println("Selamat belajar Kotlin")
}
```
**Output:**
```
Selamat datang
Selamat belajar Kotlin
```
**Penjelasan:** Tanda titik koma memisahkan statement pertama dan kedua sehingga keduanya dapat dikenali sebagai instruksi yang berbeda. Meskipun diperbolehkan, penulisan satu statement per baris lebih disarankan agar kode mudah dibaca.

## Security and Privacy
Statement biasa tidak membawa risiko khusus, tetapi hindari mencetak data sensitif seperti kata sandi atau token dengan println karena keluaran program sering tersimpan di log. Menulis satu statement per baris juga memudahkan peninjauan kode (code review), sehingga kesalahan lebih cepat terlihat.

## Technical Summary
Statement adalah instruksi dalam program yang akan dijalankan oleh komputer. Program Kotlin dapat terdiri dari satu atau banyak statement. Beberapa statement umumnya ditulis pada baris yang berbeda. Kotlin menjalankan statement sesuai urutan penulisannya. Titik koma (;) tidak wajib digunakan pada akhir statement. Titik koma boleh dipakai untuk memisahkan dua statement dalam satu baris, tetapi penulisan tersebut tidak umum digunakan.

## Spesifications
Bahasa: Kotlin. Titik masuk program: fungsi fun main(). Pemisah statement: akhir baris, atau titik koma bila beberapa statement berada di satu baris.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Java dan C# |	Mewajibkan titik koma di akhir statement, sedangkan Kotlin tidak. |
| Kotlin/JVM, Kotlin/JS, Kotlin/Native | Aturan statement sama pada semua target kompilasi. |
| Kotlin Playground |	Bisa dipakai untuk mencoba contoh tanpa instalasi. |

## Reference
- W3Schools. (n.d.). Kotlin Statements. https://www.w3schools.com/kotlin/kotlin_statements.php 

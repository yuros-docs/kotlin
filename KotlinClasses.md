---
date: 2026-12-24T09:00:00+07:00
title: "Kotlin Classes and Objects"
group: "Kotlin"
sorts: 61
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi dasar class dan object dalam Kotlin, meliputi pembuatan class, property, pembuatan objek, dan penggunaan beberapa objek dari satu class."
---

## General

Dalam Kotlin, class dan object merupakan bagian penting dari pemrograman. Class dapat dipahami sebagai cetak biru (*blueprint*) yang menjadi dasar untuk membuat objek. Class menentukan data atau karakteristik yang dimiliki objek melalui *property*, serta dapat menjadi tempat untuk mendefinisikan fungsi yang berkaitan dengan objek tersebut.

Sebagai gambaran, sebuah mobil di dunia nyata merupakan objek yang mempunyai karakteristik seperti merek, berat, dan warna. Mobil juga dapat melakukan tindakan, misalnya berjalan dan mengerem. Dalam program, karakteristik dan perilaku tersebut dapat direpresentasikan melalui class.

Class dibuat menggunakan kata kunci `class`, kemudian diikuti nama class. Nama class umumnya diawali huruf kapital agar kode lebih mudah dibaca dan diatur. Setelah class didefinisikan, programmer dapat membuat satu atau lebih objek berdasarkan class tersebut.

Objek dibuat dengan memanggil nama class dan tanda kurung. Property milik objek dapat diakses atau diubah menggunakan notasi titik (`.`). Setiap objek yang dibuat dari class yang sama mempunyai nilai property masing-masing.

## Attribute

| Attribute | Description |
|---|---|
| Class | Cetak biru yang digunakan sebagai dasar pembuatan objek. |
| Object | Bentuk nyata atau instance yang dibuat berdasarkan sebuah class. |
| `class` keyword | Kata kunci Kotlin untuk mendeklarasikan sebuah class. |
| Class name | Nama class; umumnya diawali huruf kapital agar mudah dikenali. |
| Property | Variabel yang menjadi bagian dari class dan menyimpan informasi tentang objek. |
| Object creation | Proses membuat objek dengan memanggil nama class diikuti tanda kurung. |
| Dot notation (`.`) | Notasi titik untuk mengakses atau mengubah property milik objek. |
| Multiple objects | Beberapa objek yang dibuat dari satu class; setiap objek dapat memiliki nilai property sendiri. |

## Example

Berikut lima contoh sederhana yang dibuat berbeda dari contoh pada sumber. Setiap contoh menunjukkan konsep class dan object dalam situasi yang mudah dipahami.

### code snipet 1

**Membuat class sederhana**

```kotlin
class Book {
    var title = "Cerita Kotlin"
    var page = 100
}

fun main() {
    val myBook = Book()
    println(myBook.title)
    println(myBook.page)
}
```

**Penjelasan:** Class `Book` memiliki property `title` dan `page`. Objek `myBook` dibuat dari class tersebut, lalu property-nya ditampilkan.

### code snipet 2

**Mengubah nilai property objek**

```kotlin
class Plant {
    var name = ""
    var height = 0
}

fun main() {
    val flower = Plant()
    flower.name = "Mawar"
    flower.height = 25

    println(flower.name)
    println(flower.height)
}
```

**Penjelasan:** Objek `flower` dibuat dari class `Plant`. Nilai property `name` dan `height` kemudian diisi menggunakan notasi titik.

### code snipet 3

**Membuat dua objek dari class yang sama**

```kotlin
class Pet {
    var name = ""
}

fun main() {
    val petOne = Pet()
    petOne.name = "Milo"

    val petTwo = Pet()
    petTwo.name = "Luna"

    println(petOne.name)
    println(petTwo.name)
}
```

**Penjelasan:** `petOne` dan `petTwo` berasal dari class `Pet` yang sama, tetapi masing-masing mempunyai nilai `name` yang berbeda.

### code snipet 4

**Class dengan beberapa property**

```kotlin
class Laptop {
    var brand = ""
    var color = ""
    var price = 0
}

fun main() {
    val device = Laptop()
    device.brand = "Acer"
    device.color = "Silver"
    device.price = 7000000

    println(device.brand)
    println(device.color)
    println(device.price)
}
```

**Penjelasan:** Class `Laptop` menyimpan beberapa informasi. Objek `device` digunakan untuk mengisi dan menampilkan seluruh property tersebut.

### code snipet 5

**Membuat beberapa objek dengan data berbeda**

```kotlin
class Student {
    var name = ""
    var score = 0
}

fun main() {
    val studentA = Student()
    studentA.name = "Nadia"
    studentA.score = 90

    val studentB = Student()
    studentB.name = "Rafi"
    studentB.score = 85

    println("${studentA.name}: ${studentA.score}")
    println("${studentB.name}: ${studentB.score}")
}
```

**Penjelasan:** Satu class `Student` digunakan untuk membuat dua objek. Masing-masing objek menyimpan nama dan nilai yang berbeda.

## Security and Privacy

Class dan object pada Kotlin merupakan cara untuk menyusun data dalam program, bukan mekanisme keamanan yang otomatis melindungi informasi. Jika property menyimpan data pribadi atau rahasia, programmer perlu mempertimbangkan cara data tersebut diakses, digunakan, dan ditampilkan.

- **Batasi akses data:** Jangan memberikan akses yang lebih luas daripada yang dibutuhkan. Dalam Kotlin, visibilitas property dapat diatur menggunakan modifier seperti `private`.
- **Validasi nilai:** Periksa data sebelum menyimpannya ke property, terutama jika data berasal dari masukan pengguna.
- **Hindari menampilkan data rahasia:** Jangan mencetak kata sandi, token, atau informasi pribadi ke layar maupun log.
- **Pahami cakupan perlindungan:** Penggunaan class saja tidak mengenkripsi data dan tidak menggantikan autentikasi atau otorisasi aplikasi.

## Technical Summary

Class Kotlin dideklarasikan menggunakan kata kunci `class` dan menjadi dasar pembuatan objek. Property didefinisikan di dalam class untuk menyimpan informasi. Objek dibuat dengan memanggil nama class, kemudian property-nya dapat diakses atau diubah melalui notasi titik.

Satu class dapat digunakan untuk membuat banyak objek. Meskipun objek-objek tersebut berasal dari cetak biru yang sama, setiap objek dapat menyimpan nilai property yang berbeda.

Contoh pola dasar:

```kotlin
class NamaClass {
    var informasi = ""
}

fun main() {
    val objek = NamaClass()
    objek.informasi = "Contoh data"
    println(objek.informasi)
}
```

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | Kotlin |
| Deklarasi class | Menggunakan kata kunci `class` |
| Penamaan class | Disarankan diawali huruf kapital |
| Anggota data | Property yang dideklarasikan di dalam class |
| Pembuatan objek | Memanggil nama class dengan tanda kurung, misalnya `NamaClass()` |
| Akses property | Menggunakan notasi titik (`objek.property`) |
| Jumlah objek | Satu class dapat digunakan untuk membuat banyak objek |

## Compability

Class dan object merupakan fitur dasar bahasa Kotlin. Penggunaannya dapat diterapkan pada target yang didukung Kotlin. Interaksi dengan teknologi tertentu bergantung pada target kompilasi dan lingkungan aplikasinya.

| Teknologi atau Platform | Kompatibilitas |
|---|---|
| Kotlin/JVM | Class Kotlin dapat dikompilasi menjadi bytecode untuk dijalankan pada Java Virtual Machine. |
| Java | Kotlin/JVM mendukung interoperabilitas dengan Java sehingga class Kotlin dapat digunakan bersama kode dan library Java. |
| Android | Class dapat digunakan untuk menyusun model data dan bagian logika aplikasi Android yang ditulis dengan Kotlin. |
| Kotlin/JS | Class Kotlin dapat digunakan pada proyek yang dikompilasi ke JavaScript, sesuai dukungan Kotlin/JS. |
| Kotlin/Native | Class dapat digunakan pada target native yang didukung Kotlin/Native. |
| Kotlin Multiplatform | Class dapat ditulis dalam source set bersama apabila fitur dan API yang digunakan tersedia pada target terkait. |

## Reference

W3Schools. (n.d.). *Kotlin classes*. https://www.w3schools.com/kotlin/kotlin_classes.php

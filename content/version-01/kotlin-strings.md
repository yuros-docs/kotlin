---
date: 2026-12-27T09:00:00+07:00
title: "Kotlin Strings"
group: "Kotlin"
sorts: 39
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "Introduction to Strings in Kotlin: character access, length, functions, comparison, searching, concatenation, and string templates."
---

## General

*String* digunakan untuk menyimpan teks. 

Sebuah *string* mengandung kumpulan karakter yang diapit oleh tanda kutip ganda (`"`):

**Contoh**
```kotlin
var greeting = "Hello"
```

Tidak seperti bahasa pemrograman Java, kamu tidak wajib untuk menuliskan tipe data `String` secara eksplisit. Kotlin dapat mengenali bahwa variabel `greeting` di atas adalah sebuah *string* karena nilainya berada di dalam tanda kutip ganda.

Namun, sama seperti tipe data lainnya, kamu juga bisa menentukan tipe datanya secara eksplisit jika diinginkan:

**Contoh**
```kotlin
var greeting: String = "Hello"
```

> **Catatan:** Jika kamu ingin membuat variabel *string* tanpa langsung memberikan nilai (nilainya baru diisi belakangan), kamu **wajib** menentukan tipe datanya saat mendeklarasikan variabel.

**Contoh yang benar:**
```kotlin
var name: String
name = "John"
println(name)
```

**Contoh yang akan menghasilkan error:**
```kotlin
var name
name = "John"
println(name)
```


### Mengakses Karakter dalam String

Untuk mengakses karakter (elemen) tertentu pada sebuah *string*, gunakan nomor indeks di dalam tanda kurung siku (`[]`).

Indeks *string* di Kotlin selalu dimulai dari 0. Pada contoh berikut, kita mengakses elemen pertama dan ketiga dari variabel `txt`:

**Contoh**
```kotlin
var txt = "Hello World"
println(txt[0]) // first element (H)
println(txt[2]) // third element (l)
```

>`[0]` adalah elemen pertama, `[1]` elemen kedua, `[2]` elemen ketiga, dan seterusnya.


### Panjang String

Di Kotlin, *string* merupakan sebuah objek, yang mengandung properti dan fungsi yang dapat melakukan berbagai operasi. Kamu bisa memanggilnya dengan menambahkan tanda titik (`.`) setelah nama variabel *string*. Sebagai contoh, untuk mengetahui panjang (jumlah karakter) suatu *string*, gunakan properti `length`:

**Contoh**
```kotlin
var txt = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
println("The length of the txt string is: " + txt.length)
```


### Fungsi String

Tersedia banyak fungsi bawaan untuk *string*, misalnya `uppercase()` dan `lowercase()`:

**Contoh**
```kotlin
var txt = "Hello World"
println(txt.uppercase())   // Outputs "HELLO WORLD"
println(txt.lowercase())   // Outputs "hello world"
```


### Membandingkan String

Fungsi `compareTo(string)` digunakan untuk membandingkan dua buah *string* dan akan mengembalikan nilai `0` jika keduanya sama persis:

```kotlin
var txt1 = "Hello World"
var txt2 = "Hello World"
println(txt1.compareTo(txt2))  // Outputs 0 (they are equal)
```


### Mencari Teks di dalam String (Finding a String in a String)

Fungsi `indexOf()` mengembalikan nomor indeks (posisi) berdasarkan kemunculan pertama dari teks yang dicari di dalam sebuah *string* (termasuk spasi):

**Contoh**
```kotlin
var txt = "Please locate where 'locate' occurs!"
println(txt.indexOf("locate"))  // Output: 7
```

>Ingat bahwa Kotlin menghitung posisi dari nol. `0` adalah posisi pertama, `1` posisi kedua, `2` posisi ketiga, dan seterusnya...


### Tanda Kutip di dalam String

Untuk menyertakan tanda kutip di dalam sebuah *string*, gunakan tanda kutip tunggal (`'`):

**Contoh**
```kotlin
var txt1 = "It's alright"
var txt2 = "That's great"
```


### Menggabungkan String

Operator `+` dapat digunakan diantara dua buah *string* untuk menggabungkan keduanya, menghasilkan *string* baru. Proses ini disebut 'concatenation':

**Contoh**
```kotlin
var firstName = "John"
var lastName = "Doe"
println(firstName + " " + lastName)
```

>Perhatikan bahwa telah ditambahkan spasi (`" "`) di antara `firstName` dan `lastName` agar kedua nama terpisah pada output.

Kamu juga bisa memakai fungsi `plus()` untuk menggabungkan dua buah *string*:

**Contoh**
```kotlin
var firstName = "John "
var lastName = "Doe"
println(firstName.plus(lastName))
```


### String Templates / Interpolasi

Sebagai alternatif dari *concatenation*, Kamu juga dapat menggunakan *string templates* yang memudahkan kita menyisipkan variabel dan ekspresi langsung ke dalam *string*.

Cukup panggil nama variabel dengan diawali simbol `$`:

**Contoh**
```kotlin
var firstName = "John"
var lastName = "Doe"
println("My name is $firstName $lastName")
```

>"String Template" merupakan fitur populer pada Kotlin, karena mengurangi jumlah baris kode. Sebagai contoh, kamu tidak perlu menuliskan spasi diantara `firstName` dan `lastName`, seperti yang ada pada contoh *concatenation*.

Kamu juga bisa memasukkan sebuah ekspresi (kode yang menghasilkan nilai, seperti `name.length`) ke dalam *string* dengan mengapitnya menggunakan tanda kurung kurawal `{}` setelah simbol `$`:

**Contoh**
```kotlin
val name = "John"
println("$name has ${name.length} letters")
```

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | Kotlin |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | Operators |
| Materi lanjutan | Booleans |
| Tags | -- |

## Example

### Code Snippet 1: Mengakses Karakter Pertama dan Terakhir
```kotlin
fun main() {
    val kota = "Jakarta"
    val karakterPertama = kota[0]
    val karakterTerakhir = kota[kota.length - 1]
    println("Huruf pertama: $karakterPertama")
    println("Huruf terakhir: $karakterTerakhir")
}
```
**Output:**
```text
Huruf pertama: J
Huruf terakhir: a
```

### Code Snippet 2: Mengubah Format Huruf & Menghitung Panjang
```kotlin
fun main() {
    val judul = "Belajar Algoritma"
    println(judul.uppercase())
    println(judul.lowercase())
    println("Total karakter: ${judul.length}")
}
```
**Output:**
```text
BELAJAR ALGORITMA
belajar algoritma
Total karakter: 17
```

### Code Snippet 3: Mencari Posisi Kata dengan `indexOf()`
```kotlin
fun main() {
    val kalimat = "Hari ini cuaca sangat cerah di kota ini"
    val posisi = kalimat.indexOf("cerah")
    println("Kata 'cerah' ditemukan pada indeks: $posisi")
}
```
**Output:**
```text
Kata 'cerah' ditemukan pada indeks: 22
```

### Code Snippet 4: Membandingkan Dua String
```kotlin
fun main() {
    val passwordAsli = "Kotlin2026"
    val inputUser = "Kotlin2026"
    val hasil = passwordAsli.compareTo(inputUser)
    println("Hasil perbandingan: $hasil")
}
```
**Output:**
```text
Hasil perbandingan: 0
```

### Code Snippet 5: Gabungan String Concatenation, `plus()`, dan String Template
```kotlin
fun main() {
    val depan = "Rukia"
    val belakang = "Kuchiki"
    val namaLengkap = depan.plus(" ").plus(belakang)
    println("Halo, $namaLengkap! Panjang namamu ${namaLengkap.length} karakter.")
}
```
**Output:**
```text
Halo, Rukia Kuchiki! Panjang namamu 13 karakter.
```

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *Kotlin strings*. Retrieved December 27, 2026, from https://www.w3schools.com/kotlin/kotlin_strings.php

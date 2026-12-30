---
date: 2026-12-24T09:00:00+07:00
title: "Kotlin Functions"
group: "Kotlin"
sorts: 17
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi dasar fungsi dalam bahasa pemrograman Kotlin, meliputi pengertian, atribut, parameter, nilai balik, contoh penggunaan, keamanan, dan kompatibilitas."
---

## General

Function atau fungsi dalam Kotlin adalah sekumpulan instruksi yang disusun untuk menjalankan tugas tertentu. Kode di dalam fungsi dieksekusi ketika fungsi tersebut dipanggil.

Fungsi membantu programmer membagi program menjadi bagian-bagian kecil dengan tugas yang jelas. Kode yang sama dapat digunakan kembali tanpa harus menulis instruksi berulang kali.

Kotlin menggunakan kata kunci `fun` untuk mendeklarasikan fungsi. Sebuah fungsi dapat dibuat tanpa parameter maupun dengan satu atau beberapa parameter. Fungsi juga dapat menghasilkan nilai keluaran (*return value*) yang dapat disimpan atau digunakan oleh bagian program lainnya.

Kotlin menyediakan fungsi bawaan, misalnya `println()` untuk menampilkan informasi ke layar. Programmer juga dapat membuat fungsi sendiri sesuai kebutuhan aplikasi.

## Attribute

| Attribute | Description |
|---|---|
| `fun` | Kata kunci untuk mendeklarasikan fungsi di Kotlin. |
| Function name | Nama yang digunakan untuk mengenali dan memanggil fungsi. |
| Parameter | Variabel pada deklarasi fungsi untuk menerima data masukan. |
| Argument | Nilai yang dikirimkan ketika fungsi dipanggil. |
| Parameter type | Jenis data yang diterima parameter, misalnya `Int` atau `String`. |
| Return type | Jenis data yang dihasilkan fungsi. Jika tidak menghasilkan nilai, fungsi umumnya menggunakan `Unit` secara implisit. |
| `return` | Kata kunci untuk mengembalikan hasil fungsi kepada pemanggilnya. |
| Function call | Pernyataan yang menjalankan fungsi dengan menuliskan nama fungsi dan tanda kurung. |
| Expression body | Bentuk ringkas fungsi yang menggunakan tanda `=` untuk menghasilkan suatu ekspresi. |
| Predefined function | Fungsi yang sudah tersedia di Kotlin atau pustakanya, seperti `println()`. |

## Example

Berikut lima contoh sederhana Kotlin Functions. Contoh-contoh ini dibuat berbeda dari potongan kode pada sumber.

### code snipet 1

**Fungsi tanpa parameter**

```kotlin
fun showMessage() {
    println("Selamat belajar Kotlin!")
}

fun main() {
    showMessage()
}
```

**Penjelasan:** `showMessage()` merupakan fungsi tanpa parameter. Fungsi tersebut dipanggil dari `main()` untuk menampilkan pesan.

### code snipet 2

**Fungsi dengan satu parameter**

```kotlin
fun greet(name: String) {
    println("Halo, $name!")
}

fun main() {
    greet("Rina")
}
```

**Penjelasan:** Parameter `name` bertipe `String` menerima argumen `"Rina"`, lalu nilainya digunakan untuk membuat pesan sapaan.

### code snipet 3

**Fungsi dengan lebih dari satu parameter**

```kotlin
fun printProduct(item: String, price: Int) {
    println("$item seharga Rp$price")
}

fun main() {
    printProduct("Buku", 15000)
}
```

**Penjelasan:** Fungsi `printProduct()` menerima dua parameter, yaitu nama barang dan harga. Argumen diberikan sesuai urutan dan tipe parameter.

### code snipet 4

**Fungsi yang mengembalikan nilai**

```kotlin
fun calculateArea(length: Int, width: Int): Int {
    return length * width
}

fun main() {
    val area = calculateArea(5, 3)
    println("Luas: $area")
}
```

**Penjelasan:** Fungsi `calculateArea()` menerima dua bilangan bulat dan mengembalikan hasil perkaliannya sebagai nilai bertipe `Int`. Hasilnya disimpan dalam variabel `area`.

### code snipet 5

**Fungsi dengan sintaks ringkas**

```kotlin
fun doubleNumber(number: Int) = number * 2

fun main() {
    println(doubleNumber(6))
}
```

**Penjelasan:** Fungsi `doubleNumber()` menggunakan expression body, yaitu bentuk ringkas dengan tanda `=`. Kotlin dapat menyimpulkan tipe hasil dari ekspresi `number * 2`.

## Security and Privacy

Fungsi Kotlin tidak otomatis menyediakan perlindungan keamanan atau privasi. Dampaknya bergantung pada tugas yang dijalankan fungsi dan data yang diterimanya. Beberapa hal yang perlu diperhatikan:

- **Validasi masukan:** Periksa parameter yang diterima, terutama jika nilainya berasal dari pengguna atau sumber luar.
- **Perlindungan data sensitif:** Hindari menampilkan kata sandi, token, atau informasi pribadi melalui `println()` maupun log aplikasi.
- **Pembatasan akses:** Atur visibilitas fungsi sesuai kebutuhan agar fungsi internal tidak dapat diakses secara luas tanpa alasan.
- **Penanganan kesalahan:** Tangani kondisi tidak valid dan kegagalan dengan tepat agar informasi internal aplikasi tidak bocor melalui pesan kesalahan.
- **Penggunaan data secara aman:** Jangan menganggap parameter selalu tepercaya. Periksa data sebelum menggunakannya untuk operasi penting.

## Technical Summary

Fungsi Kotlin merupakan unit kode yang dapat dipanggil untuk menjalankan tugas tertentu. Fungsi dideklarasikan menggunakan `fun`, dapat menerima parameter dengan tipe data tertentu, dan dapat mengembalikan hasil melalui tipe kembalian serta pernyataan `return`.

Bentuk umum deklarasi fungsi:

```kotlin
fun namaFungsi(parameter: TipeData): TipeKembalian {
    // instruksi fungsi
    return nilai
}
```

Jika fungsi hanya menghasilkan satu ekspresi, deklarasinya dapat ditulis lebih singkat menggunakan expression body:

```kotlin
fun namaFungsi(parameter: TipeData) = ekspresi
```

Fungsi dipanggil dengan menuliskan nama fungsi beserta argumen yang diperlukan. Jumlah, urutan, dan tipe argumen harus sesuai dengan parameter yang dideklarasikan.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | Kotlin |
| Kata kunci deklarasi | `fun` |
| Parameter | Dapat tidak memiliki parameter atau menerima satu maupun beberapa parameter |
| Tipe parameter | Ditentukan pada deklarasi, misalnya `Int` dan `String` |
| Nilai kembalian | Dapat mengembalikan nilai dengan tipe tertentu atau tidak mengembalikan nilai secara eksplisit (`Unit`) |
| Pernyataan pengembalian | `return` |
| Bentuk deklarasi | Function body dengan kurung kurawal atau expression body dengan `=` |
| Pemanggilan fungsi | Nama fungsi diikuti tanda kurung dan argumen jika diperlukan |

## Compability

Fungsi Kotlin dapat digunakan dalam berbagai lingkungan yang mendukung Kotlin. Ketersediaan API dapat bergantung pada target platform yang digunakan.

| Teknologi atau Platform | Kompatibilitas |
|---|---|
| Kotlin/JVM | Fungsi Kotlin dapat dikompilasi untuk berjalan di Java Virtual Machine (JVM). |
| Java | Kotlin mendukung interoperabilitas dengan Java sehingga fungsi Kotlin dapat bekerja bersama kode dan pustaka Java. |
| Android | Fungsi dapat digunakan untuk menyusun logika dan perilaku aplikasi Android yang dikembangkan menggunakan Kotlin. |
| Kotlin/JS | Fungsi Kotlin dapat dikompilasi untuk target JavaScript sesuai dukungan Kotlin/JS. |
| Kotlin/Native | Fungsi dapat digunakan pada target native yang didukung Kotlin/Native. |
| Kotlin Multiplatform | Fungsi dapat ditempatkan dalam kode bersama apabila API yang digunakan tersedia pada target platform terkait. |

## Reference

W3Schools. (n.d.). *Kotlin functions*. https://www.w3schools.com/kotlin/kotlin_functions.php

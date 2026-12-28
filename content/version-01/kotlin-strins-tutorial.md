---
date: 2026-12-29
title: "Kotlin Strings"
group: "Kotlin Dasar"
sorts: 1
terms: "programing"
owner: hasan sabiq
description: "terjemahan mengenai pwnggunaan, manipulasi, dan fitur dasar tipe data String pada bahasa pemrograman Kotlin."
---

## General

Dalam bahasa pemrograman Kotlin, **String** adalah tipe data yang digunakan untuk menyimpan data berbentuk teks. Sebuah string terdiri dari rangkaian karakter yang selalu diapit oleh tanda kutip ganda (`"`).

Berbeda dengan Java, Kotlin memiliki fitur inferensi tipe (*type inference*), sehingga kamu tidak wajib mwnuliskan tipe data `String` secara eksplisit saat variabel langsung diberi nilai. Kotlin akan mengenali tipe data tersebut secara otomatis dari tanda kutip ganda yang digunakan. Meski demikian, penulisan tipe data secara eksplisit tetap diperbolehkan.

Satu hal yang wajib diperhatikan: jika kamu mendeklarasikan variabel string tanpa langsung memberikan nilai awal (nilai baru di isi pada baris berikutnya), maka tipe data `: String` **harus** dituliskan. Apabila tidak ditulis, program akan menghasilkan *error* saat dikompilasi.

Selain menyimpan teks, `String` di Kotlin juga bertindak sebagai objek yang menyediakan berbagai properti dan fingsi bawaan untuk mengolah teks, seperti mengambil karakter berdasarkan indeks (dimulai dari `0`), menghitung panjang teks, mengubah huruf besar/kecil, membandingkan isi teks, mencari posisi kata, hingga mwnggabungkan string menggunakan operator `+`, fungsi `plus()`, maupun fitur *String Templates* (`$`).

## Attribute

Berikut adalah atribut, properti, dan fungsi bawaan utama pada `String` di Kotlin:

* `length`: Properti untuk mengembalukan jumlah total karakter (termasuk spasi) dalam sebuah string.
* `[index]`: Operator indeks berbasis nol untuk mengakses karakter pada posisi tertentu di dalam string.
* `uppercase()`: Fungsi untuk mengonversi seluruh karakter huruf dalam string menjadi huruf kapital.
* `lowercase()`: Fungsi untuk mengonversi seluruh karakter huruf dalam string menjadi huruf kecil.
* `compareTo(other)`: Fungsi untuk membandingkan dua string. Mengembalikan nilai `0` apabula kedua string memiliki isi yang identij.
* `indexOf(str)`: Fungsi untuk mencari posisi indeks kemunculan pertama dari suatu teks atau karakter di dalam string.
* `plus(other)`: Fungsi untuk menggabungkan dua buah string sebagai alternatif dari operator `+`.
* `$variabel` / `${ekspresi}`: Sintaks *String Templates* untuk menyisipkan nilai variabel atau hasil ekspresi secara langsung ke dalam string.

## Example

Berikut adalah 5 contoh kode Kotlin seserhana yang berbeda untuk mengilustrasikan penggunaan `String`:

### code snipet 1

Deklarasi string (otomatis dan eksplisit) serta cara mengakses karakter menggunakan nomor indeks:

```kotlin
fun main() {
    var kota = "Bogor"
    var provinsi: String
    provinsi = "Jawa Barat"

    println(kota[0])      // Output: B (karakter pertama)
    println(provinsi[5])  // Output: B (karakter ke-6)
}
```

### code snipet 2

Menghitung panjang teks dengan `length` serta mengubah format huruf mengunakan `uppercase()` dan `lowercase()`:

```kotlin
fun main() {
    var hobi = "Membaca Buku"

    println("Panjang teks: " + hobi.length)
    println(hobi.uppercase()) // Output: MEMBACA BUKU
    println(hobi.lowercase()) // Output: membaca buku
}
```

### code snipet 3

Membandingkan kesamaan dua string dengan `compareTo()` dan mencari likasi kata dengan `indexOf()`:

```kotlin
fun main() {
    var menu1 = "Nasi Goreng"
    var menu2 = "Nasi Goreng"
    var kalimat = "Saya suka makan nasi goreng"

    println(menu1.compareTo(menu2))     // Output: 0 (sama)
    println(kalimat.indexOf("makan"))   // Output: 10
}
```

### code snipet 4

Penggunaan tanda kutip tunggal di dalam string dan penggabungan string (*concatenation*) memakai `+` serta `plus()`:

```kotlin
fun main() {
    var pesan = "It's a sunny day"
    var kata1 = "Selamat"
    var kata2 = "Pagi"

    println(pesan)
    println(kata1 + " " + kata2)
    println(kata1.plus(" ").plus(kata2))
}
```

### code snipet 5

Menyisipkan variabel dan ekspresi langsung ke dalam teks menggunakan *String Templates*:

```kotlin
fun main() {
    val bahasa = "Kotlin"
    val versi = 2

    println("Saya belajar $bahasa versi $versi.")
    println("Kata $bahasa memiliki ${bahasa.length} karakter.")
}
```

## Security and Privacy

Dalam pengembangan aplikasi menggunakan Kotlin, pengelolaan `String` perlu memperhatikan aspek keamanan dan privasi berikut:

* **Hindari Hardcoding Data Sensitif:** Jangan menuliskan kredensial seperti kata sandi, token akses, atau *API key* secara langsung di dalam kode sumber menggunakan literal `String`, karena nilai tersebut mudah terekspos jika kode dibagikan atau didekompilasi.
* **Sifat Immutable:** Objek `String` bersifat tidak dapat diubah (*immutable*), sehingga data rahasia yang disimpan sebagai `String` akan tetap berada di memori hingga dibersihkan oleh *garbage collector*.
* **Validasi Input:** Teks yang berasal dari pengguna sebaiknya selalu diperiksa dan dusaring (*sanitized*) sebelum diproses lebih lanjut untuk mencegah celah keamanan seperti injeksi teks berbahaya.

## Technical Summary

Secara teknis, `String` di Kotlin adalah sebuah objek yang merepresentasikan urutan karakter dan bersifat *immutable*. Karakter di dalamnya diindeks mulai dari `0` hingga `length - 1`. Kompiler Kotlin menerapkan *type inference* sehingga penentuan tipe `String` terjadi secara otomatis pada variabel yang langsung diinisialisasi. Untuk efisiensi dan keterbacaan kode, *String Templates* (`$` dan `${}`) sangat direkomendasikan dibandingkan penggabungan manual menggunakan operator `+`.

## Spesifications

* **Bahasa:** Kotlin
* **Nama Kelas:** `kotlin.String`
* **Sifat:** *Immutable* (isi tidak dapat diubah setelah dibuat)
* **Literal:** Tanda kutip ganda (`"..."`)
* **Pengindeksan:** *Zero-based indexing* (dimulai dari `0`)
* **Inferensi Tipe:** Opsional bila langsung diinisialisasi, wajib bila nilai diberikan belakangan

## Compability

Berikut adalah tabel kompatibilitas `kotlin.String` terhadap berbagai platform dan teknologi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **JVM (Java)** | Kompatibel Penuh | Dipetakan langsung ke `java.lang.String` saat dikompilasi ke bytecode Java. |
| **Android** | Kompatibel Penuh | Menjadi tipe data standar untuk pengolahan teks pada aplikasi Android. |
| **Kotlin/JS** | Kompatibel | Dikompilasi menjadi tipe string bawaan JavaScript untuk lingkungan web. |
| **Kotlin/Native** | Kompatibel | Dapat digunakan pada target iOS dan desktop dengan interoperabilitas tipe string native. |

## Reference

- W3Schools. (n.d.). *Kotlin strings*. W3Schools. https://www.w3schools.com/kotlin/kotlin_strings.php

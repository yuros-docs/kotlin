---
date: 2026-12-28T09:00:00+07:00
title: Kotlin Get Started
group: Kotlin
sorts: 20
terms: programing
owner: Ammadhita Aurelia Putri
description: An introduction to the Kotlin programming language, covering the use of an IDE, the installation of IntelliJ IDEA and the JDK, the creation of Kotlin files, and the steps to run your first program.
---

## General
Kotlin merupakan bahasa pemrograman yang dapat digunakan untuk mengembangkan berbagai jenis aplikasi. Untuk mulai menulis dan menjalankan kode Kotlin, pengguna membutuhkan perangkat lunak yang disebut IDE (Integrated Development Environment). IDE merupakan lingkungan pengembangan terpadu yang menyediakan fasilitas untuk menulis, mengedit, mengelola, dan menjalankan kode program. Salah satu IDE yang dapat digunakan untuk mengembangkan Kotlin adalah IntelliJ IDEA. Perangkat lunak ini dikembangkan oleh JetBrains, perusahaan yang juga menciptakan bahasa pemrograman Kotlin. IntelliJ IDEA menyediakan berbagai fitur yang memudahkan pengguna dalam membuat proyek dan mengelola kode program. Sebelum membuat proyek Kotlin, pengguna perlu mengunduh dan memasang IntelliJ IDEA melalui situs resminya. Setelah proses instalasi selesai, buka IntelliJ IDEA dan pilih menu **New Project** untuk membuat proyek baru. Selanjutnya, tentukan nama proyek dan pilih Kotlin sebagai bahasa pemrograman yang digunakan. Dalam pembuatan proyek Kotlin berbasis JVM, pengguna juga membutuhkan JDK (Java Development Kit). JDK merupakan perangkat pengembangan yang menyediakan berbagai kebutuhan untuk membangun dan menjalankan program. Pengguna dapat memasang JDK melalui pengaturan Project JDK dengan memilih opsi Download JDK, kemudian menentukan versi dan penyedia JDK yang tersedia. Setelah JDK berhasil dipasang, lanjutkan proses pembuatan proyek hingga selesai. Selanjutnya, buka folder `src` yang berfungsi sebagai tempat penyimpanan file sumber program. Buat file Kotlin baru melalui menu File dan berikan nama `Main`. File tersebut akan memiliki ekstensi `.kt`, sehingga nama lengkapnya menjadi `Main.kt`. Setelah file berhasil dibuat, pengguna dapat mulai menuliskan kode program Kotlin. Program pertama yang biasanya dibuat oleh pemula adalah menampilkan tulisan "Hello World". Untuk melakukannya, gunakan fungsi `fun main()` sebagai fungsi utama dan `println()` untuk menampilkan tulisan pada layar. Setelah kode selesai ditulis, program dapat dijalankan melalui tombol Run yang tersedia di IntelliJ IDEA. Pilih MainKt untuk menjalankan program yang berada di dalam file Main.kt. Jika program berhasil dijalankan, hasilnya akan muncul pada bagian konsol dengan menampilkan tulisan "Hello World". Selain menggunakan IntelliJ IDEA, pengguna juga dapat mempelajari Kotlin melalui situs W3Schools. Situs ini menyediakan fitur **Try It Yourself** yang memungkinkan pengguna mencoba kode program dan melihat hasilnya secara langsung. Dengan fitur tersebut, pemula dapat mempelajari dasar-dasar Kotlin tanpa harus memasang IDE terlebih dahulu.

## Attribute
Beberapa komponen dan istilah penting yang terdapat dalam proses memulai pemrograman Kotlin antara lain:

1. **IDE (Integrated Development Environment):** Perangkat lunak yang menyediakan lingkungan untuk menulis, mengedit, dan menjalankan kode program.
2. **IntelliJ IDEA:** IDE yang dikembangkan oleh JetBrains dan dapat digunakan untuk membuat serta mengembangkan proyek Kotlin.
3. **JDK (Java Development Kit):** Perangkat pengembangan yang diperlukan untuk membangun dan menjalankan proyek Kotlin berbasis JVM.
4. **Project JDK:** Pengaturan yang digunakan untuk menentukan JDK yang akan dipakai dalam sebuah proyek.
5. **New Project:** Menu untuk membuat proyek pemrograman baru di IntelliJ IDEA.
6. **Source Folder (src):** Folder yang digunakan untuk menyimpan file sumber atau kode program.
7. **Main.kt:** File dengan ekstensi `.kt` yang digunakan untuk menyimpan kode program Kotlin.
8. **fun main():** Fungsi utama yang menjadi titik awal eksekusi program Kotlin.
9. **println():** Fungsi untuk menampilkan teks maupun hasil tertentu pada layar.
10. **Run:** Fitur yang digunakan untuk menjalankan program yang telah dibuat.
11. **MainKt:** Nama kelas yang dihasilkan untuk menjalankan file Main.kt melalui JVM.
12. **Try It Yourself:** Fitur W3Schools yang memungkinkan pengguna mencoba kode Kotlin dan melihat hasilnya secara langsung.

## Example
###  code snipet 1: – Menampilkan Hello World

Contoh ini digunakan untuk menampilkan tulisan "Hello World" pada layar.

```kotlin
fun main() {
    println("Hello World")
}
```

**Output:**
```text
Hello World
```

###  code snipet 2: – Menampilkan Nama

Contoh ini menunjukkan cara menampilkan nama menggunakan perintah `println()`.

```kotlin
fun main() {
    println("Ammadhita")
}
```

**Output:**
```text
Ammadhita
```

###  code snipet 3: – Menampilkan Beberapa Baris Teks

Contoh ini memperlihatkan cara menggunakan beberapa perintah `println()` untuk menampilkan teks pada baris yang berbeda.

```kotlin
fun main() {
    println("Hello")
    println("Welcome to Kotlin")
    println("Learning Kotlin is fun!")
}
```

**Output:**
```text
Hello
Welcome to Kotlin
Learning Kotlin is fun!
```

###  code snipet 4: – Menampilkan Informasi Mahasiswa

Contoh ini digunakan untuk menampilkan beberapa informasi sederhana, seperti nama, program studi, dan universitas.

```kotlin
fun main() {
    println("Nama: Ammadhita")
    println("Program Studi: Ilmu Perpustakaan")
    println("Universitas: UIN Jakarta")
}
```

**Output:**
```text
Nama: Ammadhita
Program Studi: Ilmu Perpustakaan
Universitas: UIN Jakarta
```

###  code snipet 5:  – Melakukan Operasi Penjumlahan

Contoh ini menunjukkan bahwa Kotlin dapat digunakan untuk melakukan perhitungan sederhana menggunakan operator penjumlahan.

```kotlin
fun main() {
    println(10 + 5)
}
```

**Output:**
```text
15
```

## Security and Privacy

Dalam menggunakan IntelliJ IDEA dan Kotlin, pengguna perlu memperhatikan keamanan perangkat lunak serta data yang digunakan. Salah satu langkah yang dapat dilakukan adalah mengunduh IntelliJ IDEA dan JDK melalui situs resmi penyedia masing-masing agar terhindar dari perangkat lunak yang tidak terpercaya. Selain itu, pengguna sebaiknya tidak memasukkan informasi pribadi, kata sandi, maupun data rahasia secara langsung ke dalam kode program. File proyek juga perlu disimpan dengan baik untuk menghindari kehilangan data atau akses oleh pihak yang tidak berwenang. Ketika menggunakan fitur Try It Yourself pada W3Schools, pengguna dapat mencoba berbagai kode program sederhana secara daring. Namun, sebaiknya tidak menggunakan informasi pribadi atau data sensitif ketika mencoba kode melalui layanan tersebut.

## Technical Summary
Kotlin merupakan bahasa pemrograman yang dapat dikembangkan menggunakan IDE, salah satunya IntelliJ IDEA. IDE ini menyediakan fasilitas untuk membuat proyek, mengelola file, menulis kode, serta menjalankan program. Untuk membuat proyek Kotlin berbasis JVM, pengguna perlu menyediakan JDK (Java Development Kit). Setelah JDK terpasang, pengguna dapat membuat proyek baru dengan memilih Kotlin sebagai bahasa pemrograman yang digunakan. File sumber Kotlin menggunakan ekstensi `.kt`, contohnya Main.kt. Program Kotlin sederhana umumnya menggunakan fungsi `fun main()` sebagai titik awal eksekusi. Sementara itu, fungsi `println()` digunakan untuk menampilkan hasil program pada konsol. Proses menjalankan program dilakukan melalui fitur Run pada IntelliJ IDEA. Setelah kode berhasil dikompilasi, program akan dijalankan dan menghasilkan keluaran sesuai instruksi yang dituliskan. Selain melalui IDE, pengguna juga dapat mencoba kode Kotlin menggunakan fitur Try It Yourself yang tersedia di W3Schools.


## Spesifications

* **Bahasa Pemrograman:** Kotlin
* **Pengembang:** JetBrains
* **IDE:** IntelliJ IDEA
* **Perangkat Pengembangan:** JDK (Java Development Kit)
* **Ekstensi File:** `.kt`
* **Contoh Nama File:** Main.kt
* **Folder Sumber:** src
* **Fungsi Utama:** `fun main()`
* **Fungsi Output:** `println()`
* **Fitur Menjalankan Program:** Run
* **Kelas Eksekusi:** MainKt
* **Platform Pembelajaran Daring:** W3Schools
* **Fitur Pembelajaran Daring:** Try It Yourself
## Compability

| Teknologi | Fungsi dan Kompatibilitas |
|---|---|
| IntelliJ IDEA | Digunakan untuk menulis, mengedit, mengelola, dan menjalankan proyek Kotlin. |
| JDK | Dibutuhkan untuk membangun dan menjalankan proyek Kotlin berbasis JVM. |
| JVM (Java Virtual Machine) | Menjadi lingkungan untuk menjalankan program Kotlin yang dikompilasi ke platform JVM. |
| Kotlin Compiler | Mengompilasi kode Kotlin menjadi bentuk yang dapat dijalankan pada platform tujuan. |
| Main.kt | File sumber yang berisi kode program Kotlin dan dapat dijalankan melalui IntelliJ IDEA. |
| W3Schools Try It Yourself | Digunakan untuk mencoba kode Kotlin secara daring dan melihat hasilnya secara langsung. |
## Reference

- W3Schools. (n.d.). *Kotlin get started*. https://www.w3schools.com/kotlin/kotlin_getstarted.php

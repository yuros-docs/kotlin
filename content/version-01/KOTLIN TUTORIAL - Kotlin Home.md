---
date: 2026-12-27 
title: "Introduction to Kotlin"
group: "Kotlin"
sorts: 1
terms: "programming"
owner: "Firsya Faridah"
description: "An introduction to the Kotlin programming language and its first program."
---

## General
Kotlin adalah bahasa pemrograman modern yang sedang banyak diminati.
Penggunaannya antara lain untuk membuat aplikasi Android dan program yang berjalan di server.
Langkah awal mempelajarinya adalah membuat program yang menampilkan tulisan ke layar. Di program tersebut:
- fun main() adalah titik awal program dijalankan.
- {} membungkus perintah milih main.
- println() menampilkan teks, lalu pindah ke baris baru.

## Contoh dari w3school
1. Hello World 
fun main() {
    println("Hello World")
}

Output:
Hello World 

Contoh pertama di beranda: menampilkan teks ke layar.

## Attribute
-Ekstensi file: .kt
-Titik awal program: fun main()
-Tingkat materi: pemula 

## Example
1. Code snippet 1: Menyapa pengguna
fun main() {
    println("Halo, selamat datang!")
}

Output:
Halo, selamat datang!

Program menampilkan satu kalimat sapaan. 

2. Code snippet 2: Perkenalan diri
fun main() {
    println("Nama saya Budi")
    println("Saya sedang belajar Kotlin")
}

Output:
Nama saya Budi
Saya sedang belajar Kotlin

Setiap println() menghasilkan satu baris 

3. Code snippet 3: Menampilkan angka
fun main() {
    println(2026)
    println(7 + 3)
}

Output:
2026
10

Angka dan hasil hitungan ditulis tanpa tanda kutip.

4. Code snippet 4: Memakai variabel
fun main() {
    val kota = "Jakarta"
    println("Saya tinggal di $kota")
}

Output: 
Saya tinggal di Jakarta

Tanda $ memasukkan isi variabel ke dalam teks 

5. Code snippet 5: Menyambungkan teks dalam satu baris 
fun main() {
    print("Belajar ")
    print("Kotlin")
}

Output:
Belajar Kotlin

print() tidak pindah baris, berbeda dengan println()

## Security and Privacy
Tidak ada dampak khusus terhadap keamanan dan privasi dari materi ini.

## Tecnical Summary
- Kode Kotlin dikompilasi sebelum dijalankan
- println() menambah baris baru, print() tidak 

## Spesifications
Tidak ada spesifikasi teknis khusus. 

## Compability
| Kotlin/JVM | Didukung |
| Android | Didukung |
| Kotlin/JS | Didukung |
| Kotlin/Native | Didukung |

## Reference: W3Schools. (n.d.). *Kotlin tutorial*. https://www.w3schools.com/kotlin/index.php

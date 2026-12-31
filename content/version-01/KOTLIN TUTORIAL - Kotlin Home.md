
---
date: 2026-12-27T09:00:00+07:00
title: "Introduction to Kotlin"
group: "Kotlin"
sorts: 1
terms: "programming"
owner: "Firsya Faridah"
description: "An introduction to the Kotlin programming language and its first program."
---

## General
Kotlin adalah bahasa pemrograman modern yang banyak digunakan untuk mengembangkan berbagai jenis aplikasi. Penggunaannya antara lain untuk membuat aplikasi Android dan program yang berjalan di server.

Langkah awal mempelajari Kotlin adalah membuat program sederhana yang menampilkan tulisan ke layar. Dalam program tersebut:
- `fun main()` merupakan titik awal program dijalankan.
- `{}` digunakan untuk membungkus perintah di dalam fungsi main.
- `println()` digunakan untuk menampilkan teks dan berpindah ke baris baru.

## Attribute
- Ekstensi file: `.kt`
- Titik awal program: `fun main()`
- Tingkat materi: Pemula

## Example

1. Hello World

Contoh pertama dari W3Schools adalah menampilkan tulisan ke layar.

```kotlin
fun main() {
    println("Hello World")
}
```

Output:
```text
Hello World
```

2. Menyapa Pengguna

```kotlin
fun main() {
    println("Halo, selamat datang!")
}
```

Output:
```text
Halo, selamat datang!
```

Program menampilkan satu kalimat sapaan kepada pengguna.

3. Perkenalan Diri

```kotlin
fun main() {
    println("Nama saya Budi")
    println("Saya sedang belajar Kotlin")
}
```

Output:
```text
Nama saya Budi
Saya sedang belajar Kotlin
```

Setiap `println()` menghasilkan satu baris baru.

4. Menampilkan Angka

```kotlin
fun main() {
    println(2026)
    println(7 + 3)
}
```

Output:
```text
2026
10
```

Angka dan hasil perhitungan dapat ditampilkan tanpa menggunakan tanda kutip.

5. Menggunakan Variabel

```kotlin
fun main() {
    val kota = "Jakarta"
    println("Saya tinggal di $kota")
}
```

Output:
```text
Saya tinggal di Jakarta
```

Tanda `$` digunakan untuk memasukkan nilai variabel ke dalam teks.

6. Menyambungkan Teks dalam Satu Baris

```kotlin
fun main() {
    print("Belajar ")
    print("Kotlin")
}
```

Output:
```text
Belajar Kotlin
```

Fungsi `print()` menampilkan teks tanpa berpindah baris, berbeda dengan `println()`.

## Security and Privacy
Tidak ada dampak khusus terhadap keamanan dan privasi dari materi pengenalan Kotlin ini karena contoh program hanya menampilkan teks dan angka.

## Technical Summary
- Kode Kotlin dikompilasi sebelum dijalankan.
- `fun main()` merupakan fungsi utama sebagai titik awal eksekusi program.
- `println()` menampilkan teks dan menambahkan baris baru.
- `print()` menampilkan teks tanpa menambahkan baris baru.
- `val` digunakan untuk membuat variabel dengan nilai yang tidak dapat diubah setelah diinisialisasi.

## Specifications
Tidak ada spesifikasi teknis khusus dalam materi pengenalan ini.

## Compatibility
| Platform | Status |
|---|---|
| Kotlin/JVM | Didukung |
| Android | Didukung |
| Kotlin/JS | Didukung |
| Kotlin/Native | Didukung |

## Reference
W3Schools. (n.d.). *Kotlin tutorial*. https://www.w3schools.com/kotlin/index.php



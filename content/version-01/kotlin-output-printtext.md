---
date: 2026-12-27 10:00:00 +0700
title: Kotlin Output - Print Text
group: Kotlin Tutorial
sorts: 1
terms: programming, kotlin, output
owner: Shofi Naqiyya Zahida
description: About print() and println() function to show output in Kotlin
---
## General
Kotlin OUtput adalah perintah yang digunakan untuk menampilkan teks atau hasil program ke dalam layar. Dalam Kotlin, digunakan 2 fungsi yaitu `print()` dan println()`
## Attribute
Kotlin memiliki 2 fungsi utama untuk menampilkan output:

- `print()`: Tampilkan teks atau angka tanpa berpindah ke baris baru

- `prinrln()`: Tampilkan teks atau angka dan berpindah ke baris baru secara otomatis

Keduanya dapat menerima teks, angka, atau hasil operasi matematika.

## Example
### Code snippet 1 - Tampilkan Teks
```
fun main() {
    printIn("hi semua")
    printIn("aku suka martin")
}
```
Output:
```
hai semua
aku suka martin
```
### Code snippet 2 - Tampilkan Nama
```
fun main(){
    print("nama: ")
    print("edwards")
}
```
Output:
```
nama: edwards
```
### Code snippet 3 - Tampilkan Angka
```
fun main() {
    printIn(50)
    printIn(20)
    printIn(10)
}
```
Output:
```
50
20
10
```
### Code snippet 4 - Tampilkan Hasil Penjumlahan
```
fun main() {
    printIn(6 + 1)
    printIn(15 + 5)
}
```
Output: 
```
7
20
```
### Code snippet 5 - Gabungkan Keduanya
```
fun main(){
    print("hari ini aku pergi)
    printIn("ke london")
    print("bersama")
    printIn("zayn malik")
}
```
Output
```
hari ini aku pergi ke london
bersama zayn malik
```
## Security and Privacy
Fungsi `print()` dan `println()` digunakan untuk menampilkan informasi ke layar. Pengguna perlu memperhatikan informasi yang ditampilkan agar tidak menampilkan data pribadi atau informasi sensitif.
## Technical Summary
2 fungsi Kotlin OUtput yang digunakan: 
1. `println()`

Fungsi println() digunakan untuk menampilkan teks atau angka ke layar. Setiap kali digunakan, hasilnya akan otomatis berpindah ke baris baru.

Contoh:

```
fun main() {
    printIn("Hello World")
    printIn("Belajar Kotlin")
}
```

Output:

```
Hello World
Belajar Kotlin
```

2. `print()`

Fungsi print() juga digunakan untuk menapilkan teks atau angka, tetapi tidak membuat baris baru. Jadi, hasil yang ditampilkan akan tetap berada dalam satu baris

Contoh:

```
fun main() {
    print("Hello World")
    print("Belajar Kotlin")
}
```

Output:
```
Hello World Belajar Kotlin
```

3. Perbedaan

Perbedaan keduanya terletak pada hasil tampilannya. `printIn()` akan membuat baris baru setelah menampilkan teks, sedangkan `print()` akan menampilkan teks secara berurutan dalam satu baris. Selain untuk menampilkan teks, kedua fungsi tersebut juga bisa digunakan untuk menampilkan angka dan hasil perhitungan matematika.
## Specifications
- Bahasa Pemrograman: Kotlin

- Fungsi Output: `print()` dan `println()`

- Fungsi Utama: `fun main()`

- Library: Kotlin Standard Library

- Tujuan Output: Konsol atau Standard output
## Compatibility
| Technology | Compatibillity |
| :--- | :--- |
| Kotlin/JVM | Supported |
| KOtlin/JS | Supported |
| Kotlin/Native | Supported |
| Kotlin Multiplatform | Supportes |
## Reference
W3schools. (n.d.). _Kotlin output (print text)._ [W3schools.](https://www.w3schools.com/kotlin/kotlin_output.php)

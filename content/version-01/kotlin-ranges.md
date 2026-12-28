---
date: 2026-12-27 10:32:00 +0700
title: Kotlin Ranges - Print Text
group: Kotlin Tutorial
sorts: 1
terms: programming, kotlin, ranges, range operator
owner: Shofi Naqiyya Zahida
description: About ranges value and operator in Kotlin
---

## General
Kotlin Ranges alah fitur yang digunakan untuk membuat rentang nilai, baik berupa angka maupun huruf. Rentang ini biasanya digunakan bersama perulangan `for` untuk menampilkan nilai secara berurutan.

Kotlin menggunakan operator `..` untuk menentukan nilai awal dan akhir suatu rentang.
## Attribute
Beberapa operator dan perintah yang digunakan dalam Kotlin Ranges meliputi:
- `..`: Membuat rentang nilai dari awal sampai akhir

- `in`: Memeriksa apakah suatu nilai terdapat dalam rentang atau kumpulan data

- `break`: Menghentikan perulangan

- `continue`: melewati satu perulangan dan melanjutkan ke perulangan berikutnya

## Example
### Code snipppet 1 - Rentang Angka
```
fun main(){
    for (angka in 5..10) {
        println(angka)
    }
}
```
Output:
```
5
6
7
8
9
10
```
### Code snippet 2 - Rentang Huruf
```
fun main(){
    for (huruf in "b".."f") {
        println(huruf)
    }
}
```
Output:
```
b
c
d
e
f
```
### Code snippet 3 - Check Angka dengan in
```
fun main(){
    val angka = 5

    if (angka in 1..10) {
        println("angka ada dalam rentang")
    } else {
        println("angka nggak ada dalam rentang")
    }
}
```
Output:
```
angka ada dalam rentang
```
### Code snippet 4 - Gunakan break
```
fun main() {
    for (angka in 1..10) {
        if (angka == 6) {
            break
        }
        println(angka)
    }
}
```
Output:
```
1
2
3
4
5
```
### Code snippet 5 - Gunakan continue
```
fun main() {
    for (angka in 1..5) {
        if (angka == 3) {
            continue
        }
        println(angka)
    }
}
```
Output:
```
1
2
4
5
```
## Security and Privacy
Penggunaan Kotlin Ranges tidak secara langsung mengakses informasi pribadi, tetapi tetap perlu memperhatikan data yang diproses agar tidak menampilkan informasi sensitif.
## Technical Summary
Kotlin Ranges memungkinkan program mengelola rentang nilai menggunakan operator `..` yang dapat dikombinasikan dengan perulangan dan kondisi untuk mengatur proses perulangan sesuai kebutuhan.
## Specifications
- Programming Language: Kotlin

- Range Operator: `..`

- Membership Operator: `in`

- Loop Control: `break` and `continue`

- Main Function: `fun main()`

- Output Functions: `print()` and `println`
## Compatibility
| Technology | Compatibillity |
| :--- | :--- |
| Kotlin/JVM | Supported |
| KOtlin/JS | Supported |
| Kotlin/Native | Supported |
| Kotlin Multiplatform | Supportes |
## Reference
W3schools. (n.d.). _Kotlin ranges._ [W3schools.](https://www.w3schools.com/kotlin/kotlin_ranges.php)

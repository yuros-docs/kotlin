| **date**       | 2026-12-27 20:17:00 +0700                                                       |
|----------------|---------------------------------------------------------------------------------|
| **title**      | Kotlin Math                                                                     |
| **group**      | Kotlin Tutorial                                                                 |
| **sorts**      | 28                                                                              |
| **terms**      | progamming                                                                      |
| **owner**      | Kayla Muthmainnah                                                               |
| **description**| Complete Translation and Documentation regarding built-in Mathematical Functions|

## General
Di bab Operator, Anda menghitung dengan '+', '-', '*', '/', dan '%'. Untuk tugas lain, Kotlin menyediakan fungsi matematika bawaan (*built-in math functions*).

maxOf() dan minOf() bisa langsung Anda pakai. Untuk fungsi dan konstanta lain di bawah, tulis baris ini di bagian atas file:

kotlin
import kotlin.math.*

Tanda * mengimpor semua isi paket kotlin.math.

* **Nilai tertinggi dan terendah:** 'maxOf()' menghasilkan nilai tertinggi dari dua nilai, sedangkan 'minOf()' menghasilkan nilai terendah.
* **Akar kuadrat (*square root*):** 'sqrt()' mengembalikan akar kuadrat dari sebuah angka. Tidak seperti `maxOf()` dan `minOf()`, fungsi ini tersimpan di dalam paket `kotlin.math`, sehingga Anda harus menuliskan `import kotlin.math.*` di bagian paling atas program.
* Tanda `*` berarti "semua isi di dalam `kotlin.math`".
  * *Catatan:* `sqrt()` hanya bekerja dengan angka desimal, jadi tulis `64.0`, bukan `64`. Hasilnya juga berupa angka desimal (`8.0`).
* **Nilai absolut (*absolute value*):** 'abs()' mengembalikan nilai absolut (positif) dari suatu angka. 
* **Pembulatan (*rounding*):** Tiga fungsi untuk membulatkan angka desimal:
  * `round()` membulatkan ke bilangan bulat terdekat.
  * `ceil()` membulatkan ke atas.
  * `floor()` membulatkan ke bawah.
  * Hasilnya tetap berupa angka desimal (misalnya `5.0`, bukan `5`). Jika membutuhkan bilangan bulat, konversi hasilnya dengan `.toInt()`, contohnya `round(4.6).toInt()` bernilai `5`.
* **Perpangkatan (*Power*):** Fungsi `pow()` memangkatkan sebuah angka. Ditulis setelah angka desimal dengan tanda titik, misalnya `base.pow(3)` berarti `base * base * base`. Sama seperti `sqrt()`, `pow()` hanya bekerja dengan angka desimal (`2.0`, bukan `2`).
* **Konstanta PI:** Konstanta `PI` menyimpan nilai pi (`3.14159...`).

## Attribute
Berikut adalah fungsi-fungsi matematika pada halaman *Kotlin Math* 

| ## Attribute

Berikut adalah fungsi-fungsi matematika pada halaman *Kotlin Math* W3Schools (semuanya kecuali `maxOf()` dan `minOf()` memerlukan `import kotlin.math.*`):

| Nama Fungsi / Konstanta | Deskripsi                                           |
|------------------------ |-----------------------------------------------------|
| `maxOf(a, b)`           | Untuk mengembalikan nilai tertinggi dari `a` dan `b`|
| `minOf(a, b)`           | Untuk mengembalikan nilai terendah dari `a` dan `b` |
| `sqrt(x)`               | Untuk mengembalikan akar kuadrat dari `x`           |
| `abs(x)`                | Untuk mengembalikan nilai absolut (positif) dari `x`|
| `round(x)`              | Untuk membulatkan `x` ke bilangan bulat terdekat    |
| `ceil(x)`               | Untuk membulatkan `x` ke atas                       |
| `floor(x)`              | Untuk membulatkan `x` ke bawah                      |
| `x.pow(n)`              | Untuk mengembalikan hasil `x` pangkat `n`           |
| `PI`                    | Nilai konstanta pi (`3.141592653589793`)            |

## Example

### code snipet 1
Mencari nilai tertinggi dan terendah dengan `maxOf()` dan `minOf()`:
```kotlin
println(maxOf(5, 10)) // 10
println(minOf(5, 10)) // 5

### code snipet 2

Mencari akar kuadrat dengan sqrt() dan mengimpor kotlin.math.*:

'''Kotlin
import kotlin.math.*

fun main() {
  println(sqrt(64.0)) // 8.0
}

### code snipet 3

Mencari nilai absolut dengan abs():

'''Kotlin

println(abs(-4.7)) // 4.7
println(abs(-7))   // 7
code snipe 4

### code snipet 4

Pembulatan angka desimal dengan round(), ceil(), dan floor():

'''Kotlin

println(round(4.6)) // 5.0
println(ceil(4.2))  // 5.0
println(floor(4.8)) // 4.0
code snipe 5

### code snipet 5

Menghitung pangkat dengan pow() dan luas lingkaran menggunakan konstanta PI:

'''Kotlin

val base = 2.0
println(base.pow(3)) // 8.0

val radius = 3.0
val area = PI * radius * radius
println(area)

### Security and Privacy
Fungsi matematika di paket kotlin.math dieksekusi sepenuhnya di memori lokal tanpa koneksi jaringan. Pastikan input numerik divalidasi (misalnya menghindari angka negatif pada sqrt() yang dapat menghasilkan NaN).

### Technical Summary
- Impor paket: maxOf() dan minOf() tersedia tanpa impor tambahan. sqrt, abs, round, ceil, floor, pow, dan PI memerlukan import kotlin.math.*.
- Tipe data: sqrt() menerima Double atau Float. Pada pow(), angka yang dipangkatkan harus Double atau Float, sedangkan pangkatnya boleh Int.

### Spesification
- Bahasa pemrograman: Kotlin
- Paket standar: kotlin.math
- Tipe data utama: Int, Double, Float

### Compability

| Teknologi / Platform     | Status Kompatibilitas | 	Keterangan
|--------------------------|-----------------------|-------------------------------------|
| JVM / Java	           | Kompatibel penuh	   | Tersedia di pustaka standar Kotlin  |
| Android Studio           | Kompatibel penuh      | Mendukung seluruh fungsi kotlin.math|
| W3Schools Online Compiler| Kompatibel Penuh      | Dapat langsung dijalankan di browser|

Reference
W3Schools. (2026). Kotlin Math. W3Schools. https://www.w3schools.com/kotlin/kotlin_math.php


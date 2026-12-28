---
date: 2026-12-28T09:00:00+07:00
title: "Kotlin Data Types"
group: "Kotlin Data Types"
sorts: 9
terms: "programing"
owner: Leon Razan Armani
description: "Comprehensive guide to Kotlin data types including integers, floating-point numbers, booleans, characters, strings, arrays, and explicit type conversion with 5 code examples and outputs."
---

## General

Di dalam Kotlin, *tipe data* suatu variabel secara otomatis ditentukan berdasarkan nilai yang diisikan kepadanya (*type inference*):

```kotlin
val myNum = 5             // Int
val myDoubleNum = 5.99    // Double
val myLetter = 'D'        // Char
val myBoolean = true      // Boolean
val myText = "Hello"      // String
```

Meskipun demikian, kita tetap dapat menuliskan tipe datanya secara eksplisit jika diperlukan:

```kotlin
val myNum: Int = 5                // Int
val myDoubleNum: Double = 5.99    // Double
val myLetter: Char = 'D'          // Char
val myBoolean: Boolean = true     // Boolean
val myText: String = "Hello"      // String
```

Pada beberapa situasi, kamu perlu menuliskan tipe data secara eksplisit, sementara pada banyak kasus lainnya hal tersebut tidak wajib dilakukan. Memahami apa saja yang diwakili oleh setiap tipe data tetap sangat penting.

Secara umum, tipe data di Kotlin dikelompokkan ke dalam lima kategori utama:
- **Numbers** (Bilangan)
- **Characters** (Karakter)
- **Booleans** (Nilai kebenaran)
- **Strings** (Teks)
- **Arrays** (Larik)

### Bilangan (Numbers)

Tipe data bilangan terbagi menjadi dua kelompok:
1. **Tipe Bilangan Bulat (*Integer Types*):** Menyimpan angka bulat positif atau negatif (seperti `123` atau `-456`) tanpa bagian desimal, yaitu `Byte`, `Short`, `Int`, dan `Long`.
2. **Tipe Bilangan Desimal (*Floating Point Types*):** Merepresentasikan bilangan pecahan dengan satu atau lebih angka di belakang koma, yaitu `Float` dan `Double`.

> **Catatan:** Jika tipe variabel numerik tidak ditulis secara eksplisit, Kotlin umumnya menetapkannya sebagai `Int` untuk bilangan bulat dan `Double` untuk bilangan desimal.

#### Tipe Bilangan Bulat (`Byte`, `Short`, `Int`, `Long`)

- **`Byte`** menyimpan bilangan bulat dari `-128` hingga `127`. Dapat digunakan menggantikan `Int` untuk menghemat memori jika nilai pasti berada dalam rentang tersebut:
  ```kotlin
  val myNum: Byte = 100
  println(myNum)
  ```
- **`Short`** menyimpan bilangan bulat dari `-32768` hingga `32767`:
  ```kotlin
  val myNum: Short = 5000
  println(myNum)
  ```
- **`Int`** menyimpan bilangan bulat dari `-2147483648` hingga `2147483647`:
  ```kotlin
  val myNum: Int = 100000
  println(myNum)
  ```
- **`Long`** menyimpan bilangan bulat dari `-9223372036854775808` hingga `9223372036854775807`. Digunakan ketika kapasitas `Int` tidak lagi mencukupi, dan secara opsional dapat diakhiri huruf `"L"`:
  ```kotlin
  val myNum: Long = 15000000000L
  println(myNum)
  ```

#### Perbedaan Antara `Int` dan `Long`

Suatu bilangan bulat dianggap bertipe `Int` selama nilainya hingga `2147483647`. Begitu melewati batas tersebut, Kotlin otomatis menetapkannya sebagai `Long`:

```kotlin
val myNum1 = 2147483647  // Int
val myNum2 = 2147483648  // Long
```

#### Tipe Bilangan Desimal (`Float` dan `Double`) & Bilangan Ilmiah

`Float` (nilai harus diakhiri huruf `"F"`) dan `Double` digunakan untuk menyimpan bilangan pecahan seperti `9.99` atau `3.14515`:

```kotlin
val myFloat: Float = 5.75F
println(myFloat)

val myDouble: Double = 19.99
println(myDouble)
```

Presisi `Float` hanya sekitar 6 hingga 7 digit desimal, sedangkan `Double` memiliki presisi sekitar 15 digit sehingga lebih aman untuk sebagian besar perhitungan. Bilangan desimal juga dapat ditulis dalam notasi ilmiah (*scientific numbers*) memakai `"e"` atau `"E"` sebagai pangkat 10:

```kotlin
val myNum1: Float = 35E3F
val myNum2: Double = 12E4
println(myNum1)
println(myNum2)
```

### Booleans, Characters, Strings, dan Arrays

- **`Boolean`** hanya memiliki dua kemungkinan nilai: `true` atau `false`, dan paling sering dipakai untuk pengujian kondisi:
  ```kotlin
  val isKotlinFun: Boolean = true
  val isFishTasty: Boolean = false
  println(isKotlinFun)   // true
  println(isFishTasty)   // false
  ```
- **`Char`** menyimpan **satu** karakter tunggal di dalam **tanda kutip tunggal** (`'A'`, `'B'`, `'c'`). Berbeda dari Java, Kotlin tidak mengizinkan penetapan kode ASCII angka langsung ke `Char` (`val myLetter: Char = 66` akan menghasilkan error):
  ```kotlin
  val myGrade: Char = 'B'
  println(myGrade)
  ```
- **`String`** menyimpan rangkaian karakter (teks) di dalam **tanda kutip ganda** (`"Hello World"`).
- **`Array`** menyimpan banyak nilai sekaligus dalam satu variabel tanpa perlu mendeklarasikan variabel terpisah untuk setiap nilai.

### Konversi Tipe Data (Type Conversion)

Berbeda dengan Java, Kotlin tidak melakukan konversi numerik implisit (misalnya `val x: Int = 5; val y: Long = x` menghasilkan error *Type mismatch*). Konversi harus dilakukan secara eksplisit menggunakan fungsi bawaan seperti `toLong()`:

```kotlin
val x: Int = 5
val y: Long = x.toLong()
println(y)
```

### Latihan (Exercise)

Sebuah toko menjual bola seharga `9.99`. Tipe data yang paling sesuai di antara pilihan (`Double`, `Int`, `Char`) adalah **`Double`**:

```kotlin
val price: Double = 9.99
println(price)
```

## Attribute

Ringkasan tipe data dasar Kotlin, kapasitas, dan fungsi konversi eksplisitnya:

| Tipe Data | Kelompok | Rentang / Karakteristik | Catatan Penulisan |
| :--- | :--- | :--- | :--- |
| `Byte` | Integer | `-128` s.d. `127` (8-bit) | Hemat memori untuk angka kecil |
| `Short` | Integer | `-32768` s.d. `32767` (16-bit) | Bilangan bulat menengah |
| `Int` | Integer | `-2147483648` s.d. `2147483647` (32-bit) | Tipe bawaan untuk bilangan bulat |
| `Long` | Integer | `-9223372036854775808` s.d. `9223372036854775807` (64-bit) | Akhiran opsional `L` |
| `Float` | Floating Point | Presisi 6–7 digit desimal (32-bit) | Wajib diakhiri huruf `F` |
| `Double` | Floating Point | Presisi ~15 digit desimal (64-bit) | Tipe bawaan untuk bilangan desimal |
| `Boolean` | Boolean | `true` atau `false` | Pengujian kondisi logika |
| `Char` | Character | 1 karakter tunggal | Diapit tanda kutip tunggal (`'...'`), tidak terima ASCII mentah |
| `String` | String | Rangkaian karakter (teks) | Diapit tanda kutip ganda (`"..."`) |
| `Array` | Collection/Array | Banyak nilai dalam satu variabel | Dibahas lanjut di bab Arrays |

**Fungsi Konversi Numerik Eksplisit:** `toByte()`, `toShort()`, `toInt()`, `toLong()`, `toFloat()`, `toDouble()`, dan `toChar()`.

## Example

### code snipet 1

**Deklarasi Tipe Data Implisit (*Type Inference*) vs Eksplisit**

```kotlin
fun main() {
    // Tipe data ditentukan otomatis berdasarkan nilai
    val umur = 20
    val ipk = 3.85
    val kelas = 'A'
    val aktif = true
    val nama = "Budi Santoso"

    // Tipe data dituliskan secara eksplisit
    val semester: Int = 4
    val tinggiBadan: Double = 172.5
    val predikat: Char = 'A'
    val penerimaBeasiswa: Boolean = false
    val jurusan: String = "Informatika"

    println("Nama: $nama (Kelas $kelas)")
    println("Umur: $umur tahun | IPK: $ipk | Aktif: $aktif")
    println("Jurusan: $jurusan | Semester: $semester")
    println("Tinggi: $tinggiBadan cm | Predikat: $predikat | Beasiswa: $penerimaBeasiswa")
}
```

Output:
```text
Nama: Budi Santoso (Kelas A)
Umur: 20 tahun | IPK: 3.85 | Aktif: true
Jurusan: Informatika | Semester: 4
Tinggi: 172.5 cm | Predikat: A | Beasiswa: false
```

### code snipet 2

**Penggunaan Tipe Bilangan Bulat (`Byte`, `Short`, `Int`, `Long`) dan Batas `Int` vs `Long`**

```kotlin
fun main() {
    val suhuRuangan: Byte = 26
    val tahunRilis: Short = 2026
    val jumlahPengguna: Int = 150000
    val populasiDunia: Long = 8100000000L

    // Perbedaan otomatis Int vs Long
    val batasMaksInt = 2147483647     // Otomatis bertipe Int
    val melebihiInt = 2147483648      // Otomatis bertipe Long

    println("Suhu ruangan (Byte)  : $suhuRuangan")
    println("Tahun rilis (Short)  : $tahunRilis")
    println("Jumlah pengguna (Int): $jumlahPengguna")
    println("Populasi dunia (Long): $populasiDunia")
    println("Nilai batas Int      : $batasMaksInt")
    println("Nilai otomatis Long  : $melebihiInt")
}
```

Output:
```text
Suhu ruangan (Byte)  : 26
Tahun rilis (Short)  : 2026
Jumlah pengguna (Int): 150000
Populasi dunia (Long): 8100000000
Nilai batas Int      : 2147483647
Nilai otomatis Long  : 2147483648
```

### code snipet 3

**Perbandingan Presisi `Float` vs `Double` dan Notasi Ilmiah**

```kotlin
fun main() {
    val beratBarang: Float = 2.75F
    val hargaProduk: Double = 49999.95

    // Perbandingan presisi Float (6-7 digit) vs Double (~15 digit)
    val piFloat: Float = 3.141592653589793F
    val piDouble: Double = 3.141592653589793

    // Notasi bilangan ilmiah (pangkat 10)
    val jarakMeter: Float = 25E2F     // 25 x 10^2
    val kecepatanCahaya: Double = 3E5 // 3 x 10^5

    println("Berat barang (Float) : $beratBarang kg")
    println("Harga produk (Double): Rp$hargaProduk")
    println("Presisi Float        : $piFloat")
    println("Presisi Double       : $piDouble")
    println("Jarak (25E2F)        : $jarakMeter m")
    println("Kecepatan (3E5)      : $kecepatanCahaya km/s")
}
```

Output:
```text
Berat barang (Float) : 2.75 kg
Harga produk (Double): Rp49999.95
Presisi Float        : 3.1415927
Presisi Double       : 3.141592653589793
Jarak (25E2F)        : 2500.0 m
Kecepatan (3E5)      : 300000.0 km/s
```

### code snipet 4

**Penggunaan Tipe Data `Boolean`, `Char`, dan `String`**

```kotlin
fun main() {
    val mataKuliah: String = "Pemrograman Kotlin"
    val kelas: Char = 'A'
    val nilaiHuruf: Char = 'B'
    val lulus: Boolean = true
    val perluRemedial: Boolean = false

    println("Mata Kuliah    : $mataKuliah")
    println("Kelas          : $kelas")
    println("Nilai Huruf    : $nilaiHuruf")
    println("Status Lulus   : $lulus")
    println("Perlu Remedial : $perluRemedial")
}
```

Output:
```text
Mata Kuliah    : Pemrograman Kotlin
Kelas          : A
Nilai Huruf    : B
Status Lulus   : true
Perlu Remedial : false
```

### code snipet 5

**Konversi Tipe Data Numerik Secara Eksplisit (*Type Conversion*)**

```kotlin
fun main() {
    val angkaInt: Int = 66

    // Konversi eksplisit dari Int ke tipe numerik lain
    val keByte: Byte = angkaInt.toByte()
    val keShort: Short = angkaInt.toShort()
    val keLong: Long = angkaInt.toLong()
    val keFloat: Float = angkaInt.toFloat()
    val keDouble: Double = angkaInt.toDouble()

    // Konversi dari Double ke Int (angka di belakang koma dihilangkan)
    val hargaAsli: Double = 99.75
    val hargaBulat: Int = hargaAsli.toInt()

    println("Nilai awal (Int)    : $angkaInt")
    println("Ke Byte             : $keByte")
    println("Ke Short            : $keShort")
    println("Ke Long             : $keLong")
    println("Ke Float            : $keFloat")
    println("Ke Double           : $keDouble")
    println("Double $hargaAsli ke Int : $hargaBulat")
}
```

Output:
```text
Nilai awal (Int)    : 66
Ke Byte             : 66
Ke Short            : 66
Ke Long             : 66
Ke Float            : 66.0
Ke Double           : 66.0
Double 99.75 ke Int : 99
```

## Security and Privacy

- **Pencegahan bug konversi diam-diam:** Karena Kotlin mewajibkan konversi numerik eksplisit (`toInt()`, `toLong()`, dll.), risiko kehilangan presisi atau kesalahan perbandingan akibat konversi implisit dapat ditekan sejak waktu kompilasi.
- **Risiko *integer overflow* & pemotongan (*truncation*):** Memilih tipe berkapasitas kecil (`Byte`/`Short`) atau memanggil `toByte()`/`toInt()` pada angka besar maupun desimal dapat menyebabkan *overflow* atau kehilangan angka di belakang koma; gunakan `Long` untuk ID/nominal besar dan `BigDecimal` untuk transaksi keuangan sensitif.
- **Perlindungan data sensitif di memori:** Hindari menyimpan kata sandi atau token rahasia dalam `String` biasa secara berkepanjangan pada aplikasi kritis karena `String` bersifat *immutable* di memori JVM; gunakan `CharArray` yang bisa dikosongkan setelah dipakai.

## Technical Summary

Kotlin bersifat *statically typed* dengan dukungan *type inference*: setiap variabel memiliki tipe pasti saat kompilasi baik ditulis secara eksplisit maupun ditebak dari nilainya. Semua tipe dasar (`Byte`, `Short`, `Int`, `Long`, `Float`, `Double`, `Boolean`, `Char`) diperlakukan sebagai objek di level bahasa namun dioptimalkan menjadi tipe primitif JVM pada *bytecode* bila tidak *nullable*. Konversi antar tipe numerik selalu eksplisit, dan `Char` bukan merupakan tipe numerik sehingga tidak menerima angka kode ASCII secara langsung.

## Spesifications

- **Bahasa:** Kotlin Language Specification (JetBrains) — sistem tipe statis dengan *explicit numeric conversions* dan representasi IEEE 754 untuk `Float` (32-bit) serta `Double` (64-bit).
- **Platform Target:** Kotlin/JVM (interoperabilitas penuh dengan Java), Kotlin/JS, dan Kotlin/Native.
- **Standar Bilangan:** Bilangan bulat bertanda *two's complement* (8/16/32/64-bit) dan *floating-point* IEEE 754.

## Compability

| Lingkungan / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| Kotlin/JVM (Java 8+) | Penuh | Tipe dasar dikompilasi ke primitif JVM bila non-nullable |
| Android (SDK / ART) | Penuh | Bahasa resmi utama pengembangan Android |
| Kotlin/JS | Penuh | Tipe numerik dipetakan ke `Number` / *typed arrays* JavaScript |
| Kotlin/Native | Penuh | Dikompilasi langsung ke biner mesin via LLVM |
| Interoperabilitas Java | Penuh | Konversi eksplisit tetap berlaku di sisi kode Kotlin |

## Reference

- W3Schools. (n.d.). *Kotlin Data Types*. W3Schools Online Web Tutorials. https://www.w3schools.com/kotlin/kotlin_data_types.php

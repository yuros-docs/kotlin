---
date: 2026-12-29T20:30:00+07:00
title: "Tantangan Kode String Kotlin"
group: "Kotlin"
sorts: 1
terms: "Kotlin, String, String Template, Variable, println, uppercase, ifEmpty"
owner: "Maulana Malik Ibrahim"
description: "Practice understanding the use of Strings and String Templates in Kotlin by creating greeting messages and exploring five code examples with their outputs."
---

# Tantangan Kode String Kotlin (*Kotlin String Code Challenge*)

## General

### 1. Pengertian String Kotlin

String adalah tipe data dalam Kotlin yang digunakan untuk menyimpan kumpulan karakter, seperti huruf, angka, simbol, dan teks.

String biasanya ditulis menggunakan tanda petik dua (`"`).

Contoh:

```kotlin
val name = "John"
val message = "Hello, World!"
```

Pada contoh tersebut, variabel `name` menyimpan teks `"John"`, sedangkan variabel `message` menyimpan teks `"Hello, World!"`.

### 2. Pengertian String Template

String Template adalah fitur Kotlin yang memungkinkan nilai variabel atau hasil ekspresi dimasukkan langsung ke dalam sebuah String.

Kotlin menyediakan dua bentuk String Template:

- **Simple Template (`$`):** digunakan untuk memasukkan nilai variabel.
- **Expression Template (`${}`):** digunakan untuk memasukkan ekspresi atau operasi tertentu.

Contoh:

```kotlin
fun main() {
    val name = "John"
    val age = 20

    println("Hello, $name")
    println("Age: $age")
}
```

Output:

```text
Hello, John
Age: 20
```

### 3. Variabel `val` dan `var`

Kotlin menyediakan dua kata kunci utama untuk membuat variabel, yaitu `val` dan `var`.

| Kata Kunci | Fungsi |
|---|---|
| `val` | Membuat variabel yang referensinya tidak dapat diubah setelah diinisialisasi. |
| `var` | Membuat variabel yang nilainya dapat diubah. |

Contoh:

```kotlin
fun main() {
    val name = "John"
    var age = 20

    age = 21

    println(name)
    println(age)
}
```

Output:

```text
John
21
```

Variabel `name` menggunakan `val` sehingga tidak dapat diberi nilai baru. Sementara itu, variabel `age` menggunakan `var` sehingga nilainya dapat diperbarui.

### 4. Menggabungkan String

Kotlin memungkinkan beberapa variabel String digabungkan menjadi satu teks.

Penggabungan dapat dilakukan menggunakan operator `+` maupun String Template.

Contoh menggunakan operator `+`:

```kotlin
fun main() {
    val first = "Siti"
    val last = "Aminah"

    println(first + " " + last)
}
```

Output:

```text
Siti Aminah
```

Contoh menggunakan String Template:

```kotlin
fun main() {
    val first = "Siti"
    val last = "Aminah"

    println("$first $last")
}
```

Output:

```text
Siti Aminah
```

### 5. Menggunakan Ekspresi dalam String Template

Selain memasukkan variabel, Kotlin juga memungkinkan penggunaan ekspresi di dalam String Template dengan tanda `${}`.

Contoh:

```kotlin
fun main() {
    val name = "andi"

    println("Hello, ${name.uppercase()}")
}
```

Output:

```text
Hello, ANDI
```

Metode `uppercase()` digunakan untuk mengubah seluruh huruf dalam String menjadi huruf kapital.

### 6. Menggunakan Nilai Bawaan

Kotlin menyediakan fungsi `ifEmpty()` untuk memberikan nilai pengganti apabila sebuah String kosong.

Contoh:

```kotlin
fun main() {
    val name = ""

    println("Hello, ${name.ifEmpty { "Guest" }}")
}
```

Output:

```text
Hello, Guest
```

Pada contoh tersebut, karena variabel `name` berisi String kosong, fungsi `ifEmpty()` mengembalikan teks `"Guest"`.

## Attributes

Kotlin memiliki beberapa properti dan fungsi String yang dapat digunakan untuk mengolah teks.

| Properti / Fungsi | Fungsi |
|---|---|
| `length` | Menghitung jumlah karakter dalam String. |
| `uppercase()` | Mengubah seluruh huruf menjadi huruf kapital. |
| `lowercase()` | Mengubah seluruh huruf menjadi huruf kecil. |
| `isEmpty()` | Memeriksa apakah String kosong. |
| `ifEmpty()` | Memberikan nilai pengganti jika String kosong. |
| `trim()` | Menghapus spasi di awal dan akhir String. |
| `replace()` | Mengganti bagian teks dengan teks lain. |
| `plus()` | Menggabungkan String dengan nilai lainnya. |

Contoh penggunaan:

```kotlin
fun main() {
    val name = "John"

    println(name.length)
    println(name.uppercase())
    println(name.lowercase())
}
```

Output:

```text
4
JOHN
john
```

## Example

### 1. Solusi Dasar

Contoh ini merupakan penyelesaian dasar tantangan String Kotlin. Variabel `name` menyimpan nama `"John"`, kemudian String Template digunakan untuk menampilkan pesan sapaan.

**Code Snippet:**

```kotlin
fun main() {
    val name = "John"

    println("Hello, $name")
}
```

**Output:**

```text
Hello, John
```

### 2. Sapaan dengan `var`

Contoh ini menggunakan `var` untuk membuat variabel yang nilainya dapat diubah.

Variabel `name` menyimpan nama `"Budi"` dan kemudian ditampilkan menggunakan String Template.

**Code Snippet:**

```kotlin
fun main() {
    var name = "Budi"

    println("Hello, $name")
}
```

**Output:**

```text
Hello, Budi
```

### 3. Menggabungkan Nama Depan dan Belakang

Contoh ini menunjukkan cara menggabungkan dua variabel String menggunakan String Template.

Variabel `first` menyimpan nama depan, sedangkan `last` menyimpan nama belakang.

**Code Snippet:**

```kotlin
fun main() {
    val first = "Siti"
    val last = "Aminah"

    println("Hello, $first $last")
}
```

**Output:**

```text
Hello, Siti Aminah
```

### 4. Ekspresi Huruf Kapital

Contoh ini menggunakan `uppercase()` di dalam Expression Template untuk mengubah nama menjadi huruf kapital.

Tanda `${}` digunakan karena bagian yang dimasukkan merupakan ekspresi fungsi.

**Code Snippet:**

```kotlin
fun main() {
    val name = "andi"

    println("Hello, ${name.uppercase()}")
}
```

**Output:**

```text
Hello, ANDI
```

### 5. Nilai Bawaan Jika Kosong

Contoh ini menggunakan fungsi `ifEmpty()` untuk memberikan nama pengganti ketika variabel `name` tidak berisi teks.

Jika String kosong, program menampilkan `"Guest"`.

**Code Snippet:**

```kotlin
fun main() {
    val name = ""

    println("Hello, ${name.ifEmpty { "Guest" }}")
}
```

**Output:**

```text
Hello, Guest
```

## Security and Privacy

Penggunaan String dalam Kotlin perlu memperhatikan beberapa hal agar data dan informasi yang diproses tetap aman.

1. **Input Validation:** periksa data teks yang dimasukkan pengguna sebelum digunakan dalam program.
2. **Sensitive Information:** hindari menyimpan kata sandi, token, atau informasi rahasia secara langsung dalam String biasa.
3. **Output Handling:** pastikan teks yang ditampilkan pada aplikasi web atau antarmuka lain ditangani dengan aman.
4. **Data Validation:** periksa apakah String kosong atau memiliki format yang sesuai sebelum diproses.
5. **Avoid Hardcoding:** hindari menuliskan informasi rahasia secara langsung di dalam kode sumber.

String Template hanya membantu memasukkan nilai ke dalam teks. Fitur tersebut tidak secara otomatis melakukan validasi atau pengamanan terhadap data.

## Technical Summary

String Kotlin merupakan tipe data untuk menyimpan dan mengolah teks.

Ringkasan materi:

- String digunakan untuk menyimpan kumpulan karakter.
- String ditulis menggunakan tanda petik dua (`"`).
- `val` digunakan untuk membuat variabel yang referensinya tidak dapat diubah.
- `var` digunakan untuk membuat variabel yang nilainya dapat diubah.
- String Template menggunakan tanda `$` untuk memasukkan variabel.
- Expression Template menggunakan `${}` untuk memasukkan ekspresi.
- `uppercase()` mengubah huruf menjadi kapital.
- `lowercase()` mengubah huruf menjadi kecil.
- `ifEmpty()` memberikan nilai pengganti jika String kosong.
- `println()` digunakan untuk menampilkan teks ke terminal.

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Nama Materi | Kotlin String Code Challenge |
| Bahasa Pemrograman | Kotlin |
| Jenis Data | String |
| Deklarasi Variabel | `val` dan `var` |
| String Template | `$variable` |
| Expression Template | `${expression}` |
| Fungsi Output | `println()` |
| Fungsi Pengolahan Teks | `uppercase()`, `lowercase()`, `ifEmpty()` |
| Ekstensi File | `.kt` |
| Fungsi Utama | `main()` |
| Dokumentasi Resmi | https://kotlinlang.org/docs/strings.html |

## Compatibility

String Template dan fungsi String merupakan bagian dari fitur dasar Kotlin dan tersedia pada lingkungan Kotlin modern.

| Lingkungan | Dukungan |
|---|---|
| Kotlin/JVM | Didukung |
| Kotlin/JS | Didukung |
| Kotlin/Native | Didukung |
| Kotlin Multiplatform | Didukung |
| Android | Didukung |
| IntelliJ IDEA | Didukung |
| Android Studio | Didukung |
| Kotlin Playground | Didukung |

Ketersediaan fungsi tertentu dapat bergantung pada versi Kotlin dan target platform yang digunakan.

## Reference

W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com/

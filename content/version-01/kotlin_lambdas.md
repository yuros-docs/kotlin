---
date: 2026-12-28T09:00:00+07:00
title: "Kotlin Lambdas"
group: "Kotlin"
sorts: 54
terms: "programming"
owner: 
- "Bella Safana Azzahara"
description: "An explanation of lambda expressions in Kotlin, including their definition, syntax, parameters, and application in lists using forEach, filter, map, count, and sortedBy."
---
## General

Lambda merupakan fungsi singkat yang tidak memiliki nama atau disebut juga *anonymous function*. Dalam bahasa pemrograman Kotlin, lambda ditulis menggunakan tanda kurung kurawal `{ }`. Lambda biasanya digunakan untuk menjalankan potongan kode sederhana yang diberikan kepada fungsi lain, misalnya untuk memproses atau menyaring data dalam sebuah list.

Berbeda dengan fungsi biasa yang menggunakan kata kunci `fun` dan nama fungsi, lambda dapat ditulis secara langsung tanpa perlu memberikan nama. Hal ini membuat penulisan kode menjadi lebih ringkas dan mudah digunakan untuk operasi sederhana.

Contoh fungsi biasa dan bentuk lambda:

```kotlin
// Fungsi biasa
fun double(x: Int): Int {
    return x * 2
}

// Bentuk lambda
val double = { x: Int -> x * 2 }
```

Pada lambda `{ x: Int -> x * 2 }`, bagian sebelum tanda panah `->` merupakan parameter, sedangkan bagian setelah tanda panah merupakan perintah yang dijalankan. Hasil dari bagian tersebut akan dikembalikan secara otomatis sehingga tidak perlu menggunakan kata kunci `return`.

Lambda juga dapat disimpan dalam variabel dan dipanggil seperti fungsi biasa. Selain itu, lambda sering digunakan bersama fungsi koleksi untuk melakukan pengolahan data secara lebih praktis.

## Attribute

Lambda dalam Kotlin memiliki beberapa karakteristik dan fitur yang dapat digunakan sesuai kebutuhan program.

### 1. Lambda Parameters

Parameter merupakan nilai yang diterima oleh lambda untuk diproses. Parameter ditulis sebelum tanda panah `->`, sedangkan perintah yang dijalankan ditulis setelahnya.

Contoh:

```kotlin
val add = { a: Int, b: Int -> a + b }
println(add(3, 4))
```

Output:

```text
7
```

Lambda dapat memiliki lebih dari satu parameter. Setiap parameter dipisahkan menggunakan tanda koma. Ketika lambda disimpan dalam variabel, tipe data parameternya dapat dituliskan secara langsung agar Kotlin mengetahui jenis nilai yang diterima.

### 2. Store a Lambda in a Variable

Lambda dapat disimpan ke dalam variabel menggunakan kata kunci `val`. Setelah disimpan, variabel tersebut dapat dipanggil seperti fungsi biasa.

Contoh:

```kotlin
val double = { x: Int -> x * 2 }

println(double(5))
println(double(8))
```

Output:

```text
10
16
```

Dengan cara ini, lambda dapat digunakan kembali tanpa perlu menuliskan ulang seluruh perintahnya.

### 3. Lambdas With Lists

Lambda sering digunakan bersama fungsi list. Beberapa fungsi koleksi Kotlin menerima lambda sebagai parameter dan menjalankannya untuk setiap elemen dalam list.

Salah satu contohnya adalah `forEach()`. Fungsi ini menjalankan perintah lambda untuk setiap item dalam list, sehingga dapat digunakan sebagai alternatif perulangan `for`.

Contoh:

```kotlin
val scores = listOf(8, 15, 3, 22, 11)

scores.forEach { score ->
    println(score)
}
```

Output:

```text
8
15
3
22
11
```

Ketika lambda menjadi satu-satunya argumen suatu fungsi, lambda dapat ditulis langsung setelah nama fungsi tanpa tanda kurung. Kotlin juga dapat mengetahui tipe data parameter berdasarkan isi list sehingga tipe parameter tidak harus dituliskan kembali.

### 4. The it Parameter

Jika lambda hanya memiliki satu parameter, nama parameter dan tanda panah `->` dapat dihilangkan. Kotlin secara otomatis menyediakan nama `it` untuk mewakili parameter tersebut.

Contoh:

```kotlin
val scores = listOf(8, 15, 3, 22, 11)

scores.forEach {
    println(it)
}
```

Output:

```text
8
15
3
22
11
```

Kode tersebut memiliki hasil yang sama dengan penggunaan parameter bernama `score`. Penggunaan `it` membuat penulisan lambda menjadi lebih singkat, terutama ketika hanya terdapat satu parameter.

### 5. Filter, Map, Count, and Sort

Kotlin menyediakan beberapa fungsi koleksi yang dapat digunakan bersama lambda untuk mengolah data dalam list.

| Fungsi | Kegunaan |
|---|---|
| `filter()` | Menghasilkan list baru yang hanya berisi elemen yang memenuhi kondisi lambda. |
| `map()` | Mengubah setiap elemen dalam list dan menghasilkan list baru. |
| `count()` | Menghitung jumlah elemen yang memenuhi kondisi lambda. |
| `sortedBy()` | Mengurutkan elemen berdasarkan nilai yang dihasilkan oleh lambda. |

Fungsi-fungsi tersebut membantu pengolahan data tanpa harus menulis perulangan dan kondisi secara manual.

## Example

Berikut lima contoh penggunaan lambda dalam Kotlin beserta kode dan hasil keluarannya.

### Code Snippet 1: Lambda dalam Variabel

Contoh ini menunjukkan cara menyimpan lambda dalam variabel dan menggunakannya untuk menggandakan sebuah angka.

```kotlin
fun main() {
    val double = { x: Int -> x * 2 }

    println(double(5))
    println(double(8))
}
```

**Output:**

```text
10
16
```

Penjelasan: Lambda disimpan dalam variabel `double`. Ketika dipanggil dengan nilai 5 dan 8, masing-masing nilai dikalikan dua sehingga menghasilkan 10 dan 16.

### Code Snippet 2: Lambda dengan Dua Parameter

Contoh ini menggunakan lambda yang menerima dua parameter untuk melakukan operasi penjumlahan.

```kotlin
fun main() {
    val add = { a: Int, b: Int -> a + b }

    println(add(10, 5))
    println(add(7, 3))
}
```

**Output:**

```text
15
10
```

Penjelasan: Lambda `add` menerima dua nilai bertipe `Int`, kemudian menjumlahkannya. Hasil perhitungan dikembalikan secara otomatis.

### Code Snippet 3: Menggunakan forEach dan it

Contoh ini menggunakan `forEach()` untuk menampilkan setiap elemen dalam list dengan memanfaatkan parameter otomatis `it`.

```kotlin
fun main() {
    val fruits = listOf("Apel", "Jeruk", "Mangga")

    fruits.forEach {
        println(it)
    }
}
```

**Output:**

```text
Apel
Jeruk
Mangga
```

Penjelasan: Fungsi `forEach()` menjalankan lambda untuk setiap elemen dalam list. Parameter `it` digunakan untuk mewakili buah yang sedang diproses.

### Code Snippet 4: Menggunakan filter dan map

Contoh ini menggabungkan fungsi `filter()` dan `map()` untuk memilih angka tertentu, kemudian mengubah nilai angka yang telah dipilih.

```kotlin
fun main() {
    val numbers = listOf(2, 5, 8, 10, 13)

    val result = numbers
        .filter { it > 5 }
        .map { it * 2 }

    println(result)
}
```

**Output:**

```text
[16, 20, 26]
```

Penjelasan: Fungsi `filter()` memilih angka yang lebih besar dari 5, yaitu 8, 10, dan 13. Selanjutnya, fungsi `map()` mengalikan setiap angka dengan 2 sehingga menghasilkan list baru berisi 16, 20, dan 26.

### Code Snippet 5: Menggunakan count dan sortedBy

Contoh ini menggunakan `count()` untuk menghitung jumlah angka yang memenuhi kondisi dan `sortedBy()` untuk mengurutkan nama berdasarkan panjang karakter.

```kotlin
fun main() {
    val scores = listOf(8, 15, 3, 22, 11)
    val names = listOf("Tobias", "Jenny", "Liam")

    val total = scores.count { it > 10 }
    val sortedNames = names.sortedBy { it.length }

    println(total)
    println(sortedNames)
}
```

**Output:**

```text
3
[Liam, Jenny, Tobias]
```

Penjelasan: Fungsi `count()` menghitung angka yang lebih besar dari 10. Terdapat tiga angka yang memenuhi kondisi tersebut. Sementara itu, `sortedBy()` mengurutkan nama berdasarkan jumlah karakter dari yang paling pendek hingga paling panjang.

## Security and Privacy

Penggunaan lambda dalam Kotlin dapat membantu membuat kode lebih ringkas dan terstruktur. Namun, programmer tetap perlu memperhatikan keamanan dan pengelolaan data ketika menggunakannya.

Beberapa hal yang perlu diperhatikan adalah:

1. **Validasi data:** Pastikan data yang diterima oleh lambda sesuai dengan kebutuhan program sebelum diproses.
2. **Pengelolaan parameter:** Gunakan parameter dengan tipe data yang tepat agar mengurangi kesalahan saat menjalankan program.
3. **Penggunaan data pribadi:** Hindari menampilkan atau menyebarkan informasi pribadi melalui perintah lambda tanpa perlindungan yang sesuai.
4. **Penggunaan fungsi koleksi:** Pastikan operasi seperti `filter()` dan `map()` tidak mengolah data sensitif secara sembarangan.
5. **Kejelasan kode:** Gunakan lambda yang sederhana dan mudah dipahami agar kesalahan logika lebih mudah ditemukan.

Lambda bukan fitur keamanan secara langsung. Keamanan program tetap bergantung pada cara programmer mengelola data, parameter, dan proses yang dijalankan.

## Technical Summary

Lambda dalam Kotlin merupakan fungsi tanpa nama yang dapat digunakan untuk menjalankan perintah tertentu. Lambda ditulis menggunakan tanda kurung kurawal `{ }` dan tanda panah `->` untuk memisahkan parameter dengan isi perintah.

Beberapa fitur teknis yang berkaitan dengan lambda meliputi:

* **Lambda Expression:** Fungsi tanpa nama yang ditulis dalam bentuk ekspresi.
* **Parameters:** Nilai yang diterima oleh lambda untuk diproses.
* **Variable:** Tempat menyimpan lambda agar dapat digunakan kembali.
* **forEach():** Menjalankan lambda untuk setiap elemen dalam list.
* **it:** Nama parameter otomatis ketika lambda hanya memiliki satu parameter.
* **filter():** Menyeleksi elemen berdasarkan kondisi tertentu.
* **map():** Mengubah setiap elemen menjadi nilai baru.
* **count():** Menghitung jumlah elemen yang memenuhi kondisi.
* **sortedBy():** Mengurutkan elemen berdasarkan hasil pengolahan lambda.

Dengan fitur tersebut, lambda dapat membantu programmer melakukan pengolahan data secara lebih ringkas tanpa harus selalu menggunakan fungsi biasa atau perulangan secara manual.

## Specifications

Spesifikasi teknis penggunaan lambda dalam Kotlin meliputi:

1. Menggunakan bahasa pemrograman Kotlin.
2. Lambda ditulis menggunakan tanda kurung kurawal `{ }`.
3. Parameter dan isi lambda dipisahkan dengan tanda panah `->`.
4. Lambda dapat memiliki satu atau lebih parameter.
5. Hasil ekspresi terakhir dalam lambda menjadi nilai yang dikembalikan secara otomatis.
6. Lambda dapat disimpan dalam variabel menggunakan `val`.
7. Lambda dapat digunakan sebagai argumen fungsi lain.
8. Jika hanya memiliki satu parameter, lambda dapat menggunakan parameter otomatis `it`.
9. Lambda dapat digunakan bersama fungsi koleksi seperti `forEach()`, `filter()`, `map()`, `count()`, dan `sortedBy()`.
10. Tipe data parameter dapat ditentukan secara eksplisit atau disimpulkan oleh Kotlin berdasarkan konteks penggunaannya.

## Compatibility

Lambda merupakan bagian dari bahasa Kotlin dan dapat digunakan bersama berbagai fitur serta struktur data yang tersedia.

| Teknologi atau Fitur | Bentuk Kompatibilitas |
|---|---|
| Kotlin Functions | Lambda dapat digunakan sebagai argumen fungsi atau disimpan dalam variabel. |
| Kotlin Lists | Lambda dapat digunakan untuk memproses elemen dalam list. |
| Kotlin Collections | Lambda mendukung operasi pengolahan data pada koleksi. |
| Kotlin Variables | Lambda dapat disimpan dan dipanggil melalui variabel. |
| Kotlin Data Types | Parameter lambda dapat menggunakan tipe data seperti `Int`, `String`, dan tipe lainnya. |
| Kotlin Android Development | Lambda dapat digunakan dalam pengembangan aplikasi Android, misalnya untuk menangani tindakan pengguna. |
| Kotlin Standard Library | Fungsi seperti `forEach()`, `filter()`, `map()`, `count()`, dan `sortedBy()` mendukung penggunaan lambda. |

## Reference

W3Schools. (n.d.). *Kotlin lambdas*. https://www.w3schools.com/kotlin/kotlin_lambdas.php

---
date: 2026-12-29 01:28:00 +0700
title: "Kotlin Sets"
group: "Kotlin"
sorts: 58
terms: "programing"
owner: Ayu Kamila
description: "Understanding Kotlin Sets: unique data characteristics, the use of mutable sets, adding and removing items, checking data, iterating, and removing duplicates from a List."
---

## General
Dalam Kotlin, Set merupakan salah satu jenis koleksi (collection) yang digunakan untuk menyimpan sekumpulan data. Set memiliki karakteristik khusus, yaitu setiap item hanya dapat muncul satu kali. Berbeda dengan List yang dapat menyimpan item yang sama berkali-kali, Set secara otomatis menghilangkan item duplikat.
Misalnya, seseorang mengunjungi Jepang sebanyak dua kali. Dalam sebuah Set, nama Jepang tetap hanya disimpan satu kali karena Set tidak menyimpan item yang sama lebih dari satu kali.
Untuk membuat Set, Kotlin menyediakan fungsi setOf(). Jumlah item yang tersimpan dapat diketahui menggunakan properti size.

### Sets
Set dibuat menggunakan fungsi setOf(). Fungsi ini menghasilkan koleksi yang bersifat read-only, artinya item di dalamnya tidak dapat ditambahkan atau dihapus setelah Set dibuat.
Jika terdapat item yang sama lebih dari satu kali, Kotlin hanya akan menyimpan satu item tersebut.
```
fun main() {
    val countries = setOf("Norway", "Japan", "Brazil", "Japan")

    println(countries)
    println(countries.size)
}
```
Pada contoh tersebut, negara Jepang ditulis sebanyak dua kali. Namun, Set hanya menyimpan Jepang satu kali. Oleh karena itu, jumlah item yang dihitung adalah tiga, bukan empat.

### Mutable Sets
Set yang dibuat menggunakan setOf() bersifat read-only. Jika ingin menambahkan atau menghapus item, kita dapat menggunakan mutableSetOf().
Mutable Set memungkinkan perubahan terhadap isi koleksi. Untuk menambahkan item, digunakan fungsi add(). Jika item yang ditambahkan sudah tersedia, Set tidak akan mengalami perubahan karena setiap item hanya boleh muncul satu kali.
```
fun main() {
    val countries = mutableSetOf("Norway", "Japan")

    countries.add("Brazil")
    countries.add("Japan")

    println(countries)
}
```
Pada kode tersebut, Brazil berhasil ditambahkan ke dalam Set. Sementara itu, Jepang tidak ditambahkan kembali karena sudah tersedia sebelumnya.

### Remove and Check Items
Kotlin menyediakan fungsi remove() untuk menghapus item tertentu dari Set. Selain itu, fungsi contains() digunakan untuk memeriksa apakah suatu item terdapat dalam Set.
Fungsi contains() menghasilkan nilai true apabila item ditemukan dan false apabila item tidak ditemukan. Setelah item dihapus, jumlah data yang tersisa dapat diperiksa menggunakan properti size.
```
fun main() {
    val countries = mutableSetOf("Norway", "Japan", "Brazil")

    countries.remove("Japan")

    println(countries.contains("Japan"))
    println(countries.contains("Norway"))
    println(countries.size)
}
```
Pada contoh tersebut, Jepang dihapus dari Set. Ketika diperiksa menggunakan contains(), hasilnya adalah false karena Jepang sudah tidak tersedia. Sementara itu, Norwegia masih terdapat dalam Set sehingga menghasilkan true. Jumlah item yang tersisa adalah dua.

### Loop Through a Set
Set tidak memiliki indeks (index) seperti List atau Array. Oleh karena itu, item dalam Set tidak dapat diakses menggunakan posisi tertentu, misalnya countries[0].
Untuk menampilkan seluruh item dalam Set, kita dapat menggunakan perulangan for. Perulangan tersebut akan mengakses setiap item yang terdapat dalam koleksi.
```
fun main() {
    val countries = setOf("Norway", "Japan", "Brazil")

    for (country in countries) {
        println(country)
    }
}
```
Pada contoh tersebut, perulangan for digunakan untuk membaca setiap negara yang tersimpan dalam Set. Seluruh nama negara kemudian ditampilkan satu per satu.

### Remove Duplicates From a List
Selain digunakan untuk menyimpan data unik, Set juga dapat dimanfaatkan untuk menghilangkan data duplikat dari sebuah List.
Kotlin menyediakan fungsi toSet() untuk mengubah List menjadi Set. Ketika proses konversi dilakukan, item yang sama hanya akan disimpan satu kali.
Misalnya, sebuah toko mencatat nama setiap pengunjung. Jika terdapat pengunjung yang datang lebih dari satu kali, nama mereka akan tercatat berulang. Dengan mengubah List menjadi Set, kita dapat mengetahui jumlah pengunjung yang berbeda.
```
fun main() {
    val visitors = listOf("John", "Liam", "John", "Jenny", "Liam")

    val uniqueVisitors = visitors.toSet()

    println(uniqueVisitors)
    println(uniqueVisitors.size)
}
```
Pada contoh tersebut, nama John dan Liam masing-masing muncul dua kali dalam List. Setelah diubah menjadi Set menggunakan toSet(), setiap nama hanya tersimpan satu kali. Dengan demikian, terdapat tiga pengunjung yang berbeda.

## Attribute
- **Set (setOf()):** Membuat koleksi yang hanya menyimpan setiap item satu kali dan bersifat read-only.
- **Mutable Set (mutableSetOf()):** Membuat Set yang isinya dapat diubah.
- **Add (add()):** Menambahkan item ke dalam Mutable Set.
- **Remove (remove()):** Menghapus item tertentu dari Set.
- **Contains (contains()):** Memeriksa keberadaan item dan menghasilkan true atau false.
- **Size (size):** Mengetahui jumlah item yang terdapat dalam Set.
- **For Loop:** Mengakses setiap item dalam Set karena Set tidak memiliki indeks.
- **To Set (toSet()):** Mengubah List menjadi Set untuk menghilangkan item duplikat.

## Example
###  code snipet 1: Membuat Set dengan Data Negara
Contoh ini menunjukkan pembuatan Set menggunakan setOf(). Meskipun Jepang ditulis dua kali, Set hanya menyimpan satu item Jepang.
```
fun main() {
    val countries = setOf("Korea", "Japan", "China", "Japan")

    println(countries)
    println(countries.size)
}
```
**Output:**
```
[Korea, Japan, China]
3
```
**Penjelasan:** Fungsi setOf() membuat koleksi yang hanya menyimpan item unik. Nama Jepang yang ditulis dua kali hanya dihitung satu kali sehingga jumlah seluruh item adalah tiga.

###  code snipet 2: Menambahkan Item ke dalam Mutable Set
Mutable Set memungkinkan pengguna menambahkan item menggunakan fungsi add(). Apabila item sudah tersedia, penambahan tidak akan menghasilkan duplikasi.
```
fun main() {
    val foods = mutableSetOf("Mie ayam", "Ayam goreng")

    foods.add("Bakso")
    foods.add("Mie ayam")

    println(foods)
    println(foods.size)
}
```
**Output:**
```
[Mie ayam, Ayam goreng, Bakso]
3
```
**Penjelasan:** Bakso berhasil ditambahkan ke dalam Set. Sementara itu, Mie ayam tidak ditambahkan kembali karena sudah tersedia. Jumlah item dalam Set tetap tiga.

###  code snipet 3: Menghapus dan Memeriksa Item
Contoh ini memperlihatkan penggunaan remove() untuk menghapus item dan contains() untuk memeriksa keberadaan item dalam Set.
```
fun main() {
    val foods = mutableSetOf("Mie ayam", "Ayam goreng", "Bakso")

    foods.remove("Ayam goreng")

    println(foods.contains("Ayam goreng"))
    println(foods.contains("Bakso"))
    println(foods.size)
}
```
**Output:**
```
false
true
2
```
  **Penjelasan:** Ayam goreng dihapus dari Set sehingga pemeriksaan menggunakan contains() menghasilkan false. Bakso masih tersedia sehingga menghasilkan true. Jumlah item yang tersisa adalah dua.

###  code snipet 4: Menampilkan Item Set dengan Perulangan
Set tidak memiliki indeks sehingga item di dalamnya diakses menggunakan perulangan for. Contoh berikut menampilkan seluruh nama hewan yang tersimpan dalam Set.
```
fun main() {
    val animals = setOf("Kucing", "Kelinci", "Burung")

    for (animal in animals) {
        println(animal)
    }
}
```
**Output:**
```
Kucing
Kelinci
Burung
```
**Penjelasan:** Perulangan for membaca setiap item dalam Set dan menampilkannya satu per satu. Dengan cara ini, seluruh data dapat diakses tanpa menggunakan indeks.

###  code snipet 5: Menghilangkan Duplikasi dari List
Fungsi toSet() dapat digunakan untuk mengubah List menjadi Set. Contoh berikut menunjukkan pengolahan data nama pengunjung yang memiliki beberapa nama berulang.
```
fun main() {
    val visitors = listOf("Andi", "Budi", "Andi", "Citra", "Budi")

    val uniqueVisitors = visitors.toSet()

    println(uniqueVisitors)
    println(uniqueVisitors.size)
}
```
**Output:**
```
[Andi, Budi, Citra]
3
```
**Penjelasan:** List awal memiliki lima item dengan beberapa nama yang berulang. Setelah dikonversi menggunakan toSet(), nama yang sama hanya disimpan satu kali. Hasilnya terdapat tiga nama pengunjung yang berbeda.

## Security and Privacy
Set dapat membantu menghindari penyimpanan data yang sama secara berulang. Penggunaan setOf() sesuai untuk data yang tidak perlu diubah, sedangkan mutableSetOf() digunakan ketika data perlu ditambahkan atau dihapus. Pemilihan jenis Set perlu disesuaikan dengan kebutuhan pengelolaan data dalam program.

## Technical Summary
Set merupakan koleksi Kotlin yang menyimpan setiap item hanya satu kali sehingga tidak memiliki data duplikat. Fungsi setOf() digunakan untuk membuat Set yang bersifat read-only, sedangkan mutableSetOf() digunakan untuk membuat Set yang dapat diubah. Penambahan item dilakukan menggunakan add(), penghapusan menggunakan remove(), dan pemeriksaan item menggunakan contains(). Jumlah item dapat diketahui melalui size. Karena Set tidak memiliki indeks, item diakses menggunakan perulangan for. Selain itu, toSet() dapat digunakan untuk mengubah List menjadi Set sekaligus menghilangkan data duplikat.

## Spesifications
Bahasa: Kotlin. Jenis koleksi: Set. Pembuatan Set: setOf() dan mutableSetOf(). Penambahan item: add(). Penghapusan item: remove(). Pemeriksaan item: contains(). Penghitungan jumlah item: size. Perulangan: for. Konversi List menjadi Set: toSet().

## Compability
| Teknologi | Dukungan / keterangan |
|---|---|
| Kotlin/JVM | Mendukung penggunaan Set dan Mutable Set pada program Kotlin berbasis JVM. |
| Kotlin/JS | Mendukung penggunaan koleksi Set Kotlin pada target JavaScript. |
| Kotlin/Native | Mendukung penggunaan koleksi Set Kotlin pada target Native. |
| Kotlin Playground | Dapat digunakan untuk mencoba contoh kode Kotlin Sets secara langsung. |

## Reference
- W3Schools. (n.d.). Kotlin Sets. https://www.w3schools.com/kotlin/kotlin_sets.php 

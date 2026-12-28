---
date: 2026-12-27T09:00:00+07:00
title: "Kotlin Collections"
group: "Kotlin"
sorts: 54
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "Introduction to Kotlin Collections (List, Set, and Map) and the difference between read-only and mutable collections."
---

## General

Pada *array*, banyak nilai dapat disimpan dalam satu variabel, tetapi ukurannya tetap. *Array* berisi 3 item akan selalu berisi 3 item: kamu tidak dapat menambah item keempat atau menghapus item yang ada.

Sering kali jumlah nilai tidak diketahui sejak awal. Contohnya daftar belanja, yang bertambah saat kamu menambahkan barang dan berkurang saat kamu membelinya.

***Collection*** adalah sekelompok nilai, mirip dengan *array*. Bedanya, *mutable collection* dapat membesar dan mengecil. *Collection* juga memiliki banyak fungsi, misalnya untuk mengurutkan, mencari, dan menghitung nilai.

### Tipe-Tipe Collection

| Tipe | Yang disimpan | Gunakan saat |
| :--- | :--- | :--- |
| `List` | Item secara berurutan, boleh duplikat | Urutan itu penting, seperti lagu dalam *playlist* |
| `Set` | Item unik tanpa duplikat | Item tidak boleh sama, seperti daftar negara yang pernah dikunjungi |
| `Map` | Pasangan kunci (*key*) dan nilai (*value*) | Mencari nilai berdasarkan kunci, seperti nomor telepon berdasarkan nama |

Untuk membuatnya, gunakan `listOf()`, `setOf()`, dan `mapOf()`:

```kotlin
val cars = listOf("Volvo", "BMW", "Volvo")
val colors = setOf("red", "green", "red")
val ages = mapOf("John" to 30, "Jenny" to 25)

println(cars)    // [Volvo, BMW, Volvo]
println(colors)  // [red, green]
println(ages)    // {John=30, Jenny=25}
```

*List* menyimpan kedua item `"Volvo"`, sedangkan *set* hanya menyimpan satu `"red"`. Pada *map*, kata `to` menghubungkan setiap kunci dengan nilainya.

### Read-only dan Mutable Collections

*Collection* yang dibuat dengan `listOf()`, `setOf()`, atau `mapOf()` bersifat *read-only*. Item dapat dibaca, tetapi tidak dapat ditambah, dihapus, atau diubah:

```kotlin
val fruits = listOf("Apple", "Banana")
fruits.add("Cherry") // Error
```

Untuk membuat *collection* yang dapat diubah, gunakan `mutableListOf()`, `mutableSetOf()`, atau `mutableMapOf()`:

```kotlin
val fruits = mutableListOf("Apple", "Banana")
fruits.add("Cherry")
println(fruits)  // [Apple, Banana, Cherry]
```

> **Catatan:** `val` hanya berarti variabel tersebut selalu memegang *collection* yang sama. Isi *mutable collection* tetap dapat berubah.

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | Kotlin |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | Null Safety |
| Materi lanjutan | Lists, Sets, dan Maps |
| Tags | -- |

## Example

### Code Snippet 1: Membuat dan Menampilkan `List`, `Set`, dan `Map`

```kotlin
fun main() {
    val playlist = listOf("Disenchanted", "Welcome To The Black Parade", "Disenchanted")
    val hobi = setOf("Makan", "Tidur", "Makan", "Game")
    val nilaiUjian = mapOf("Algoritma" to 99, "Katalogisasi" to 90)

    println("Playlist: $playlist")
    println("Hobi Unik: $hobi")
    println("Nilai Ujian: $nilaiUjian")
}
```

**Output:**

```text
Playlist: [Disenchanted, Welcome To The Black Parade, Disenchanted]
Hobi Unik: [Makan, Tidur, Game]
Nilai Ujian: {Algoritma=99, Katalogisasi=90}
```

### Code Snippet 2: Menambah dan Menghapus Item di `mutableListOf()`

```kotlin
fun main() {
    val daftarBelanja = mutableListOf("Beras", "Telur")
    daftarBelanja.add("Minyak Goreng")
    daftarBelanja.add("Gula")
    daftarBelanja.remove("Telur")

    println("Daftar belanja saat ini: $daftarBelanja")
    println("Jumlah barang: ${daftarBelanja.size}")
}
```

**Output:**

```text
Daftar belanja saat ini: [Beras, Minyak Goreng, Gula]
Jumlah barang: 3
```

### Code Snippet 3: Menghilangkan Duplikat dengan `mutableSetOf()`

```kotlin
fun main() {
    val kotaTujuan = mutableSetOf("Tokyo", "Seoul")
    kotaTujuan.add("Beijing")
    kotaTujuan.add("Tokyo") // Tidak ditambahkan karena sudah ada

    println("Kota yang akan dikunjungi: $kotaTujuan")
}
```

**Output:**

```text
Kota yang akan dikunjungi: [Tokyo, Seoul, Beijing]
```

### Code Snippet 4: Mengubah dan Menambah Data pada `mutableMapOf()`

```kotlin
fun main() {
    val stokBuku = mutableMapOf("Kotlin Dasar" to 5, "Struktur Data" to 3)
    stokBuku["Algoritma"] = 7          // Menambah pasangan baru
    stokBuku["Kotlin Dasar"] = 4       // Memperbarui nilai

    println("Stok terbaru: $stokBuku")
    println("Stok Kotlin Dasar: ${stokBuku["Kotlin Dasar"]}")
}
```

**Output:**

```text
Stok terbaru: {Kotlin Dasar=4, Struktur Data=3, Algoritma=7}
Stok Kotlin Dasar: 4
```

### Code Snippet 5: Mengurutkan dan Mencari di dalam `List`

```kotlin
fun main() {
    val angka = listOf(40, 10, 30, 20)
    val urut = angka.sorted()
    val adaDuaPuluh = angka.contains(20)

    println("Data asli: $angka")
    println("Setelah diurutkan: $urut")
    println("Apakah ada angka 20? $adaDuaPuluh")
}
```

**Output:**

```text
Data asli: [40, 10, 30, 20]
Setelah diurutkan: [10, 20, 30, 40]
Apakah ada angka 20? true
```
## Security

--

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *Kotlin collections*. Retrieved December 27, 2026, from https://www.w3schools.com/kotlin/kotlin_collections.php

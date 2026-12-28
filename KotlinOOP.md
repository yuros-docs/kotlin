---
date: 2026-12-26T09:00:00+07:00
title: "Kotlin OOP (Object-Oriented Programming)"
group: "kotlin"
sorts: 67
terms: "programing"
owner: Nayla Farah Nursetyowati 
description: "Penjelasan dan contoh dasar OOP, class, dan object pada Kotlin"
---

## General

OOP (*Object-Oriented Programming*) adalah cara menyusun program berdasarkan object yang menyimpan data sekaligus fungsi. Pendekatan ini cocok untuk kode yang mudah dikembangkan, digunakan ulang, dan dirawat.

Kelebihannya dibanding pemrograman prosedural:

- Struktur program lebih jelas.
- Pengulangan kode berkurang (prinsip DRY).
- Komponen dapat digunakan ulang sehingga pengembangan lebih singkat.

## Attribute

| Atribut | Arti |
|---|---|
| `class` | Cetakan untuk membuat object |
| Object | Instance dari sebuah class |
| Properti | Data milik object (`val`, `var`) |
| Fungsi anggota | Perilaku object (`fun`) |
| Constructor | Bagian untuk memberi nilai awal object |
| `open` / `override` | Mengizinkan dan mengganti perilaku pada pewarisan |

## Example

Semua contoh dikompilasi dan dijalankan dengan Kotlin 2.2.21 (JVM, Java 21).

###  code snipet 1

**Prosedural dibandingkan OOP**

**Parafrase:** pemrograman prosedural berfokus pada fungsi yang mengolah data secara terpisah. OOP menggabungkan data dan fungsi ke dalam satu objek.

```kotlin
// Prosedural: data dan fungsi terpisah
fun sapa(nama: String) = println("Halo, $nama (prosedural)")

// OOP: data dan fungsi menjadi satu
class Orang(val nama: String) {
    fun sapa() = println("Halo, $nama (OOP)")
}

fun main() {
    sapa("Budi")
    Orang("Sari").sapa()
}
```

Output:

```text
Halo, Budi (prosedural)
Halo, Sari (OOP)
```

###  code snipet 2

**Class dan object: Fruit**

 class adalah cetakan, sedangkan object adalah wujud nyata (*instance*) dari cetakan itu. `Fruit` adalah class; Apple, Banana, dan Mango adalah object.

```kotlin
class Fruit(val name: String)

fun main() {
    val apple = Fruit("Apple")
    val banana = Fruit("Banana")
    val mango = Fruit("Mango")

    println(apple.name)
    println(banana.name)
    println(mango.name)
}
```

Output:

```text
Apple
Banana
Mango
```

###  code snipet 3

**Object mewarisi properti dan fungsi class: Car**

setiap object yang dibuat memiliki semua properti dan fungsi dari class-nya, tetapi nilai datanya bisa berbeda.

```kotlin
class Car(val brand: String, var speed: Int = 0) {
    fun accelerate(amount: Int) {
        speed += amount
        println("$brand melaju $speed km/jam")
    }
}

fun main() {
    val volvo = Car("Volvo")
    val audi = Car("Audi")
    val toyota = Car("Toyota")

    volvo.accelerate(40)
    audi.accelerate(60)
    toyota.accelerate(50)
}
```

Output:

```text
Volvo melaju 40 km/jam
Audi melaju 60 km/jam
Toyota melaju 50 km/jam
```

###  code snipet 4

**Prinsip DRY (Don't Repeat Yourself)**

 kode yang dipakai berulang cukup ditulis di satu tempat, sehingga lebih mudah dirawat, diubah, dan diperbaiki.

```kotlin
class Kasir(private val pajakPersen: Int) {
    fun total(harga: Int) = harga + harga * pajakPersen / 100
}

fun main() {
    val kasir = Kasir(10)
    for (harga in listOf(10000, 25000, 40000)) {
        println("Harga $harga -> total ${kasir.total(harga)}")
    }
}
```

Output:

```text
Harga 10000 -> total 11000
Harga 25000 -> total 27500
Harga 40000 -> total 44000
```

###  code snipet 5

**Struktur jelas dan dapat digunakan ulang**

OOP membuat program tersusun dan komponennya bisa dipakai kembali. Contoh ini memakai pewarisan (*inheritance*), materi pengembangan di luar halaman tersebut.

```kotlin
open class Hewan(val nama: String) {
    open fun suara() = "..."
    fun perkenalan() = println("$nama bersuara ${suara()}")
}

class Kucing : Hewan("Kucing") {
    override fun suara() = "meong"
}

class Anjing : Hewan("Anjing") {
    override fun suara() = "guk"
}

fun main() {
    listOf(Kucing(), Anjing()).forEach { it.perkenalan() }
}
```

Output:

```text
Kucing bersuara meong
Anjing bersuara guk
```

## Security and Privacy

- Gunakan `private` untuk menyembunyikan data yang tidak boleh diakses dari luar class. Visibilitas bawaan Kotlin adalah `public`.
- `private` membatasi akses dalam kode, tetapi bukan enkripsi.
- Jangan menampilkan data pribadi melalui `println`, log, atau `toString()`.

## Technical Summary

- Class di Kotlin bersifat `final` secara bawaan, sehingga perlu `open` agar dapat diwarisi.
- Object dibuat tanpa kata kunci `new`.
- Semua class memiliki superclass yang sama, yaitu `Any`.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Paradigma | Berorientasi object (juga mendukung fungsional dan prosedural) |
| Pewarisan class | Satu superclass, dapat mengimplementasikan banyak interface |
| Versi pengujian | Kotlin 2.2.21, OpenJDK 21 |

## Compability

| Bahasa | Class | Pewarisan class | Membuat object |
|---|---|---|---|
| Kotlin | Ya | Tunggal | `Car("Volvo")` |
| Java | Ya | Tunggal | `new Car("Volvo")` |
| Python | Ya | Majemuk | `Car("Volvo")` |
| JavaScript | Ya | Tunggal | `new Car("Volvo")` |
| C++ | Ya | Majemuk | `Car car("Volvo");` |
| Rust | Tidak (`struct` dan `trait`) | Tidak ada | `Car::new("Volvo")` (konvensi) |

## Reference

- JetBrains. (n.d.). *Classes*. Kotlin Documentation. https://kotlinlang.org/docs/classes.html
- JetBrains. (n.d.). *Inheritance*. Kotlin Documentation. https://kotlinlang.org/docs/inheritance.html
- JetBrains. (n.d.). *Visibility modifiers*. Kotlin Documentation. https://kotlinlang.org/docs/visibility-modifiers.html
- W3Schools. (n.d.). *Kotlin OOP (object-oriented programming)*. https://www.w3schools.com/kotlin/kotlin_oop.php

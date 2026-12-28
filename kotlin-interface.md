---
date: 2026-12-27T23:37:00+07:00
title: "Kotlin Interfaces"
group: "Kotlin"
sorts: 66
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to using Interfaces in Kotlin, including how to implement them, functions with a body, and implementing multiple interfaces at once."
---

## General

Di dalam pemrograman Kotlin, **interface** merupakan salah satu cara (selain *abstract class*) untuk memastikan suatu *class* memiliki fungsi-fungsi tertentu. Secara sederhana, *interface* adalah daftar kontrak berupa fungsi yang wajib dimiliki oleh sebuah *class*. Untuk membuat sebuah *interface*, Anda cukup menggunakan kata kunci `interface`.

Berbeda dengan *class* biasa, *interface* tidak memiliki *constructor*, sehingga Anda tidak dapat membuat objek secara langsung dari sebuah *interface*.

## Attribute

Berikut adalah konsep dan aturan utama dalam penggunaan *interface* di Kotlin:

1. **Mendeklarasikan Interface**
   Gunakan kata kunci `interface` diikuti nama *interface*-nya. Fungsi di dalam *interface* boleh tidak memiliki isi (*body*), sehingga setiap *class* yang menggunakannya wajib menuliskan isi fungsinya sendiri.

2. **Mengimplementasikan Interface (`Implement an Interface`)**
   Ketika sebuah *class* menggunakan sebuah *interface*, proses ini disebut mengimplementasikan (*implement*) *interface*. Caranya adalah dengan menambahkan tanda titik dua `:` diikuti nama *interface* setelah nama *class*, lalu gunakan kata kunci `override` untuk mengisi fungsi-fungsi dari *interface* tersebut.
   *Catatan penting:* Tidak ada tanda kurung `()` setelah nama *interface* (berbeda saat mewarisi *class* yang memanggil *constructor* seperti `Animal()`), karena *interface* tidak memiliki *constructor*.

3. **Fungsi dengan Isi (`Functions With a Body`)**
   Sebuah fungsi di dalam *interface* juga dapat memiliki isi (*body*). *Class* yang mengimplementasikan *interface* tersebut akan otomatis mewarisi fungsi itu, sehingga hanya perlu melakukan `override` pada fungsi yang tidak memiliki *body* saja.

4. **Mengimplementasikan Banyak Interface (`Implement Two Interfaces`)**
   Dalam Kotlin, sebuah *class* hanya bisa mewarisi satu *class* induk (*parent class*), tetapi dapat mengimplementasikan banyak *interface* sekaligus. Untuk mengimplementasikan lebih dari satu *interface*, cukup pisahkan nama-nama *interface* tersebut dengan tanda koma `,`.

## Example

Berikut adalah 5 contoh kode Kotlin yang mendemonstrasikan penggunaan *interface* beserta output-nya:

### code snipet 1

Membuat dan mengimplementasikan *interface* dasar tanpa *body*:

```kotlin
interface Animal {
    fun sound()
}

class Pig : Animal {
    override fun sound() {
        println("The pig says: wee wee")
    }
}

fun main() {
    val myPig = Pig()
    myPig.sound()
}
```

**Output:**
```text
The pig says: wee wee
```

### code snipet 2

*Interface* dengan kombinasi fungsi tanpa *body* dan fungsi dengan *body*:

```kotlin
interface Animal {
    fun sound()

    fun sleep() {
        println("Zzz")
    }
}

class Dog : Animal {
    override fun sound() {
        println("The dog says: bow wow")
    }
}

fun main() {
    val myDog = Dog()
    myDog.sound()
    myDog.sleep()
}
```

**Output:**
```text
The dog says: bow wow
Zzz
```

### code snipet 3

Mengimplementasikan dua *interface* sekaligus pada satu *class*:

```kotlin
interface Animal {
    fun sound()
}

interface Pet {
    fun play()
}

class Dog : Animal, Pet {
    override fun sound() {
        println("The dog says: bow wow")
    }

    override fun play() {
        println("The dog plays with a ball")
    }
}

fun main() {
    val myDog = Dog()
    myDog.sound()
    myDog.play()
}
```

**Output:**
```text
The dog says: bow wow
The dog plays with a ball
```

### code snipet 4

Mengimplementasikan *interface* yang sama pada dua *class* berbeda (contoh: `Cat` dan `Bird`):

```kotlin
interface Hewan {
    fun bersuara()
}

class Kucing : Hewan {
    override fun bersuara() {
        println("Kucing berbunyi: Meong")
    }
}

class Burung : Hewan {
    override fun bersuara() {
        println("Burung berbunyi: Cuit cuit")
    }
}

fun main() {
    val kucing = Kucing()
    val burung = Burung()
    kucing.bersuara()
    burung.bersuara()
}
```

**Output:**
```text
Kucing berbunyi: Meong
Burung berbunyi: Cuit cuit
```

### code snipet 5

Contoh penerapan dua *interface* dengan fungsi *default* (`body`) untuk sistem perangkat elektronik:

```kotlin
interface BisaDinyalakan {
    fun nyalakan()
}

interface BisaDicas {
    fun cas() {
        println("Sedang mengisi daya...")
    }
}

class Smartphone : BisaDinyalakan, BisaDicas {
    override fun nyalakan() {
        println("Smartphone menyala!")
    }
}

fun main() {
    val hp = Smartphone()
    hp.nyalakan()
    hp.cas()
}
```

**Output:**
```text
Smartphone menyala!
Sedang mengisi daya...
```

## Security and Privacy

Penggunaan *interface* membantu membatasi akses dan kontrak perilaku antar komponen kode (*encapsulation*). *Class* yang memanggil objek melalui tipe *interface*-nya hanya dapat mengakses fungsi yang memang didefinisikan dalam kontrak *interface* tersebut, sehingga menyembunyikan detail implementasi internal yang tidak perlu diketahui bagian lain dari program.

## Technical Summary

Di Kotlin, *interface* mendukung fungsi abstrak (tanpa *body*) maupun fungsi konkret (dengan *body*). Kata kunci `override` wajib dituliskan saat *class* mengimplementasikan fungsi dari *interface*, sehingga mencegah kesalahan penulisan nama fungsi atau ketidaksengajaan menimpa fungsi lain. Karena tidak memiliki *constructor*, *interface* ditulis tanpa tanda kurung `()` saat diimplementasikan dan tidak bisa diinstansiasi langsung menjadi objek.

## Spesifications

| Fitur / Kata Kunci | Deskripsi | Catatan |
| :--- | :--- | :--- |
| `interface` | Mendefinisikan sebuah *interface* | Tidak memiliki *constructor* |
| `:` | Menghubungkan *class* dengan *interface* | Tanpa tanda kurung `()` setelah nama *interface* |
| `override` | Mengisi implementasi fungsi dari *interface* | Wajib untuk fungsi tanpa *body* |
| Fungsi dengan *body* | Implementasi *default* di dalam *interface* | Otomatis diwariskan tanpa harus di-*override* |
| Koma (`,`) | Memisahkan beberapa *interface* | Mendukung *multiple interface implementation* |

## Compability

| Aspek | Interface di Kotlin | Abstract Class di Kotlin |
| :--- | :--- | :--- |
| Memiliki *Constructor* | Tidak ada | Ada (ditulis dengan `()` saat pewarisan) |
| Instansiasi Objek Langsung | Tidak bisa | Tidak bisa |
| Jumlah Pewarisan per *Class* | Banyak *interface* (dipisah koma `,`) | Hanya 1 *parent class* |
| Fungsi dengan *Body* | Didukung | Didukung |

## Reference

- W3Schools. (n.d.). *Kotlin Interfaces*. Retrieved December 27, 2026, from https://www.w3schools.com/kotlin/kotlin_interfaces.php

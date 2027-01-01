---
date: 2026-12-29T02:37:00+07:00
title: "Kotlin Abstract Classes"
group: "Kotlin"
sorts: 59
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Guide to abstract classes in Kotlin, covering abstract vs. regular functions, inheritance rules, and overriding requirements in subclasses."
---
## General
Lewat pewarisan (inheritance), sebuah kelas bisa memakai properti dan fungsi milik kelas lain. Kadang kelas induk hanya berfungsi sebagai rancangan. Contohnya, babi dan anjing sama-sama hewan yang bersuara, tetapi tidak ada satu suara yang berlaku untuk semua hewan. Jadi, membuat objek "hewan" begitu saja tidak masuk akal.
 
**Kelas abstrak** adalah kelas yang tidak bisa dibuat menjadi objek dan hanya bisa diwarisi. Cara membuatnya dengan menulis `abstract` di depan `class`. Di dalamnya bisa ada:
- **Fungsi abstrak**, yaitu fungsi tanpa isi (tanpa kurung kurawal).
- **Fungsi biasa**, yaitu fungsi yang sudah berisi dan otomatis dimiliki semua kelas turunan.
 
**Mewarisi kelas abstrak:** kata `open` tidak diperlukan karena kelas abstrak selalu terbuka. Kelas turunan wajib mengisi setiap fungsi abstrak dengan menulis `override` di depannya.
 
**Tidak bisa dibuat objek:** jika dicoba, muncul pesan error bahwa instance (sebutan lain untuk objek) dari kelas abstrak tidak bisa dibuat.
 
**Semua turunan wajib override:** banyak kelas bisa mewarisi satu kelas abstrak. Masing-masing mengisi fungsi abstraknya sendiri dan berbagi fungsi biasa yang sama. Jika ada yang tidak mengisi, Kotlin memberi error.
 
**Tips:** pakai kelas abstrak jika beberapa kelas punya kode yang sama, tetapi ada bagian yang harus ditulis dengan cara masing-masing.
 
## Attribute
| Kata kunci | Fungsi |
|---|---|
| `abstract` | Menandai kelas atau fungsi abstrak |
| `override` | Menggantikan fungsi abstrak dari induk |
| `:` | Tanda pewarisan |
 
## Example
**1. Membuat kelas abstrak**
```kotlin
abstract class Kendaraan {
    abstract fun jalan()
    fun berhenti() = println("Berhenti")
}
```
**2. Mewarisi dan mengisi fungsi abstrak**
```kotlin
class Sepeda : Kendaraan() {
    override fun jalan() = println("Sepeda dikayuh")
}
```
**3. Memakai objek turunan**
```kotlin
fun main() {
    val s = Sepeda()
    s.jalan()
    s.berhenti()
}
```
**4. Objek dari kelas abstrak (salah)**
```kotlin
val k = Kendaraan() // Error
```
**5. Beberapa turunan sekaligus**
```kotlin
class Motor : Kendaraan() {
    override fun jalan() = println("Motor digas")
}
 
fun main() {
    listOf(Sepeda(), Motor()).forEach { it.jalan() }
}
```
 
## Security and Privacy
Tidak ada dampak langsung. Kelas abstrak mengatur struktur program, bukan mengamankan data.
 
## Technical Summary
Kelas abstrak = tidak bisa diinstansiasi, boleh berisi fungsi abstrak dan fungsi biasa, dan turunan konkretnya wajib mengisi semua fungsi abstrak.
 
## Spesifications
Aturan bahasa: fungsi abstrak tidak punya badan, dan kelas abstrak tidak perlu ditandai `open`.
 
## Compability
Berlaku di semua target Kotlin. Konsep serupa ada di Java dan C#. Berkaitan dengan *inheritance* dan *interface*.
 
## Reference
W3Schools, *Kotlin Abstract Classes*: https://www.w3schools.com/kotlin/kotlin_abstract.php

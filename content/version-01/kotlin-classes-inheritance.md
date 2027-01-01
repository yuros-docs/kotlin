---
date: 2026-12-27T09:00:00+07:00
title: "Kotlin Inheritance"
group: "kotlin inheritance"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan pewarisan class di Kotlin beserta contohnya."
---
## General
Di Kotlin, sebuah class bisa mewarisi properti dan function dari class lain. Class yang mewarisi disebut subclass (anak), sedangkan yang diwarisi disebut superclass (induk).
Superclass harus diberi kata `open` supaya bisa diwarisi. Cara mewarisinya adalah menulis nama subclass, titik dua `:`, lalu nama superclass diikuti `()`. Inheritance berguna supaya kode yang sudah ada bisa dipakai ulang.
## Attribute
| Bagian | Keterangan |
| --- | --- |
| `open` | mengizinkan class atau function diwarisi atau diubah |
| `:` | tanda untuk mewarisi superclass |
| `override` | menulis ulang function milik superclass |
| `super` | memanggil anggota milik superclass |
| `protected` | bisa diakses class itu dan turunannya |
## Example
###  code snipet 1
Akun Pengguna
```kotlin
open class User(val name: String) {
    fun login() = println("$name berhasil login")
}

class Admin(name: String) : User(name) {
    fun deletePost() = println("$name menghapus postingan")
}

fun main() {
    val admin = Admin("Rina")
    admin.login()
    admin.deletePost()
}
```
Output:
```
Rina berhasil login
Rina menghapus postingan
```
###  code snipet 2
Harga Tiket
```kotlin
open class Ticket(val basePrice: Int) {
    open fun price() = basePrice
}

class StudentTicket(basePrice: Int) : Ticket(basePrice) {
    override fun price() = basePrice / 2
}

fun main() {
    val tickets = listOf(Ticket(50000), StudentTicket(50000))
    tickets.forEach { println("Harga: Rp${it.price()}") }
}
```
Output:
```
Harga: Rp50000
Harga: Rp25000
```
###  code snipet 3
Notifikasi
```kotlin
open class Notification(protected val message: String) {
    open fun send() = println("Notifikasi: $message")
}

class EmailNotification(message: String) : Notification(message) {
    override fun send() = println("Email: $message")
}

class SmsNotification(message: String) : Notification(message) {
    override fun send() = println("SMS: $message")
}

fun main() {
    val queue: List<Notification> = listOf(
        EmailNotification("Tagihan sudah terbit"),
        SmsNotification("Paket sedang dikirim")
    )
    queue.forEach { it.send() }
}
```
Output:
```
Email: Tagihan sudah terbit
SMS: Paket sedang dikirim
```
###  code snipet 4
Gaji Karyawan
```kotlin
open class Employee(val name: String, private val salary: Int) {
    open fun totalPay() = salary
}

class Manager(name: String, salary: Int, private val bonus: Int) : Employee(name, salary) {
    override fun totalPay() = super.totalPay() + bonus
}

fun main() {
    val staff = listOf(
        Employee("Dimas", 5_000_000),
        Manager("Sari", 8_000_000, 2_000_000)
    )
    for (person in staff) {
        println("${person.name}: ${person.totalPay()}")
    }
}
```
Output:
```
Dimas: 5000000
Sari: 10000000
```
###  code snipet 5
Luas Bangun Datar
```kotlin
open class Shape(val name: String) {
    open fun area(): Double = 0.0

    fun describe() = println("$name, luas = ${area()}")
}

class Rectangle(private val width: Double, private val height: Double) : Shape("Persegi panjang") {
    override fun area() = width * height
}

class Triangle(private val base: Double, private val height: Double) : Shape("Segitiga") {
    override fun area() = 0.5 * base * height
}

fun main() {
    Rectangle(4.0, 5.0).describe()
    Triangle(6.0, 3.0).describe()
}
```
Output:
```
Persegi panjang, luas = 20.0
Segitiga, luas = 9.0
```
## Security and Privacy
- Data yang tidak perlu diakses dari luar sebaiknya dibuat `private`.
- Beri `open` hanya pada bagian yang memang boleh diubah.
- Nama dan gaji pada contoh hanya data rekaan.

## Technical Summary
Class di Kotlin secara bawaan bersifat final. Satu class hanya bisa mewarisi satu class, tetapi boleh memakai banyak interface. Semua class adalah turunan dari `Any`.
## Spesifications
Pewarisan class diatur dalam spesifikasi bahasa Kotlin. File kode Kotlin berekstensi `.kt`.
## Compability
| Teknologi | Keterangan |
| --- | --- |
| Kotlin/JVM | bisa dipakai bersama kode Java |
| Android | umum dipakai untuk membuat aplikasi |
| Kotlin/JS dan Kotlin/Native | konsep pewarisan juga berlaku |
## Reference
- JetBrains. (n.d.). Inheritance. Kotlin documentation. https://kotlinlang.org/docs/inheritance.html
- W3Schools. (n.d.). Kotlin inheritance. https://www.w3schools.com/kotlin/kotlin_inheritance.php

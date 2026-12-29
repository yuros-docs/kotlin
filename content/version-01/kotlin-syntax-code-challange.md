---
date: 2026-12-27T01:00:00+07:00
title: "Kotlin Syntax Code Challenge"
group: "Kotlin"
sorts: 44
terms: "Programing"
owner: Nayla Izzati
description: "An introduction to Kotlin syntax and code structure"
---

## General
Kotlin Syntax adalah aturan penulisan kode, program kotlin menggunakan fungsi ``main()`` sebagai titik awal untuk menjalankan kode. Kata kunci ``fun`` digunakan untuk mendeklarasikan fungsi, kode yang berada di dalam tanda kurung kurawal ``{}`` akan dieksekusi. Dalam bahasa pemerograman kotlin tidak diwajibkan penggunaan ``;`` pada akhir pernyataan kode. 

## Attribute
| Atribut | Keterangan |
|---|---|
|``fun`` | Kata kunci untuk mendeklarasikan fungsi |
|``main()`` | Fungsi untuk menjalankan program |
|``{}`` | Membatasi isis fungsi atau kode yang akan di eksekusi |
|``println()`` | Fugsi untuk menampilkan teks atau output |
|``args: Array<String>`` | Parameter pada fungsi ``main()`` |

## Example
###  code snipet 1
    fun main() {
        println("Selamat pagi!")
    }
output: Selamat pagi!

###  code snipet 2
    fun main(args: Array<String>) {
        println("Jadwal keberangkatan bus")
    }
output: Jadwal keberangkatan bus

## Reference
W3Schools. (n.d.). Kotlin syntax code challenge. Retrieved 28 December 2026, from https://www.w3schools.com/kotlin/kotlin_challenges_syntax.php

---
title: "Kotlin Collections"
desc: "Dokumentasi mengenai kerangka kerja dan struktur data koleksi dalam bahasa pemrograman Kotlin (List, Set, Map) beserta penggunaan logika Boolean."
thumbnail: "asset/thumbnail.webp"
author: 
- name: "Rizziq Akbar"
    role: "writer"
- name: "Rizziq Akbar"
    role: "tester"
published: "2026-12-28"
modified: "2026-12-28"
category:
- "kotlin"
- "programming"
- "documentation"
tags:
- "kotlin"
- "collections"
- "boolean"
---

# KotlinCollections

## General
`KotlinCollections` merujuk pada kerangka kerja dan struktur data koleksi dalam bahasa pemrograman Kotlin yang digunakan untuk menyimpan, mengelola, dan memanipulasi sekumpulan objek. Dalam ekosistem Kotlin, koleksi dibagi menjadi dua kategori utama: *read-only* (hanya baca) dan *mutable* (dapat diubah). Selain itu, pemahaman terhadap tipe data dasar seperti `Boolean` (`true` dan `false`) sangat penting dalam mengelola koleksi, terutama untuk operasi evaluasi kondisi, penyaringan (*filtering*), dan pemeriksaan keanggotaan elemen.

Tipe utama dalam `KotlinCollections`:
- **List**: Kumpulan elemen terurut yang memungkinkan elemen duplikat (`listOf()`, `mutableListOf()`).
- **Set**: Kumpulan elemen unik tanpa jaminan urutan tertentu (`setOf()`, `mutableSetOf()`).
- **Map**: Kumpulan pasangan kunci-nilai (*key-value pairs*) di mana setiap kunci bersifat unik (`mapOf()`, `mutableMapOf()`).

---

## Attributes
Informasi pelengkap mengenai properti dan metode umum yang sering digunakan pada `KotlinCollections`:

| Atribut / Metode | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `size` | `Int` | Mengembalikan jumlah total elemen di dalam koleksi. |
| `indices` | `IntRange` | Mengembalikan rentang indeks yang valid untuk `List` (dari `0` hingga `size - 1`). |
| `isEmpty()` | `Boolean` | Mengembalikan nilai `true` jika koleksi tidak memiliki elemen. |
| `isNotEmpty()` | `Boolean` | Mengembalikan nilai `true` jika koleksi memiliki setidaknya satu elemen. |
| `contains(element)` | `Boolean` | Memeriksa apakah elemen tertentu ada di dalam koleksi (dapat juga menggunakan operator `in`). |

---

## Example

### 1. Evaluasi Kondisi Boolean Dasar (Check Minimum Age)
Contoh dasar evaluasi ekspresi *boolean* yang sering diterapkan sebagai logika validasi data sebelum dimasukkan ke dalam koleksi.

```kotlin
fun main() {
    val age = 20
    val minAge = 18
    println(age >= minAge) // Output: true
}

W3Schools. (n.d.). Kotlin Booleans Code Challenge. Retrieved December 28, 2026, from https://www.w3schools.com/kotlin/kotlin_challenges_booleans.php

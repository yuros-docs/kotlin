---
date: 2026-12-29T03:01:00+07:00
title: "Kotlin Lists"
group: "Kotlin"
sorts: 56
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on Kotlin Lists, explaining the difference between immutable listOf() and mutable mutableListOf() with practical examples."
---

## General
**Kotlin Lists** adalah struktur data koleksi terurut (*ordered collection*) yang digunakan untuk menyimpan sekumpulan elemen secara berurutan dan memperbolehkan adanya elemen duplikat. Di Kotlin, `List` terbagi menjadi dua jenis utama: **read-only (immutable)** menggunakan `listOf()` dan **mutable** (dapat diubah isinya) menggunakan `mutableListOf()`.

## Attribute
Berikut adalah karakteristik utama dari `List` di Kotlin:
1. **Immutable vs Mutable**
   `listOf()` menghasilkan daftar yang tidak bisa ditambah, dihapus, atau diubah elemennya setelah dibuat. Sebaliknya, `mutableListOf()` memungkinkan penambahan (`add`), penghapusan (`remove`), dan pembaruan elemen.
2. **Akses Berdasarkan Indeks**
   Elemen di dalam list diurutkan mulai dari indeks `0` dan dapat diakses menggunakan tanda kurung siku `[index]` atau fungsi `get(index)`.
3. **Mendukung Duplikasi & Berbagai Tipe Data**
   Sebuah list dapat menampung nilai yang sama lebih dari satu kali, serta mendukung *type inference* otomatis dari Kotlin.

## Example
Berikut adalah 5 contoh kode Kotlin yang mendemonstrasikan penggunaan *Kotlin Lists* beserta output-nya:

### code snipet 1
Membuat *immutable list* berisi daftar anggota Hyunmoo Team 1 menggunakan `listOf()` dan mencetak elemen pertama:

```kotlin
fun main() {
    val squad = listOf("Agent Choi", "Agent Bronze", "Agent Grapes")
    println(squad[0])
}
```

**Output:**
```text
Agent Choi
```

### code snipet 2
Mengetahui jumlah elemen di dalam list menggunakan properti `.size`:

```kotlin
fun main() {
    val agencies = listOf("Daydream Inc.", "Supernatural Disaster Management Agency")
    println("Jumlah organisasi: ${agencies.size}")
}
```

**Output:**
```text
Jumlah organisasi: 2
```

### code snipet 3
Mengecek apakah suatu elemen ada di dalam list menggunakan operator `in`:
```kotlin
fun main() {
    val agents = listOf("Kim Soleum", "Roe Deer", "Agent Grapes")
    println("Kim Soleum" in agents)
}
```

**Output:**
```text
true
```

### code snipet 4
Membuat *mutable list* dengan `mutableListOf()`, lalu menambahkan dan menghapus elemen:

```kotlin
fun main() {
    val missions = mutableListOf("Lantai 1", "Lantai 2")
    missions.add("Lantai 3")
    missions.remove("Lantai 1")
    println(missions)
}
```

**Output:**
```text
[Lantai 2, Lantai 3]
```

### code snipet 5
Menggunakan perulangan `for` untuk menampilkan seluruh elemen di dalam list:

```kotlin
fun main() {
    val codes = listOf("A-01", "B-02", "C-03")
    for (code in codes) {
        println("Kode Anomali: $code")
    }
}
```

**Output:**
```text
Kode Anomali: A-01
Kode Anomali: B-02
Kode Anomali: C-03
```

## Security and Privacy
Gunakan **`listOf()` (*immutable list*)** secara default apabila data tidak perlu dimodifikasi. Pendekatan ini mencegah perubahan data yang tidak disengaja di bagian kode lain serta meningkatkan keamanan dan stabilitas aplikasi (*thread-safety* pada operasi baca).

## Technical Summary
Di atas JVM, `listOf()` dan `mutableListOf()` mengimplementasikan antarmuka `kotlin.collections.List` dan `MutableList` yang umumnya didukung oleh `java.util.ArrayList`. Pemisahan antara antarmuka baca-saja dan yang dapat diubah dilakukan pada waktu kompilasi (*compile-time*) oleh kompiler Kotlin.

## Spesifications
| Fungsi / Properti | Fungsi / Perilaku |
| :--- | :--- |
| `listOf(...)` | Membuat list *immutable* (hanya bisa dibaca) |
| `mutableListOf(...)` | Membuat list *mutable* (bisa ditambah, diubah, dihapus) |
| `list[index]` | Mengakses elemen pada posisi indeks tertentu |
| `list.size` | Mengembalikan jumlah total elemen di dalam list |
| `add(element)` | Menambahkan elemen baru ke akhir *mutable list* |
| `remove(element)` | Menghapus elemen tertentu dari *mutable list* |

## Compability
| Fitur | Kotlin 1.3+ | Kotlin 1.6+ | Kotlin 1.9+ | Kotlin 2.0+ |
| :--- | :--- | :--- | :--- | :--- |
| `listOf()` & `mutableListOf()` | Didukung | Didukung | Didukung | Didukung |

## Reference
- W3Schools. (n.d.). *Kotlin Lists*. Retrieved December 29, 2026, from https://www.w3schools.com/kotlin/kotlin_lists.php
- Kotlin Documentation. (n.d.). *Collections overview*. Retrieved December 29, 2026, from https://kotlinlang.org/docs/collections-overview.html

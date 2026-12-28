---
date: 2026-12-29T03:14:00+07:00
title: "Kotlin Class Functions"
group: "Kotlin"
sorts: 60
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on Kotlin Class Functions (methods), explaining how to define, call, and pass parameters to functions inside a class with practical examples."
---

## General
**Kotlin Class Functions** (sering disebut juga sebagai *methods*) adalah fungsi yang dideklarasikan di dalam sebuah **class** untuk mendefinisikan perilaku atau tindakan yang dapat dilakukan oleh objek dari class tersebut. Untuk memanggil sebuah class function, kamu harus membuat objek (instance) dari class terlebih dahulu, lalu memanggil fungsinya menggunakan notasi titik (`.`).

## Attribute
Berikut adalah konsep dan aturan utama dari class functions di Kotlin:
1. **Deklarasi dengan `fun`**
   Sama seperti fungsi biasa di Kotlin, class function dideklarasikan menggunakan kata kunci `fun` di dalam blok kurung kurawal `{ ... }` milik sebuah class.
2. **Akses Properti Kelas**
   Fungsi di dalam class dapat langsung membaca atau memodifikasi properti (variabel) yang ada di dalam class yang sama.
3. **Mendukung Parameter dan Nilai Kembalian (*Return Value*)**
   Class function dapat menerima parameter sebagai input dan mengembalikan nilai menggunakan tipe data kembalian serta kata kunci `return`.

## Example
Berikut adalah 5 contoh kode Kotlin yang mendemonstrasikan penggunaan *Kotlin Class Functions* beserta output-nya:

### code snipet 1
Membuat class function sederhana tanpa parameter di dalam class `Employee`:

```kotlin
class Employee(var name: String) {
    fun report() {
        println("$name siap menerima misi di Daydream Inc.")
    }
}

fun main() {
    val Employee1 = Employee("Roe Deer")
    Employee1.report()
}
```

**Output:**
```text
Roe Deer siap menerima misi di Daydream Inc.
```

### code snipet 2
Membuat class function yang menerima parameter untuk menentukan lokasi misi:

```kotlin
class Squad(var squadName: String) {
    fun deploy(floor: Int) {
        println("$squadName dikerahkan ke lantai $floor")
    }
}

fun main() {
    val team = Squad("Team D")
    team.deploy(3)
}
```

**Output:**
```text
Team D dikerahkan ke lantai 3
```

### code snipet 3
Membuat class function yang mengembalikan nilai (*return value*) berupa perhitungan tingkat bahaya anomali:
```kotlin
class Anomaly(var code: String) {
    fun calculateRisk(level: Int): Int {
        return level * 10
    }
}

fun main() {
    val anomaly = Anomaly("A-01")
    println("Skor risiko: ${anomaly.calculateRisk(5)}")
}
```

**Output:**
```text
Skor risiko: 50
```

### code snipet 4
Class function yang memodifikasi nilai properti internal di dalam class:
```kotlin
class Mission(var status: String) {
    fun updateStatus(newStatus: String) {
        status = newStatus
    }
}

fun main() {
    val currentMission = Mission("Siaga")
    currentMission.updateStatus("Selesai")
    println("Status misi: ${currentMission.status}")
}
```
**Output:**
```text
Status misi: Selesai
```

### code snipet 5
Memanggil lebih dari satu class function dari objek yang berbeda:

```kotlin
class Commander(var name: String) {
    fun giveOrder(order: String) {
        println("$name memberi perintah: $order")
    }
}

fun main() {
    val cmd1 = Commander("Squad Leader Lizard")
    val cmd2 = Commander("Asisten Manajer Falcon")
    cmd1.giveOrder("Amankan dokumen")
    cmd2.giveOrder("Tutup area lantai 3")
}
```
**Output:**
```text
Squad Leader Lizard memberi perintah: Amankan dokumen
Asisten Manajer Falcon memberi perintah: Tutup area lantai 3
```

## Security and Privacy
Pastikan data sensitif di dalam class dilindungi menggunakan *access modifier* seperti **`private`** agar tidak bisa diubah sembarangan dari luar class. Hanya ekspos class function yang memang diperlukan sebagai antarmuka publik (`public`) untuk menjaga integritas data dan mencegah penyalahgunaan objek.

## Technical Summary
Di atas JVM, fungsi anggota (*member function*) di Kotlin dikompilasi menjadi *instance method* Java standar yang secara implisit menerima referensi `this` ke objek pemanggilnya. Hal ini memungkinkan fungsi tersebut mengakses seluruh properti dan fungsi lain di dalam objek yang sama secara efisien.

## Spesifications
* **Deklarasi Method:** Dideklarasikan di dalam blok `class` menggunakan kata kunci `fun` (contoh: `fun startMission() { ... }`).
* **Akses & Pemanggilan:** Dipanggil melalui instance objek dengan operator titik (`.`), misalnya `agent.startMission()`.
* **Parameter & Return Type:** Mendukung parameter dengan tipe data eksplisit serta nilai kembalian (*return value*), atau `Unit` (opsional) jika tidak mengembalikan nilai.
* **Visibility Modifiers:** Mendukung `public` (default), `private`, `protected`, dan `internal` untuk mengatur hak akses fungsi.

## Compability
| Fitur | Kotlin 1.3+ | Kotlin 1.6+ | Kotlin 1.9+ | Kotlin 2.0+ |
| :--- | :--- | :--- | :--- | :--- |
| Class Functions (Methods) | Didukung | Didukung | Didukung | Didukung |

## Reference
- W3Schools. (n.d.). *Kotlin Class Functions*. Retrieved December 29, 2026, from https://www.w3schools.com/kotlin/kotlin_class_functions.php
- Kotlin Documentation. (n.d.). *Classes*. Retrieved December 29, 2026, from https://kotlinlang.org/docs/classes.html

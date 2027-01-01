---
date: 2026-12-29T09:30:00+07:00
title: "Kotlin Data Classes"
group: "kotlin"
sorts: 3
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for Kotlin data classes covering automatic toString(), equals() structural comparison, copy(), destructuring declarations, and exercise answer."
---

## General
`data class` di Kotlin dirancang khusus untuk menyimpan data dan secara otomatis menghasilkan utilitas standar seperti `equals()`/`hashCode()`, `toString()`, `copy()`, serta fungsi `componentN()` untuk *destructuring*. Untuk soal latihan (*A game stores each player in a data class. What does this code print?*), keluaran yang tepat adalah `Player(name=Liam, score=50)`.

## Attribute

| Konstruksi / Anggota | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `data class` | Modifier / Declaration | Menandai kelas data dengan primary constructor minimal satu parameter `val`/`var`. |
| `toString()` | Generated method | Mengembalikan representasi string berisi nama kelas dan nilai properti (misalnya `User(name=John, age=30)`). |
| `==` (`equals()`) | Operator / Method | Membandingkan nilai properti secara struktural, bukan sekadar referensi objek. |
| `copy(...)` | Generated method | Membuat salinan objek baru dengan nilai properti yang dapat diubah lewat *named argument*. |
| `component1()`, `component2()` | Generated functions | Mendukung *destructuring declaration* sesuai urutan properti di *primary constructor*. |

## Example

### 1. Deklarasi dan Pencetakan Data Class
Menampilkan isi properti secara langsung saat objek dicetak.

```kotlin
data class User(val name: String, val age: Int)

fun main() {
    val user = User("John", 30)
    println(user) // User(name=John, age=30)
}
```

### 2. Perbandingan Nilai dengan `==`
Membandingkan dua objek dengan nilai sama (`true`) dan berbeda (`false`).

```kotlin
fun main() {
    val user1 = User("John", 30)
    val user2 = User("John", 30)
    val user3 = User("Jenny", 25)

    println(user1 == user2) // true
    println(user1 == user3) // false
}
```

### 3. Menyalin Objek dengan `copy()`
Membuat salinan `user1` dengan nilai `age` baru tanpa mengubah objek asli.

```kotlin
fun main() {
    val user1 = User("John", 30)
    val user2 = user1.copy(age = 31)

    println(user1) // User(name=John, age=30)
    println(user2) // User(name=John, age=31)
}
```

### 4. Destructuring Declaration
Memecah nilai properti objek ke variabel terpisah sesuai urutan deklarasi.

```kotlin
fun main() {
    val user = User("Liam", 25)
    val (name, age) = user

    println(name) // Liam
    println(age)  // 25
}
```

### 5. Kasus Latihan `Player`
Mengonfirmasi keluaran standar `data class` pada skenario permainan.

```kotlin
data class Player(val name: String, val score: Int)

fun main() {
    val player = Player("Liam", 50)
    println(player) // Player(name=Liam, score=50)
}
```

## Security and Privacy
Hindari menyimpan kredensial mentah, token rahasia, atau data pribadi sensitif di dalam `data class` yang mudah ikut tercetak lewat `toString()` atau tercatat di log aplikasi.

## Technical Summary
Compiler Kotlin menghasilkan implementasi `equals()`, `hashCode()`, `toString()`, `copy()`, dan `componentN()` dari properti yang dideklarasikan di *primary constructor*; *copy* bersifat *shallow copy* sehingga referensi objek di dalam properti tetap berbagi rujukan.

## Spesifications
Kotlin Language Specification — Data classes (`equals`, `hashCode`, `toString`, `copy`, destructuring declarations).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Kotlin / JVM | Didukung penuh | Fitur inti sejak rilis awal Kotlin. |
| Kotlin Multiplatform (Native / JS / Wasm) | Didukung penuh | Perilaku *data class* konsisten lintas target. |
| Interop Java | Parsial | Properti `val`/`var` dan metode hasil generasi dapat diakses dari Java. |

## Reference
- W3Schools. (n.d.). *Kotlin Data Classes*. Retrieved December 29, 2026, from https://www.w3schools.com/kotlin/kotlin_data_classes.php
- Kotlin Documentation. (n.d.). *Data classes*. Retrieved December 29, 2026, from https://kotlinlang.org/docs/data-classes.html

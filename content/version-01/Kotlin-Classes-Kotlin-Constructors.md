---
date: 2026-12-29T05:30:00+07:00
title: "Kotlin Constructors"
group: "Kotlin Classes"
sorts: 62
terms: "programming"
owner: Safarah Nadia Shifa
description: "A practical guide to using primary constructors, init blocks, and secondary constructors when initializing class instances in Kotlin."
---

## General
Constructor adalah fungsi khusus yang otomatis dijalankan saat sebuah objek baru dibuat dari sebuah class. Tujuannya sederhana: menyiapkan nilai awal untuk properti yang dimiliki objek tersebut agar siap dipakai tanpa harus mengisinya satu per satu secara manual setelah objek dibuat.

Di Kotlin, penulisan constructor dibuat jauh lebih ringkas dibanding Java. Kita bisa menaruh *primary constructor* langsung di sebelah nama class. Jika butuh logika tambahan saat objek dibentuk atau butuh beberapa variasi cara pembuatan objek, Kotlin juga menyediakan blok `init` dan *secondary constructor*.

## Attribute
- **Primary Constructor**: Ditulis di bagian header class tepat setelah nama class, misalnya `class Mobil(var merek: String, var tahun: Int)`.
- **Kata kunci `val` dan `var` di parameter**: Menambahkan `val` atau `var` pada parameter primary constructor otomatis menjadikannya properti class.
- **Blok `init`**: Bagian kode inisialisasi yang langsung dieksekusi segera setelah primary constructor dipanggil.
- **Secondary Constructor**: Dideklarasikan di dalam body class menggunakan kata kunci `constructor(...)` dan wajib memanggil primary constructor lewat `: this(...)` jika class tersebut punya primary constructor.

## Example

### code snipet 1
Primary constructor sederhana untuk langsung menginisialisasi properti.
```kotlin
class Mobil(var merek: String, var model: String, var tahun: Int)

fun main() {
    val c1 = Mobil("Toyota", "Avanza", 2024)
    println("${c1.merek} ${c1.model} (${c1.tahun})")
}
```

### code snipet 2
Menambahkan nilai bawaan (default value) pada parameter constructor.
```kotlin
class Pengguna(val nama: String, val aktif: Boolean = true)

fun main() {
    val u1 = Pengguna("Dina")
    val u2 = Pengguna("Fajar", false)
    println("${u1.nama} aktif: ${u1.aktif}")
    println("${u2.nama} aktif: ${u2.aktif}")
}
```

### code snipet 3
Menggunakan blok `init` untuk validasi atau mencetak log saat objek dibuat.
```kotlin
class Buku(val judul: String, val halaman: Int) {
    init {
        require(halaman > 0) { "Jumlah halaman harus lebih dari 0" }
        println("Objek buku '$judul' berhasil dibuat.")
    }
}

fun main() {
    val b = Buku("Pemrograman Dasar", 180)
    println("Halaman: ${b.halaman}")
}
```

### code snipet 4
Menggunakan secondary constructor untuk variasi parameter.
```kotlin
class Mahasiswa(val nama: String, val jurusan: String) {
    var semester: Int = 1

    constructor(nama: String, jurusan: String, semester: Int) : this(nama, jurusan) {
        this.semester = semester
    }
}

fun main() {
    val m1 = Mahasiswa("Sari", "Ilmu Perpustakaan")
    val m2 = Mahasiswa("Budi", "Sistem Informasi", 4)
    println("${m1.nama} - Smt ${m1.semester}")
    println("${m2.nama} - Smt ${m2.semester}")
}
```

### code snipet 5
Primary constructor dengan visibilitas `private` (biasa dipakai pada pola builder atau singleton).
```kotlin
class Koneksi private constructor(val host: String) {
    companion object {
        fun buat(host: String): Koneksi = Koneksi(host)
    }
}

fun main() {
    val conn = Koneksi.buat("localhost")
    println("Terhubung ke ${conn.host}")
}
```

## Security and Privacy
Constructor sering menjadi titik masuk pertama data eksternal ke dalam objek. Pastikan validasi input (seperti memeriksa angka negatif, string kosong, atau format email) dilakukan di dalam blok `init` menggunakan `require()` atau `check()` agar objek tidak pernah berada dalam kondisi tidak valid yang bisa memicu bug logika.

## Technical Summary
Pada saat kompilasi ke JVM, primary constructor Kotlin diterjemahkan menjadi constructor Java standar. Parameter yang tidak diberi `val` atau `var` hanya dapat diakses selama fase inisialisasi (di dalam blok `init` dan deklarasi properti), sehingga tidak membebani memori objek setelah konstruksi selesai.

## Spesifications
- **Bahasa**: Kotlin 1.9+
- **Jenis Constructor**: Primary Constructor, Secondary Constructor
- **Inisialisasi**: Blok `init` (dapat memiliki lebih dari satu, dieksekusi berurutan dari atas ke bawah)
- **Default Arguments**: Didukung penuh untuk mengurangi kebutuhan overloading

## Compability

| Teknologi / Platform | Status Dukungan | Keterangan |
| --- | --- | --- |
| Kotlin/JVM | Didukung penuh | Kompatibel dengan Java reflection & framework |
| Kotlin/JS | Didukung penuh | Dikompilasi ke class ES/JS constructor |
| Kotlin/Native | Didukung penuh | Mendukung primary dan secondary constructor |
| Java (Interop) | Didukung penuh | Gunakan `@JvmOverloads` jika ingin default value terbaca di Java |

## Reference
- JetBrains. (n.d.). *Classes—Kotlin documentation*. Retrieved December 28, 2026, from https://kotlinlang.org/docs/classes.html
- W3Schools. (n.d.). *Kotlin constructors*. Retrieved December 28, 2026, from https://www.w3schools.com/kotlin/kotlin_classes_constructors.php

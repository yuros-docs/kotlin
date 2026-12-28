---
date: 2026-12-25T12:20:00+07:00
title: "Kotlin Arrays"
group: "Kotlin"
sorts: 2
terms: "programing"
owner: Rio Surya Saputra
description: "Penggunaan array di Kotlin"
---

## General
Array menyimpan banyak nilai dalam satu variabel. Di Kotlin, array dibuat dengan fungsi `arrayOf()`.

- Elemen diakses dengan nomor indeks di dalam `[]`. Indeks dimulai dari 0.
- Isi elemen bisa diubah lewat indeksnya.
- `size` memberi tahu jumlah elemen.
- Operator `in` memeriksa apakah suatu nilai ada di dalam array.
- Perulangan `for` dipakai untuk menelusuri seluruh elemen.

## Attribute
- `arrayOf()` : membuat array
- `size` : jumlah elemen
- `[indeks]` : akses elemen
- `withIndex()` : indeks beserta nilai

## Example
### code snipet 1: Membuat dan mengakses array

```kotlin
fun main() {
    val buku = arrayOf("Novel", "Kamus", "Ensiklopedia")
    println(buku[0])
    println(buku[2])
}
```

**Output:**

```text
Novel
Ensiklopedia
```

### code snipet 2: Mengubah elemen

```kotlin
fun main() {
    val buah = arrayOf("Apel", "Jeruk", "Mangga")
    buah[1] = "Pisang"
    println(buah.joinToString())
}
```

**Output:**

```text
Apel, Pisang, Mangga
```

### code snipet 3: Menghitung jumlah elemen

```kotlin
fun main() {
    val angka = arrayOf(10, 20, 30, 40)
    println("Jumlah elemen: ${angka.size}")
}
```

**Output:**

```text
Jumlah elemen: 4
```

### code snipet 4: Memeriksa keberadaan nilai

```kotlin
fun main() {
    val kota = arrayOf("Jakarta", "Bogor", "Depok")
    if ("Depok" in kota) println("Depok ada") else println("Depok tidak ada")
}
```

**Output:**

```text
Depok ada
```

### code snipet 5: Menelusuri array

```kotlin
fun main() {
    val mobil = arrayOf("Avanza", "Brio", "Jazz")
    for ((i, m) in mobil.withIndex()) {
        println("${i + 1}. $m")
    }
}
```

**Output:**

```text
1. Avanza
2. Brio
3. Jazz
```

## Security and Privacy
Akses indeks di luar batas memunculkan exception, jadi validasi indeks yang berasal dari pengguna.

## Technical Summary
Ukuran array tetap; isi elemennya bisa diubah. Akses lewat indeks berlangsung cepat.

## Spesifications
Bagian dari pustaka standar Kotlin. Contoh dijalankan dengan Kotlin 2.1.21.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Java | array (int[], String[]) |
| JavaScript | Array |
| Python | list |
| Rust | array dan Vec |

## Reference
- W3Schools. (2026). *Kotlin Arrays*. https://www.w3schools.com/kotlin/kotlin_arrays.php

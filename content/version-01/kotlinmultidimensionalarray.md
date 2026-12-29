---
date: 2026-12-26T09:00:00+07:00
title: "Kotlin Multidimensional Arrays"
group: "kotlin-arrays"
sorts: 3
terms: "programming"
owner: Sinta Nurjannah
description: "A complete overview documentation about multidimensional arrays in Kotlin along with simple code examples."
---

## General
Array multidimensi di Kotlin adalah struktur data yang menyimpan array di dalam array lain. Jika array biasa hanya menyimpan data dalam satu baris, array multidimensi digunakan untuk data yang memiliki baris dan kolom.

Untuk membuatnya di Kotlin, kita menempatkan fungsi arrayOf() di dalam fungsi arrayOf() lainnya.

## Attribute 
Berikut beberapa atribut yang sering digunakan pada array multidimensi di Kotlin:

- arrayOf(): Fungsi bawaan Kotlin untuk membuat array baru.
- size: Properti untuk mengetahui jumlah baris atau jumlah kolom pada baris tertentu (array[0].size).
- [baris][kolom]:Notasi indeks untuk mengakses atau mengubah elemen tertentu.
- Nested for lop: Perulangan for di dalam for untuk membaca seluruh elemenb di setiap baris dan kolom.

## Example

### 1. Kelompok buah & sayur
```kotlin
fun main (){ 
  val belanja = arrayOf(
    arrayOf ("Apel","Jeruk"),
    arrayOf ("Bayam","Wortel")
  )
  println("Total kelompok: ${belanja.size}")
}
```

**Output**
```text
Total kelompok: 2
```

### 2. Ambil nama buah
```kotlin
fun main(){
  val keranjang = arrayOf(
    arrayOf ("Apel","Jeruk"),
    arrayOf ("Mangga","Pisang")
  )
  println (keranjang[0][1])
}
```

**Output**
```text
Jeruk
```

### 3. Cek status kursi
```kotlin
fun main(){
  val kursi = arrayOf(
    arrayOf("Kosong","Terisi")
    arrayOf("Kosong","Kosong")
  )
  println(kursi[0][1])
}
```

**Output**
```text
Terisi
```

### 4. Perbaiki nilai ujian
```kotlin
fun main (){
  val nilai = arrayOf(
    arrayOf(60,80)
    arrayOf(70,90)
  )
  nilai[0][0] = 75
  println(nilai[0][0])
}
```

**Output**
```text
75
```

### 5. Tampilkan semua nilai siswa
```kotlin
fun main(){
  val nilai = arrayOf(
    arrayOf(80,85)
    arrayOf(90,95)
  )
  for (baris in nilai){
    for (angka in baris){
      println(angka)
    }
  }
}
```

**Output**
```text
80
85
90
95
```

## Security and Privacy 
- Validasi indeks: Selalu pastikan indeks [baris][kolom] berada dalam rentang 0 hingga size -1.
- Mutabilitas data: Meskipun variabel array dideklerasikan dengan val, isi elemen di dalamnya tetap dapat diubah. 
- Konsumsi memori: Ukuran array multidimensi yang sangat besar secara langsung mengalokasikan memori yang besar di RAM.

## Technical Summary
- Representasi memori: Di Kotlin, array multidimensi direpresentasikan sebagai array of references,yaitu array luar menyimpan refrensi ke masing-masing array baris di dalam heap memory.
- Ukuran tetap: Jumlah baris dan kolom tidak daat ditambah atau dikurangi setelah array dibuat.

## Specification
- Bahasa pemrograman: Kotlin.
- Tipe data pendukung: Tipe primitif maupun objek.
- Fungsi standar: kotling.arrayOf() dari kotlin standard library (kotlin-stdilb).
- Indeksasi: Berbasis nol.

## Compability
| Platform | Status Kompatibilitas | Keterangan
| --- | --- | ---|
| Java (JVM) | Kompatibel Penuh | Dapat berinteroperasi langsung dengan arrat 2S Java (T[][]). |
| Android SDK | Kompatibel Penuh | Didukung di seluruh versi API Android yang menggunakan Kotlin. |
| Kotlin/JS | Kompatibel | Dikompilasi menjadi array bersarang di JavaScript. |
| Kotlin/Native | Kompatibel | Didukung untuk kompilasi ke iOS, macOS, Linux, dan Windows. |
| Kotlin Collections | Konversi Mudah | Dapat diubah ke List menggunakan .map {it.tolist()}. |

## Reference 
- JetBrains. (n.d). *Arrays | Kotlin documentation*. Diakses pada 27 Desember 2026, dari https://kotlinlang.org/docs/multiplatform/get-started.html
- W3School. (n.d). *Kotlin Multidimensional Arrays*. Diakses pada 27 Desember 2026, dari https://www.w3schools.com/kotlin/kotlin_arrays.php

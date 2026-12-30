---
date: 2026-12-27T09:00:00+07:00
title: "Kotlin Output Code Challenge"
group: "Kotlin"
sorts: 33
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Exercise on displaying output in Kotlin"
---
## General
Tantangan *Print Name and Age* melatih otput Kotlin di dalam `main()`:
1. Gunakan `println()` untuk menampilkan nama
2. Gunakan `println()` lain untuk menampilkan umur sebagai angka.

Catatan: teks ditulis di dalam tanda kutip ganda, sedangkan angka ditulis tanpa tanda kutip.
```kotlin
fun main() {
// Print your name here
// Print your age here
}
```
## Attribute
- `println()`: menampilkan teks dan pindah baris
- `print()`: menampilkan teks tanpa pindah baris
- `\n`: baris baru
## Example
### code 1
Nama dan umur
```kotlin
fun main() {
println("Acha")
println(19)
}
```
Hasil:
```
Acha
19
```
### code 2
Nama program studi dan semester
```kotlin
fun main() {
println("Ilmu Perpustakaan")
println(3)
}
```
Hasil:
```
Ilmu Perpustakaan
3
```
### code 3
Judul buku dan tahun terbit
```kotlin
fun main() {
println("Rengganis: Altitude 3088")
println(2014)
}
```
Hasil:
```
Rengganis: Altitude 3088
2014
```
### code 4
Nama program studi dalam satu baris
```kotlin
fun main() {
print("Sastra ")
println("Inggris")
}
```
Hasil:
```
Sastra Inggris
```
### code 5
Jumlah buku yang dipinjam
```kotlin
fun main() {
println("Jumlah buku dipinjam")
println(2+1)
}
```
Hasil:
```
Jumlah buku dipinjam
3
```
## Security and Privacy
Tidak memiliki dampak besar terhadap keamanan dan privasi
## Technical Summary
`print()` dan `println()` merupakan fungsi bawaan kotlin
## Spesifications
Tidak ada spesifikasi teknis khusus.
## Compability
|Teknologi|Keterangan|
|---|---|
|Java(JVM)|Dapat digunakan bersama Java|
|Android|Dipakai untuk membuat aplikasi HP|
|Web|Dapat dijalankan di browser melalui Kotlin/JS|
## Reference
- W3Schools. (n.d.). *Kotlin output code challenge*. https://www.w3schools.com/kotlin_challenges_output.php

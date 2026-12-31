---
date: 2026-12-29T02:37:00+07:00
title: "Kotlin Comments"
group: "Kotlin"
sorts: 8
terms: "programming"
owner: Pajrian Dzaky Ramadhan
description: "panduan komentar satu baris (//) dan banyak baris (/* */) di Kotlin beserta contoh kode"
---
## General
Komentar adalah catatan di dalam kode untuk menjelaskan maksud program agar lebih mudah dibaca. Komentar juga bisa dipakai untuk menonaktifkan sementara sebagian kode saat mencoba cara lain.
 
**Komentar satu baris** diawali dua garis miring (`//`). Semua teks setelah `//` sampai akhir baris diabaikan Kotlin dan tidak dijalankan. Komentar ini bisa ditulis di atas baris kode atau di ujung baris kode.
 
**Komentar banyak baris** diawali `/*` dan ditutup `*/`. Semua teks di antara kedua tanda itu diabaikan. Cocok untuk penjelasan yang panjang (blok komentar).
 
## Attribute
| Bentuk | Penulisan | Cakupan |
|---|---|---|
| Satu baris | `// teks` | Sampai akhir baris |
| Banyak baris | `/* teks */` | Antara tanda pembuka dan penutup |
 
Informasi tambahan (di luar halaman sumber): Kotlin membolehkan komentar `/* */` bersarang, dan `/** */` dipakai untuk dokumentasi KDoc.
 
## Example
**1. Komentar di atas kode**
```kotlin
// Menyapa pengguna
println("Selamat pagi")
```
**2. Komentar di ujung baris**
```kotlin
println("Total buku: 12")  // jumlah koleksi
```
**3. Komentar banyak baris**
```kotlin
/* Program ini menampilkan
   nama perpustakaan */
println("Perpustakaan Daerah")
```
**4. Menonaktifkan kode saat pengujian**
```kotlin
// println("Versi lama")
println("Versi baru")
```
**5. Menonaktifkan beberapa baris**
```kotlin
/*
println("Langkah 1")
println("Langkah 2")
*/
println("Langkah 3")
```
 
## Security and Privacy
Komentar tidak dijalankan, tetapi tetap terbaca oleh siapa pun yang memegang kode sumber. Jangan menulis kata sandi, kunci API, atau data pribadi di komentar.
 
## Technical Summary
Komentar diabaikan oleh kompiler sehingga tidak memengaruhi jalannya program.
 
## Spesifications
Tidak ada spesifikasi teknis khusus di halaman sumber.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Kotlin/JVM | Mendukung |
| Android | Mendukung |
| Kotlin/JS | Mendukung |
| Kotlin/Native | Mendukung |
| Java, C, JavaScript | Memakai gaya // dan /* */ yang sama |
 
## Reference
 
- W3Schools. (n.d.). *Kotlin comments*. Retrieved December 29, 2026, from https://www.w3schools.com/kotlin/kotlin_comments.php

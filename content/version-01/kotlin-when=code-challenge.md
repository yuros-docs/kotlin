---
date: 2026-12-26T13:00:00+07:00
title: "Kotlin When Code Challenge: Find the Name of the Day"
group: "Kotlin"
sorts: 50
terms: "programing"
owner: Aisha Kamila
description: "Documentation and solution to a programming challenge using the `when` expression in Kotlin to determine the day of the week based on a number."
---

## General
Ekspresi `when` di Kotlin adalah struktur kontrol alur (*control flow*) yang digunakan untuk mengevaluasi sebuah nilai atau kondisi terhadap beberapa cabang (*branch*) kemungkinan. Dalam Kotlin, `when` menggantikan pernyataan `switch` yang ada pada bahasa pemrograman seperti Java atau C++.

Pada tantangan *Find the Name of the Day*, ekspresi `when` digunakan untuk memetakan angka bulat (`1` hingga `7`) menjadi nama hari dalam bentuk `String` (`"Monday"` hingga `"Sunday"`), serta menangani input di luar rentang tersebut menggunakan cabang `else` dengan nilai `"Invalid day"`[cite: 4, 5, 6].

## Attribute
Berikut adalah atribut dan komponen utama yang digunakan dalam dokumentasi dan kode ini:
- **`fun main()`**: Fungsi titik masuk (*entry point*) utama dalam program Kotlin.
- **`val` (Immutable Variable)**: Digunakan untuk mendeklarasikan variabel yang nilainya tidak dapat diubah (*read-only*), yaitu `day` dan `dayName`.
- **`when (subject)`**: Kata kunci untuk memulai pencocokan pola atau nilai terhadap variabel `day`.
- **Arrow Operator (`->`)**: Memisahkan kondisi/nilai cabang dengan hasil atau aksi yang akan dieksekusi.
- **`else` Branch**: Cabang bawaan (*default*) yang **wajib** ada apabila hasil dari `when` disimpan ke dalam sebuah variabel (digunakan sebagai *expression*).
- **`println()`**: Fungsi standar untuk mencetak output (`dayName`) ke konsol[cite: 4, 5].

## Security and Privacy
- **Validasi Input (*Exhaustive Checking*)**: Mewajibkan cabang `else` saat `when` digunakan sebagai ekspresi mencegah terjadinya nilai yang tidak terdefinisi (*null pointer* atau *unexpected state*). Ini adalah praktik keamanan kode (*defensive programming*) yang baik untuk menangani input yang tidak valid dari pengguna atau sistem eksternal.
- **Immutability**: Penggunaan kata kunci `val` untuk `day` dan `dayName` memastikan bahwa data tidak dapat dimodifikasi secara tidak sengaja selama siklus hidup eksekusi program, sehingga mengurangi risiko *race condition* atau perubahan status yang tidak sah.
- **Privasi Data**: Kode ini hanya memproses data primitif (angka `Int` dan teks `String`) secara lokal di memori dan tidak mengumpulkan, menyimpan, ataupun mengirimkan informasi pribadi (*Personally Identifiable Information* / PII)[cite: 4, 5].

## Technical Summary
Secara teknis, ekspresi `when` di Kotlin dikompilasi menjadi *bytecode* yang efisien. Ketika digunakan untuk mencocokkan nilai konstan bertipe integer (`1` hingga `7`), kompiler Kotlin pada JVM dapat mengoptimalkannya menjadi instruksi `tableswitch` atau `lookupswitch` yang memiliki kompleksitas waktu eksekusi cepat ($O(1)$ atau $O(\log n)$). Karena hasil `when` langsung diinisialisasikan ke dalam variabel `dayName` dengan inferensi tipe (*type inference*), kompiler secara otomatis mengenali tipe data `dayName` sebagai `String` non-nullable[cite: 4, 5].

## Spesifications
- **Bahasa Pemrograman**: Kotlin
- **Paradigma**: Berorientasi Objek (*Object-Oriented*) & Fungsional (*Functional*)
- **Tipe Data Input (`day`)**: `Int` (Integer 32-bit)
- **Tipe Data Output (`dayName`)**: `String` (Inferensi otomatis dari cabang `when`)
- **Aturan Wajib**: Harus bersifat *exhaustive* (menyertakan blok `else` jika tidak mencakup seluruh kemungkinan nilai dari tipe data subjek)[cite: 4, 5].

## Compability

| Teknologi / Platform | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Kotlin/JVM (Java)** | Penuh (100%) | Dapat berjalan di atas JVM; setara dengan *switch expression* pada Java modern (Java 14+). |
| **Android Development** | Penuh (100%) | Bahasa resmi Android; didukung di semua versi Android Studio dan API level. |
| **Kotlin/JS** | Penuh (100%) | Dikompilasi ke JavaScript dengan struktur kondisional `if-else` atau `switch`. |
| **Kotlin/Native (iOS/macOS/Linux)** | Penuh (100%) | Dikompilasi langsung menjadi *native binary* tanpa memerlukan VM. |
| **Kotlin Multiplatform (KMP)** | Penuh (100%) | Kode `when` dapat dibagikan langsung di dalam *commonMain* untuk lintas platform. |

## Reference
- JetBrains. (n.d.). *Conditions and loops: When expression*. Kotlin Documentation. https://kotlinlang.org/docs/control-flow.html#when-expression
- W3Schools. (n.d.). *Kotlin When*. W3Schools Online Web Tutorials. https://www.w3schools.com/kotlin/kotlin_when.php

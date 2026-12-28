---
date: 2026-12-26T10:37:00+07:00
title: "Kotlin Nested If"
group: "Kotlin"
sorts: 25
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of Kotlin nested if statements, including syntax, nested if with else, and best practices with 5 custom code examples."
---

## General

Dalam pemrograman Kotlin, ada kalanya kita hanya ingin memeriksa suatu kondisi kedua apabila kondisi pertama sudah bernilai benar (`true`). Contoh nyatanya adalah proses login di sebuah situs web: sistem akan mengecek *username* terlebih dahulu, dan baru akan memeriksa *password* jika *username* tersebut valid.

Teknik menempatkan pernyataan `if` di dalam blok `if` lainnya disebut **nested if** (percabangan bersarang). Kita juga dapat menambahkan blok `else` baik pada `if` luar maupun `if` dalam sehingga setiap tahap pengecekan memiliki pesan atau penanganan sendiri saat kondisinya salah (`false`).

## Attribute

- `if (condition1) { if (condition2) { ... } }` : Struktur dasar *nested if* di mana `condition2` hanya dievaluasi jika `condition1` bernilai `true`.
- `else` : Blok opsional yang dapat dipasang pada `if` luar maupun `if` dalam untuk menangani kondisi yang bernilai `false`.
- `==` : Operator perbandingan kesetaraan yang di Kotlin juga dapat digunakan untuk membandingkan teks (`String`).
- `&&` : Operator logika AND yang dapat dipakai sebagai alternatif lebih ringkas jika kita hanya perlu memastikan dua kondisi bernilai `true` sekaligus tanpa pesan terpisah.

## Example

Berikut adalah 5 contoh kode orisinal implementasi **Kotlin Nested If** di luar contoh bawaan W3Schools (*movie ticket / age 20* dan *Liam / abc123*).

#### code snipet 1 — Pemeriksaan Kelulusan Ujian & Kehadiran
```kotlin
fun main() {
    val nilai = 82
    val hadir = 85

    if (nilai >= 70) {
        println("Nilai ujian lulus.")
        if (hadir >= 80) {
            println("Selamat, Anda berhak lulus mata kuliah ini!")
        } else {
            println("Namun kehadiran Anda kurang dari 80%.")
        }
    } else {
        println("Nilai ujian belum memenuhi syarat.")
    }
}
```

#### code snipet 2 — Akses Masuk Perpustakaan Kampus
```kotlin
fun main() {
    val punyaKTM = true
    val bebasPustaka = true

    if (punyaKTM) {
        if (bebasPustaka) {
            println("Silakan masuk dan pinjam buku.")
        } else {
            println("Selesaikan administrasi buku terlebih dahulu.")
        }
    } else {
        println("Harap bawa KTM Anda.")
    }
}
```

#### code snipet 3 — Transaksi Pembayaran Dompet Digital
```kotlin
fun main() {
    val saldo = 50000
    val pinBenar = true

    if (saldo >= 25000) {
        if (pinBenar) {
            println("Pembayaran berhasil diproses.")
        } else {
            println("PIN yang Anda masukkan salah.")
        }
    } else {
        println("Saldo tidak mencukupi.")
    }
}
```

#### code snipet 4 — Pengambilan Diskon Belanja Online
```kotlin
fun main() {
    val totalBelanja = 150000
    val memberAktif = false

    if (totalBelanja >= 100000) {
        println("Anda berhak mendapatkan promo.")
        if (memberAktif) {
            println("Diskon member 20% diterapkan!")
        } else {
            println("Diskon reguler 10% diterapkan!")
        }
    } else {
        println("Belanja minimal Rp100.000 untuk promo.")
    }
}
```

#### code snipet 5 — Login Akun Portal Akademik
```kotlin
fun main() {
    val nim = "2024001"
    val sandi = "kotlin26"

    if (nim == "2024001") {
        if (sandi == "kotlin26") {
            println("Selamat datang, Amelia!")
        } else {
            println("Kata sandi salah.")
        }
    } else {
        println("NIM tidak terdaftar.")
    }
}
```

## Security and Privacy

Pada implementasi sistem autentikasi nyata, hindari menyimpan kata sandi dalam bentuk teks biasa (*plain text*) seperti contoh latihan di atas. Selalu gunakan teknik *hashing* yang aman serta berikan pesan error yang umum (misalnya *"Username atau password salah"*) agar tidak membocorkan informasi apakah sebuah akun terdaftar atau tidak.

## Technical Summary

- Gunakan *nested if* ketika pengecekan kedua hanya relevan setelah pengecekan pertama lolos dan masing-masing tahap membutuhkan pesan/aksi tersendiri.
- Usahakan kedalaman *nested if* maksimal **dua tingkat** agar kode tetap mudah dibaca dan dipelihara.
- Jika tidak membutuhkan pesan terpisah untuk tiap kondisi, pertimbangkan menggabungkannya dengan operator logika `&&`.

## Spesifications

- **Bahasa:** Kotlin
- **Konstruksi:** `if`, `else`, operator perbandingan (`==`, `>=`)

## Compability

| Platform / Runtime | Status Kompatibilitas |
| :--- | :--- |
| Kotlin/JVM | Didukung penuh |
| Kotlin/JS & Kotlin/Native | Didukung penuh |

## Reference

- W3Schools. (n.d.). *Kotlin Nested If*. W3Schools Online Web Tutorials. https://www.w3schools.com/kotlin/kotlin_conditions.php
- Kotlin Documentation. (n.d.). *Conditions and loops*. JetBrains. https://kotlinlang.org/docs/control-flow.html

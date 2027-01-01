---
date: 2026-12-24T07:00:00+07:00
title: "Kotlin Logical Operators"
group: "Kotlin"
sorts: 24
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to using logical operators (&&, ||, !) inside Kotlin conditional statements and simplifying nested if blocks."
---

## General
Dalam Kotlin, operator logika `&&` (AND), `||` (OR), dan `!` (NOT) digunakan untuk menggabungkan atau membalikkan ekspresi boolean, terutama di dalam pernyataan `if`. Dengan operator ini, satu kondisi `if` dapat mengevaluasi lebih dari satu syarat sekaligus.

- `&&` menghasilkan `true` hanya jika kedua kondisi bernilai `true`.
- `||` menghasilkan `true` jika minimal salah satu kondisi bernilai `true`.
- `!` membalikkan nilai boolean (`true` menjadi `false`, dan sebaliknya).
- Kotlin menerapkan *short-circuit evaluation*: pada `&&`, jika kondisi pertama `false`, kondisi kedua tidak dievaluasi; pada `||`, jika kondisi pertama `true`, kondisi kedua tidak dievaluasi.
- Penggunaan `&&` dapat menyederhanakan `nested if` (if di dalam if) ketika hanya ada satu aksi yang dijalankan saat kedua kondisi terpenuhi.

## Attribute
Atribut dan komponen bahasa yang terlibat dalam operasi logika kondisi Kotlin:

- **`&&` (Operator AND)**: Mengembalikan `Boolean`, membutuhkan kedua operand bernilai `true`.
- **`||` (Operator OR)**: Mengembalikan `Boolean`, cukup satu operand bernilai `true`.
- **`!` (Operator NOT)**: Operator unary untuk negasi nilai `Boolean`.
- **`if` / `else`**: Struktur kontrol untuk percabangan berdasarkan hasil evaluasi boolean.
- **Tipe `Boolean`**: Hanya memiliki dua nilai, yaitu `true` dan `false`.
- **Kurung `()`**: Digunakan untuk mengelompokkan prioritas evaluasi saat menggabungkan beberapa operator logika.
- **`println()`**: Fungsi standar untuk mencetak output ke konsol.

## Example

###  code snipet 1

```kotlin
fun main() {
    val tinggiBadan = 145
    val sudahBayar = true
    if (tinggiBadan >= 140 && sudahBayar) {
        println("Boleh naik wahana.")
    }
}
```

Output:

```text
Boleh naik wahana.
```

###  code snipet 2

```kotlin
fun main() {
    val hujan = false
    val lapanganTersedia = true
    if (!hujan || lapanganTersedia) {
        println("Olahraga tetap jalan.")
    }
}
```

Output:

```text
Olahraga tetap jalan.
```

###  code snipet 3

```kotlin
fun main() {
    val lampuMenyala = true
    if (!lampuMenyala) {
        println("Nyalakan lampu taman.")
    } else {
        println("Lampu taman sudah aman.")
    }
}
```

Output:

```text
Lampu taman sudah aman.
```

###  code snipet 4

```kotlin
fun main() {
    val siswaAktif = true
    val iuranLunas = true
    if (siswaAktif && iuranLunas) {
        println("Boleh ikut study tour.")
    }
}
```

Output:

```text
Boleh ikut study tour.
```

###  code snipet 5

```kotlin
fun main() {
    val hariLibur = true
    val cuacaCerah = false
    val sedangHujan = false
    if (hariLibur && (cuacaCerah || !sedangHujan)) {
        println("Jadwal jalan-jalan aktif.")
    } else {
        println("Tetap di rumah.")
    }
}
```

Output:

```text
Jadwal jalan-jalan aktif.
```

## Security and Privacy
- **Short-Circuit untuk Mencegah Error**: Manfaatkan short-circuit untuk menghindari eksekusi berbahaya, misalnya mengecek `obj != null && obj.properti` agar tidak terjadi `NullPointerException`.
- **Validasi Input Sebelum Akses**: Operator `&&` dapat memastikan data pengguna sudah lolos validasi sebelum diproses lebih lanjut.
- **Pencegahan Kebocoran Informasi**: Hindari menaruh fungsi yang memiliki efek samping (seperti logging data sensitif atau query database) di sisi kanan operator short-circuit yang mungkin tidak dievaluasi.

## Technical Summary
- Ekspresi logika di Kotlin menghasilkan tipe `Boolean`.
- Evaluasi berjalan dari kiri ke kanan dengan sifat *short-circuit*.
- Operator `!` memiliki prioritas lebih tinggi daripada `&&`, sedangkan `&&` lebih tinggi daripada `||`. Penggunaan tanda kurung sangat disarankan untuk memperjelas keterbacaan.
- Menggabungkan kondisi dengan `&&` mengurangi tingkat indentasi dibandingkan `nested if` dan membuat alur eksekusi lebih datar serta mudah dibaca.

## Spesifications
- **Bahasa**: Kotlin (Static Typing, Multiplatform).
- **Tipe Data**: `kotlin.Boolean`.
- **Operator Logika**: `&&`, `||`, `!`.
- **Sifat Evaluasi**: *Short-circuit evaluation* (sesuai spesifikasi bahasa Kotlin).
- **Standar Output**: `println()` dari `kotlin.io`.
- **Gaya Penulisan**: Disarankan menggunakan *immutable variable* (`val`) untuk kondisi yang tidak berubah.

## Compability

| Fitur / Konsep | Dukungan di Kotlin | Perbandingan / Catatan |
|---|---|---|
| Operator `&&`, `||`, `!` | Didukung penuh di semua target (JVM, JS, Native) | Sama seperti C, Java, JavaScript, dan C#. |
| Short-circuit evaluation | Didukung bawaan | Mencegah evaluasi operand kanan jika hasil sudah pasti. |
| Nested `if` vs `&&` | Keduanya valid | `&&` lebih ringkas untuk satu blok aksi gabungan. |
| Tipe `Boolean` | Wajib untuk kondisi `if` | Berbeda dengan C/C++ yang mengizinkan integer sebagai boolean. |
| `if` sebagai ekspresi | Didukung (mengembalikan nilai) | Lebih fleksibel dibanding `if` statement di Java klasik. |

## Reference

- W3Schools. (n.d.). *Kotlin logical operators in conditions*. W3Schools. https://www.w3schools.com/kotlin/kotlin_conditions_logical.php

---
date: 2026-12-28T09:00:00+07:00
title: "Kotlin Variables"
group: "Kotlin"
sorts: 47
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi dasar variabel pada Kotlin beserta contoh penerapannya"
---

## General

Variabel adalah tempat untuk menyimpan nilai yang akan dipakai dalam program. Di Kotlin, variabel dibuat dengan kata kunci `val` atau `var`, diikuti nama variabel, tanda `=`, dan nilainya.

Perbedaannya ada pada boleh atau tidaknya nilai diganti. Variabel `var` dapat diberi nilai baru, sedangkan `val` hanya dapat diberi nilai satu kali.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `val` | Variabel yang nilainya tidak dapat diganti setelah diisi |
| `var` | Variabel yang nilainya dapat diganti |
| Tipe data | Boleh ditulis (`String`, `Int`) atau dikenali otomatis oleh Kotlin |
| Penugasan `=` | Memberikan nilai ke variabel |
| Penamaan | Diawali huruf atau `_`, boleh memuat angka dan `_`, tanpa spasi, bukan *keyword*, serta membedakan huruf besar dan kecil |
| camelCase | Gaya penamaan yang disarankan, contoh: `namaLengkap` |

## Example

### code snipet 1

Membuat variabel dengan `var` dan `val`.

```kotlin
fun main() {
    var nama = "Syifa"
    val tahunLahir = 2007
    println(nama)
    println(tahunLahir)
}
```

Output:

```text
Syifa
2007
```

### code snipet 2

Menuliskan tipe data secara langsung.

```kotlin
fun main() {
    val judul: String = "Perpustakaan"
    val jumlahBuku: Int = 120
    println(judul)
    println(jumlahBuku)
}
```

Output:

```text
Perpustakaan
120
```

### code snipet 3

Mendeklarasikan variabel terlebih dahulu, lalu mengisinya kemudian. Cara ini mewajibkan tipe data ditulis.

```kotlin
fun main() {
    val kota: String
    kota = "Jakarta"
    println(kota)
}
```

Output:

```text
Jakarta
```

### code snipet 4

Mengganti nilai variabel.

```kotlin
fun main() {
    var stok = 10
    println("Stok awal: $stok")
    stok = 8
    println("Stok sekarang: $stok")

    val kodeBuku = "A01"
    // kodeBuku = "A02"  // jika diaktifkan: error, val tidak bisa diganti
    println(kodeBuku)
}
```

Output:

```text
Stok awal: 10
Stok sekarang: 8
A01
```

### code snipet 5

Menampilkan gabungan teks dan menjumlahkan angka dengan `+`.

```kotlin
fun main() {
    val namaDepan = "Syifa "
    val namaBelakang = "Nayla"
    println("Halo " + namaDepan + namaBelakang)

    val x = 5
    val y = 6
    println(x + y)
}
```

Output:

```text
Halo Syifa Nayla
11
```

## Security and Privacy

- Utamakan `val` agar nilai tidak terganti tanpa sengaja. `val` tidak membuat isi objek menjadi tetap, misalnya isi `MutableList` masih bisa diubah.
- Hindari menulis kata sandi, *API key*, atau data pribadi langsung di dalam kode.
- Jangan menampilkan data sensitif melalui `println()` atau log.

## Technical Summary

- Kotlin menggunakan *static typing*: tipe variabel ditentukan saat kompilasi dan tidak berubah.
- *Type inference* membuat tipe tidak selalu perlu ditulis.
- Variabel harus diisi sebelum digunakan.
- Secara bawaan variabel tidak boleh bernilai `null`. Untuk mengizinkannya, tambahkan `?`, contoh: `String?`.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Pengembang | JetBrains |
| Ekstensi file | `.kt` |
| Versi stabil (dokumentasi resmi, diakses 28 Desember 2026) | 2.4.21 |
| Titik awal program | `fun main()` |

## Compability

| Teknologi | Bentuk kompatibilitas |
|---|---|
| Java (JVM) | Dapat saling memanggil kode dengan Java |
| Android | Didukung untuk pengembangan aplikasi Android |
| JavaScript | Dapat dikompilasi melalui Kotlin/JS |
| Native | Dapat dikompilasi melalui Kotlin/Native, misalnya untuk iOS |
| Multiplatform | Kode dapat dibagikan antarplatform |

## Reference

- JetBrains. (n.d.). *Basic syntax overview*. Kotlin Help. Retrieved December 28, 2026, from https://kotlinlang.org/docs/basic-syntax.html
- W3Schools. (n.d.). *Kotlin variables*. Retrieved December 28, 2026, from https://www.w3schools.com/kotlin/kotlin_variables.php

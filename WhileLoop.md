---
date: 2026-12-28T09:00:00+07:00
title: "Kotlin While Loop"
group: "kotlin"
sorts: 52
terms: "programming"
owner: Sinta Nurjannah 
description: "Dokumentasi ringkasan materi perulangan while dan do..while di Kotlin beserta contoh kode dan output-nya"
---

## General

Perulangan adalah mekanisme dalam programan yang memungkinkan kita menjalankan suatu blok kode secara berulang selama kondisi yang ditentukan masih bernilai benar (`true`). Fitur ini sangat berguna karena dapat menghemat waktu penulisan kode, meminimalkan risiko kesalahan (*error*), serta membuat struktur program menjadi lebih rapi dah mudah dibaca.

Di kotlin, terdapat dua benruk utama untuk perulangan berbasis kondisi:
- **`while` loop**: Memeriksa kondisi terlebih dahulu sebelum menjalankan blok kode. Selama kondisi bernilai `true`, kode di dalam blok akan terus dieksekusi hingga kondisi berubah menjadi `falses`.
- **`do..while` loops**: variasi dari `while` loop yang menjalankan blok kode **minimal satu kali terlebih dahulu** sebelum memeriksa kebenaran kondisi. Setelah eksekusi pertama, perulangan akan terus dilanjutkan selama kondisi masih bernilai `true`.

## Attribute
- **Bahasa**: Kotlin
- **Topik**: Control Flow (`while` dan `do..while` loop)
- **Komponen Uatam**:
  - Kata kunci: `while`, `do`
  - Kondisi:Ekspresi boolean (`true` / `false`)
  - Variabel kontrol: Menggunakan `var` agar nilainya dapat diperbarui (misalnya `++`, `--`, `+=`)
  - Blok kode: Dibatasi dengan kurung kurawal `{ ... }`

## Example

### 1. Hitung mundur peluncuran
```kotlin
fun main(){
  var waktu = 3
  while (waktu > 0){
    println("Mulai dalam: $waktu")
    waktu--
  }
  pintln("Berangkat!")
}
```

**output**
```text
Mulai dalam: 3
Mulai dalam: 2
Mulai dalam: 1
Berangkat!
```

### 2. Mencetak salam berulang
```kotlin
fun main(){
  var hitung = 1
  while (hitung <= 3){
    println("Halo Kotlin ke-$hitung")
    hitung++
  }
}
```

**output**
```text
Halo Kotlin ke-1
Halo Kotlin ke-2
Halo Kotlin ke-3
```

### 3. Menampilkan angka genap
```kotlin
fun main (){
  var angka = 2
  while(angka <= 10){
    println("Angka genap: $angka")
    angka += 2
  }
}
```

**output**
```text
Angka genap: 2
Angka genap: 4
Angka genap: 6
Angka genap: 8
Angka genap: 10
```

### 4. Simulasi pengisian baterai
```kotlin
fun main(){
  var baterai = 80
  while(baterai < 100){
    println("Mengisi daya... $baterai%")
    baterai += 10
  }
  println("Baterai penuh ($baterai%)")
}
```

**output**
```text
Mengisi daya... 80%
Mengisi daya... 90%
Baterai penuh (100%)
```

### 5. Mencetak angka 1 sampai 3
```kotlin
fun main (){
  var i = 1
  do {
    println("Angka: $i")
    i++
  } while (i <= 3)
}
```

**output**
```text
Angka: 1
Angka: 2
Angka: 3
```

## Security and Privacy  
- **Risiko Infinite Loop**: Jika kondisi pada `while` atau `do.. while` tidak pernah berubah menjadi `false`, program akan berjalan tanpa henti dan dapat menghabiskan memori.
- **Privasi Data**: Perulangan yang memproses data sensitif sebaiknya tidak mencetak nilai rahasia seperti kata sandi atau token secara langsung melalui `println()` ke konsol.

## Technical Summary
- `while` **loop** melakukan evaluasi kondisi di awal. Jika kondisi awal sudah `false`, blok kode tidak akan dieksekusi sama sekali.
- `do..while` **loop** melakukan evaluasi kondisi di akhir, sehingga blok kode selalu dieksekusi minimal satu kali.
- Perubahan nilai variabel kontrol seperti `i++`, `waktu--`, `angka+= 2` wajib ada di dalam blok kode agar kondisi berhenti dapat tercapai 

## Specification 
- **Bahasa Pemrograman**: Kotlin
- **Tipe Struktur Kontrol**: Conditional Loop (`while`, `do..while`)
- **Tipe Kondisi**: Boolean (harus bernilai `true` atau `false`, tidak dapat menggunakan angka seperti `1` atau `0`)
- **Kompleksitas Waktu**: bergantung pada jumlah iterasi hingga kondiai bernilai `false`

## Compability
| Platform | Status Dukungan | Keterangan
| --- | --- | --- |
| Kortlin/JVM | Didukung | Berjalan penuh pada Java Virtual Machine |
| Kotlin/JS | Didukung | Dikompilasi menjadi JavaScript standar |
| Kotlin/Native | Didukung | Berjalan pada target iOS, Linux, Windows, dan macOS tanpa VM | 
| Kotlin/Wasm | Didukung | Mendukung kompilasi ke WebAssembly |

## Reference 
- JetaBrains. (n.d). *Conditions and loops - kotlin documentation*. Diakses pada 28 Desember 2026 dari https://kotlinlang.org/docs/control-flow.html
- W3School. (n.d). *Kotlin While Loop*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/kotlin/kotlin_while_loop.php

---
date: 2026-12-24T09:00:00+07:00
title: "Kotlin For Loop Code Challenge"
group: "Kotlin"
sorts: 15
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "A coding challenge to practice using `for` loops with arrays in Kotlin using `arrayOf()`, the `in` operator, and `println()`."
---

# Kotlin For Loop Real-Life Examples

## General
Pola perulangan `for` pada *array* dapat diterapkan ke berbagai masalah sehari-hari, seperti menjumlahkan harga barang di keranjang belanja, mencari nilai tertinggi pada permainan, dan menghitung jumlah suara yang cocok dengan pilihan tertentu.

## Attributes
| Pola / Komponen | Pengertian |
|---|---|
| Akumulasi Penjumlahan (`var total = 0`, `+=`) | Menambahkan nilai setiap elemen *array* secara bertahap ke variabel penampung |
| Pencarian Nilai Maksimum (`var highest = arr[0]`, `>`) | Membandingkan tiap elemen dengan nilai tertinggi sementara dan memperbaruinya jika lebih besar |
| Penghitungan Kecocokan (`var count = 0`, `if`, `++`) | Mengecek kondisi tertentu pada tiap elemen lalu menambah penghitung saat cocok |
| `arrayOf(...)` | Membuat *array* berisi sekumpulan nilai |
| `for (item in arr)` | Menelusuri seluruh elemen *array* satu per satu |

## Examples

### Add Up Prices
Menjumlahkan seluruh harga item di dalam keranjang belanja untuk mendapatkan total harga.

#### Contoh asli
```kotlin
val prices = arrayOf(12, 5, 20, 8)
var total = 0
for (price in prices) {
  total += price
}
println("The total price is $total")
```

#### 5 contoh tambahan
**1.**

```kotlin
val itemPrices = arrayOf(15000, 25000, 10000)
var totalBelanja = 0
for (harga in itemPrices) {
  totalBelanja += harga
}
println("Total belanja: Rp$totalBelanja")
```

**2.**
```kotlin
val distances = arrayOf(3, 5, 2, 4)
var totalJarak = 0
for (jarak in distances) {
  totalJarak += jarak
}
println("Total jarak tempuh: $totalJarak km")
```

**3.**
```kotlin
val studyHours = arrayOf(2, 1, 3, 2)
var totalJam = 0
for (jam in studyHours) {
  totalJam += jam
}
println("Total jam belajar: $totalJam jam")
```

**4.**
```kotlin
val donations = arrayOf(50, 100, 75)
var totalDonasi = 0
for (donasi in donations) {
  totalDonasi += donasi
}
println("Total donasi terkumpul: $$totalDonasi")
```

**5.**
```kotlin
val calories = arrayOf(250, 400, 150)
var totalKalori = 0
for (kalori in calories) {
  totalKalori += kalori
}
println("Total kalori: $totalKalori kcal")
```

### Find the Highest Score
Mencari skor tertinggi dari kumpulan nilai menggunakan perulangan `for` dan percabangan `if`.

#### Contoh asli

```kotlin
val scores = arrayOf(72, 95, 64, 88, 79)
var highest = scores[0]
for (score in scores) {
  if (score > highest) {
    highest = score
  }
}
println("The highest score is $highest")
```

#### 5 contoh tambahan

**1.**
```kotlin
val temperatures = arrayOf(27, 31, 29, 34, 28)
var tertinggi = temperatures[0]
for (suhu in temperatures) {
  if (suhu > tertinggi) {
    tertinggi = suhu
  }
}
println("Suhu tertinggi hari ini: $tertinggi°C")
```

**2.**
```kotlin
val examGrades = arrayOf(78, 85, 92, 81, 88)
var nilaiTertinggi = examGrades[0]
for (nilai in examGrades) {
  if (nilai > nilaiTertinggi) {
    nilaiTertinggi = nilai
  }
}
println("Nilai tertinggi: $nilaiTertinggi")
```

**3.**
```kotlin
val dailySales = arrayOf(120, 340, 290, 410, 200)
var penjualanTerbesar = dailySales[0]
for (penjualan in dailySales) {
  if (penjualan > penjualanTerbesar) {
    penjualanTerbesar = penjualan
  }
}
println("Penjualan terbesar: $penjualanTerbesar")
```

**4.**
```kotlin
val lapTimes = arrayOf(68, 62, 71, 59, 65)
var waktuTerlama = lapTimes[0]
for (waktu in lapTimes) {
  if (waktu > waktuTerlama) {
    waktuTerlama = waktu
  }
}
println("Waktu putaran terlama: $waktuTerlama detik")
```

**5.**
```kotlin
val points = arrayOf(15, 42, 38, 50, 29)
var poinTerbesar = points[0]
for (poin in points) {
  if (poin > poinTerbesar) {
    poinTerbesar = poin
  }
}
println("Poin terbesar: $poinTerbesar")
```

### Count Votes
Menghitung berapa banyak elemen dalam *array* yang cocok dengan nilai pilihan tertentu.

#### Contoh asli

```kotlin
val votes = arrayOf("Pizza", "Pasta", "Pizza", "Salad", "Pizza")
var count = 0
for (vote in votes) {
  if (vote == "Pizza") {
    count++
  }
}
println("Pizza got $count votes")
```

#### 5 contoh tambahan
**1.**
```kotlin
val attendance = arrayOf("Hadir", "Izin", "Hadir", "Sakit", "Hadir")
var hadirCount = 0
for (status in attendance) {
  if (status == "Hadir") {
    hadirCount++
  }
}
println("Jumlah hadir: $hadirCount")
```

**2.**
```kotlin
val colors = arrayOf("Merah", "Biru", "Merah", "Hijau", "Merah")
var merahCount = 0
for (warna in colors) {
  if (warna == "Merah") {
    merahCount++
  }
}
println("Pilihan Merah muncul $merahCount kali")
```

**3.**
```kotlin
val answers = arrayOf("A", "B", "A", "C", "A")
var jawabanA = 0
for (opsi in answers) {
  if (opsi == "A") {
    jawabanA++
  }
}
println("Jawaban A sebanyak $jawabanA")
```

**4.**
```kotlin
val weatherLog = arrayOf("Cerah", "Hujan", "Cerah", "Berawan", "Cerah")
var hariCerah = 0
for (cuaca in weatherLog) {
  if (cuaca == "Cerah") {
    hariCerah++
  }
}
println("Total hari cerah: $hariCerah")
```

**5.**
```kotlin
val ratings = arrayOf(5, 4, 5, 3, 5)
var bintangLima = 0
for (bintang in ratings) {
  if (bintang == 5) {
    bintangLima++
  }
}
println("Rating bintang 5: $bintangLima")
```

## Security and Privacy
Tidak ada dampak langsung terhadap keamanan atau privasi pada contoh-contoh ini karena pemrosesan dilakukan secara lokal atas data contoh. Pada aplikasi sungguhan, hindari menyimpan atau menampilkan data sensitif pengguna dan pastikan *array* tidak kosong sebelum mengakses indeks seperti `[0]` agar terhindar dari *exception* saat *runtime*.

## Technical Summary
Ketiga pola tersebut (penjumlahan total, pencarian nilai maksimum, dan penghitungan kecocokan) melintasi seluruh elemen *array* satu kali sehingga memiliki kompleksitas waktu linear $O(n)$ dan kompleksitas ruang tambahan $O(1)$.

## Specifications
Menggunakan perulangan `for-in`, *array* (`arrayOf`), variabel mutable (`var`), operator perbandingan/aritmatika (`+=`, `>`, `==`, `++`), dan *string template* (`$variabel`) pada Kotlin.

## Compatibility
Kompatibel dengan seluruh versi dan target Kotlin (JVM, Android, Kotlin/JS, dan Kotlin Native).

## References
W3Schools Kotlin For Loop Real-Life Examples: https://www.w3schools.com/kotlin/kotlin_for_loop_reallife.php
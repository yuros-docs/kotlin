---
date: 2026-12-27T19:36:00+07:00
title: "Kotlin Operators Code Challenge"
group: "Kotlin Tutorial"
sorts: 31
terms: "programming"
owner: "Kayla Muthmainnah"
description: "Translation of the Code Challenge for the Kotlin Operators"
---

## General
Tantangan ini bertujuan untuk menguji pemahaman penggunaan operator dasar aritmatika, penugasan, dan prioritas operator dalam Kotlin melalui kasus nyata menghitung total biaya pembelian suatu barang (*Calculate the Total Cost of an Item*). Tantangan ini mencakup perhitungan subtotal dari harga satuan dan jumlah barang, penerapan persentase diskon, penambahan pajak, hingga menghasilkan nilai total akhir.

## Challenge: Calculate the Total Cost of an Item

**Uji pemahaman Anda tentang operator Kotlin lewat tantangan singkat ini.**

**Intruksi:**
Kerjakan langkah berikut di dalam main():

1. Buat variabel itemPrice dan shippingCost, lalu isi keduanya dengan angka.
2. Buat variabel sum untuk menyimpan hasil itemPrice + shippingCost.
3. Cetak total biaya (sum) dengan println().

Tips: Pakai operator + untuk menjumlahkan dua nilai.

## Attribute

| Komponen Kode | Peran / fungsi                                                             |
|---------------|----------------------------------------------------------------------------|
| fun main()    | Untuk fungsi utama tempat program mulai dijalankan                         |
| val           | Kata kunci untuk mendeklarasikan variabel bersifat read-only               |
| itemPrice     | Untuk variabel penyimpan harga barang (50)                                 |
| shippingCost  | Untuk variabel penyimpan biaya pengiriman (10)                             |
| sum           | Untuk variabel penyimpan hasil penjumlahan (itemPrice + shippingCost)      |
| println()     | Fungsi untuk menampilkan output ke layar/konsol                            |

## Example

### code snippet 1

Kode awal (Editor) yang diberikan pada halaman tantangan:

```kotlin
fun main() {
  // Buat itemPrice di sini

  // Buat shippingCost di sini

  // Buat sum di sini (itemPrice + shippingCost)

  // Cetak sum di sini
}
```

### code snippet 2

Solusi lengkap untuk menyelesaikan tantangan:

```kotlin
fun main() {
  val itemPrice = 50
  val shippingCost = 10
  val sum = itemPrice + shippingCost
  println(sum)
}
```

### code snippet 3

Hasil keluaran (Output) yang ditampilkan saat kode solusi dijalankan:

```plaintext
60
```

### code snippet 4

Alternatif solusi menggunakan `var` (apabila nilai variabel nantinya perlu diubah):

```kotlin
fun main() {
  var itemPrice = 50
  var shippingCost = 10
  var sum = itemPrice + shippingCost
  println(sum)
}
```

### code snippet 5

Alternatif mencetak langsung hasil operasi tanpa menyimpan ke variabel `sum` (untuk eksperimen):

```kotlin
fun main() {
  val itemPrice = 50
  val shippingCost = 10
  println(itemPrice + shippingCost)
}
```

## Security and Privacy
Kode ini tidak memproses data pribadi dan tidak membuka koneksi jaringan. Lokasi eksekusinya bergantung pada alat yang Anda pakai, dan kompilator online bisa mengirim kode ke server mereka. Jangan tempel kata sandi atau data sensitif di sana.

## Technical Summary
- Immutability: solusi pertama memakai val karena nilai ketiga variabel tidak berubah.
- Fungsi main(): titik masuk (entry point) program Kotlin.
- Evaluasi ekspresi: Kotlin menghitung itemPrice + shippingCost, menyimpan 60 ke sum, lalu println(sum) mencetaknya.

## Specifications
- Bahasa pemrograman: Kotlin
- Tipe data: Int, hasil inferensi tipe (type inference)
- Platform: W3Schools Online Kotlin Compiler atau JVM

## Compatibility

| Teknologi / platform              | Status Kompabilitas  | Keterangan                                       |
|-----------------------------------|----------------------|--------------------------------------------------|
| W3Schools Online Compiler         | Kompatibel penuh     | Dapat langsung diuji melalui tombol Check Code   |
| JVM / Java                        | Kompatibel penuh     | Dapat dikompilasi dan dijalankan secara local    |
| Android Studio / IntelliJ IDEA    | Kompatibel penuh     | Berjalan normal sebagai file .kt standar         |    

## Reference
W3Schools. (2026). Kotlin Operators Code Challenge. W3Schools. https://www.w3schools.com/kotlin/kotlin_challenges_operators.php                                             

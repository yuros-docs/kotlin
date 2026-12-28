| **date**       | 2026-12-27 19:36:00 +0700                                    |
|----------------|--------------------------------------------------------------|
| **title**      | Kotlin Operators Code Challenge                              |
| **group**      | Kotlin Tutorial                                              |
| **sorts**      | 31                                                           |
| **terms**      | progamming                                                   |
| **owner**      | Kayla Muthmainnah                                            |
| **description**| Translation of the Code Challenge for the Kotlin Operators   |

## General
## Tantangan: Hitung Total Biaya Barang (Calculate the Total Cost of an Item)

**Uji pemahaman Anda tentang operator Kotlin lewat tantangan singkat ini.**

**Intruksi:**
Kerjakan langkah berikut di dalam main():

1. Buat variabel itemPrice dan shippingCost, lalu isi keduanya dengan angka.
2. Buat variabel sum untuk menyimpan hasil itemPrice + shippingCost.
3. Cetak total biaya (sum) dengan println().

Tips: Pakai operator + untuk menjumlahkan dua nilai.

## Atribute

| Komponen Kode | Peran / fungsi                                                             |
|---------------|----------------------------------------------------------------------------|
| fun main()    | Untuk fungsi utama tempat program mulai dijalankan                         |
| val           | Kata kunci untuk mendeklarasikan variabel bersifat read-only               |
| itemPrice     | Untuk variabel penyimpan harga barang (50)                                 |
| shippingCost  | Untuk variabel penyimpan biaya pengiriman (10)                             |
| sum           | Untuk variabel penyimpan hasil penjumlahan (itemPrice + shippingCost)      |
| println()     | Fungsi untuk menampilkan output ke layar/konsol                            |

## Example

## Code  snipet 1
Kode awal (Editor) yang diberikan pada halaman tantangan:

Kotlin 

fun main() {
  // Buat itemPrice di sini

  // Buat shippingCost di sini

  // Buat sum di sini (itemPrice + shippingCost)

  // Cetak sum di sini
}

## code snipet 2
Solusi lengkap untuk menyelesaikan tantangan:

fun main() {
  val itemPrice = 50
  val shippingCost = 10
  val sum = itemPrice + shippingCost
  println(sum)
}

## code snipet 3
Hasil keluaran (Output) yang ditampilkan saat kode solusi dijalankan:

Plaintext

60

## code snipet 4
Alternatif solusi menggunakan var (apabila nilai variabel nantinya perlu diubah):

fun main() {
  var itemPrice = 50
  var shippingCost = 10
  var sum = itemPrice + shippingCost
  println(sum)
}

## code snipet 5
Alternatif mencetak langsung hasil operasi tanpa menyimpan ke variabel sum (untuk eksperimen):

Kotlin

fun main() {
  val itemPrice = 50
  val shippingCost = 10
  println(itemPrice + shippingCost)
}

## Security and Privacy
Kode ini tidak memproses data pribadi dan tidak membuka koneksi jaringan. Lokasi eksekusinya bergantung pada alat yang Anda pakai, dan kompilator online bisa mengirim kode ke server mereka. Jangan tempel kata sandi atau data sensitif di sana.

## Technical Summary
- Immutability: solusi pertama memakai val karena nilai ketiga variabel tidak berubah.
- Fungsi main(): titik masuk (entry point) program Kotlin.
- Evaluasi ekspresi: Kotlin menghitung itemPrice + shippingCost, menyimpan 60 ke sum, lalu println(sum) mencetaknya.

## Spesification
- Bahasa pemrograman: Kotlin
- Tipe data: Int, hasil inferensi tipe (type inference)
- Platform: W3Schools Online Kotlin Compiler atau JVM

## Compability
| Teknologi / platform              | Status Kompabilitas  | Keterangan                                       |
|-----------------------------------|----------------------|--------------------------------------------------|
| W3Schools Online Compiler         | Kompatibel penuh     | Dapat langsung diuji melalui tombol Check Code   |
| JVM / Java                        | Kompatibel penuh     | Dapat dikompilasi dan dijalankan secara local    |
| Android Studio / IntelliJ IDEA    | Kompatibel penuh     | Berjalan normal sebagai file .kt standar         |    

## Reference
W3Schools. (2026). Kotlin Operators Code Challenge. W3Schools. https://www.w3schools.com/kotlin/kotlin_challenges_operators.php                                             
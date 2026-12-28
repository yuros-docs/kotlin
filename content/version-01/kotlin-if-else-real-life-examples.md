---
date: 2026-12-24T09:00:00+07:00
title: "Kotlin Conditions and If..Else"
group: "Kotlin'
sorts: 26
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "A guide to using conditional statements, if, else, and else if statements, as well as if...else expressions in the Kotlin programming language."
---

# Kotlin If...Else Real-Life Examples

## General
Penerapan pernyataan kondisi `if..else` dalam kasus dunia nyata sangat sering digunakan untuk mengambil keputusan otomatis pada program, seperti mengecek kode pintu masuk, menentukan kelayakan usia memilih, memeriksa angka genap/ganjil, atau mendeteksi suhu.

## Attributes

| Kasus Penggunaan | Operator yang Digunakan | Pengertian |
|---|---|---|
| Validasi Kode / PIN | `==` | Mencocokkan input pengguna dengan nilai kunci yang tersimpan |
| Cek Bilangan Positif/Negatif | `>`, `<` | Membandingkan nilai numerik terhadap angka nol (`0`) |
| Kelayakan Usia (Voting) | `>=` | Memastikan batas minimal usia terpenuhi |
| Deteksi Genap / Ganjil | `%` dan `==` | Menggunakan sisa bagi (*modulo*) 2 untuk menentukan paritas angka |

## Examples

### Contoh Penerapan Dunia Nyata
Berikut adalah beberapa contoh praktis penggunaan `if..else` dalam skenario pemrograman sehari-hari.

#### Contoh asli (Membuka Kunci Pintu)

Gunakan `if..else` untuk memeriksa apakah kode pintu yang dimasukkan sudah benar:

```kotlin
val doorCode = 1337

if (doorCode == 1337) {
  println("Correct code. The door is now open.")
} else {
  println("Wrong code. The door remains closed.")
}
```

#### 5 contoh tambahan

**1.**

```kotlin
val pinAtm = 456789

if (pinAtm == 456789) {
  println("PIN benar. Silakan pilih transaksi.")
} else {
  println("PIN salah. Coba lagi.")
}
```

**2.**

```kotlin
val kodePromo = "HEMAT50"

if (kodePromo == "HEMAT50") {
  println("Diskon 50% berhasil diterapkan.")
} else {
  println("Kode promo tidak valid.")
}
```

**3.**

```kotlin
val nomorKursi = 12

if (nomorKursi == 12) {
  println("Ini adalah kursi Anda.")
} else {
  println("Silakan cari kursi nomor 12.")
}
```

**4.**

```kotlin
val kodeOtp = 8821

if (kodeOtp == 8821) {
  println("Verifikasi berhasil.")
} else {
  println("Kode OTP tidak cocok.")
}
```

**5.**

```kotlin
val platNomor = "F 1234 AB"

if (platNomor == "F 1234 AB") {
  println("Palang parkir terbuka otomatis.")
} else {
  println("Kendaraan tidak terdaftar.")
}
```

#### Contoh asli (Cek Bilangan Positif atau Negatif)
Memeriksa apakah sebuah nilai bernilai positif, negatif, atau nol:

```kotlin
val myNum = 10 // Is this a positive or negative number?

if (myNum > 0) {
  println("The value is a positive number.")
} else if (myNum < 0) {
  println("The value is a negative number.")
} else {
  println("The value is 0.")
}
```

#### 5 contoh tambahan
**1.**
```kotlin
val perubahanSaldo = -50000

if (perubahanSaldo > 0) {
  println("Dana masuk (Kredit)")
} else if (perubahanSaldo < 0) {
  println("Dana keluar (Debit)")
} else {
  println("Tidak ada transaksi")
}
```

**2.**
```kotlin
val suhuRuangan = 0

if (suhuRuangan > 0) {
  println("Di atas titik beku")
} else if (suhuRuangan < 0) {
  println("Di bawah titik beku")
} else {
  println("Tepat pada titik beku (0°C)")
}
```

**3.**
```kotlin
val selisihSkor = 3

if (selisihSkor > 0) {
  println("Tim tuan rumah unggul")
} else if (selisihSkor < 0) {
  println("Tim tamu unggul")
} else {
  println("Skor imbang")
}
```

**4.**
```kotlin
val ketinggian = 120

if (ketinggian > 0) {
  println("Di atas permukaan laut")
} else if (ketinggian < 0) {
  println("Di bawah permukaan laut")
} else {
  println("Tepat di permukaan laut")
}
```

**5.**
```kotlin
val labaRugi = 1500000

if (labaRugi > 0) {
  println("Perusahaan untung")
} else if (labaRugi < 0) {
  println("Perusahaan rugi")
} else {
  println("Impas (Break-even)")
}
```

#### Contoh asli (Kelayakan Usia Memilih)
Menentukan apakah seseorang sudah cukup umur untuk ikut memilih:

```kotlin
val myAge = 25
val votingAge = 18

if (myAge >= votingAge) {
  println("Old enough to vote!")
} else {
  println("Not old enough to vote.")
}
```

#### 5 contoh tambahan
**1.**
```kotlin
val tinggiBadan = 135
val batasTinggi = 120

if (tinggiBadan >= batasTinggi) {
  println("Boleh naik wahana roller coaster.")
} else {
  println("Tinggi badan belum mencukupi.")
}
```

**2.**
```kotlin
val beratBagasi = 22
val batasMaksimal = 20

if (beratBagasi <= batasMaksimal) {
  println("Bagasi lolos tanpa biaya tambahan.")
} else {
  println("Kelebihan berat bagasi.")
}
```

**3.**
```kotlin
val usiaPenonton = 15
val batasUsiaFilm = 17

if (usiaPenonton >= batasUsiaFilm) {
  println("Diperbolehkan menonton film ini.")
} else {
  println("Maaf, film ini khusus 17 tahun ke atas.")
}
```

**4.**
```kotlin
val jamKerja = 42
val standarJam = 40

if (jamKerja > standarJam) {
  println("Mendapatkan upah lembur.")
} else {
  println("Jam kerja reguler.")
}
```

**5.**
```kotlin
val poinLoyalty = 500
val syaratTukar = 300

if (poinLoyalty >= syaratTukar) {
  println("Poin cukup untuk ditukar hadiah.")
} else {
  println("Kumpulkan lebih banyak poin.")
}
```

#### Contoh asli (Cek Angka Genap atau Ganjil)
Memeriksa apakah sebuah angka habis dibagi 2 (genap) atau tidak (ganjil):

```kotlin
val myNum = 5

if (myNum % 2 == 0) {
  println("$myNum is even")
} else {
  println("$myNum is odd")
}
```

#### 5 contoh tambahan
**1.**
```kotlin
val nomorRumah = 14

if (nomorRumah % 2 == 0) {
  println("Rumah nomor $nomorRumah berada di sisi genap")
} else {
  println("Rumah nomor $nomorRumah berada di sisi ganjil")
}
```

**2.**
```kotlin
val tanggal = 27

if (tanggal % 2 == 0) {
  println("Tanggal $tanggal berlaku aturan genap")
} else {
  println("Tanggal $tanggal berlaku aturan ganjil")
}
```

**3.**
```kotlin
val jumlahPeserta = 18

if (jumlahPeserta % 2 == 0) {
  println("Peserta $jumlahPeserta bisa dibagi menjadi pasangan lengkap")
} else {
  println("Peserta $jumlahPeserta menyisakan 1 orang tanpa pasangan")
}
```

**4.**
```kotlin
val halamanBuku = 102

if (halamanBuku % 2 == 0) {
  println("Halaman $halamanBuku berada di sisi kiri buku")
} else {
  println("Halaman $halamanBuku berada di sisi kanan buku")
}
```

**5.**
```kotlin
val nomorAntrian = 33

if (nomorAntrian % 2 == 0) {
  println("Antrian $nomorAntrian menuju loket genap")
} else {
  println("Antrian $nomorAntrian menuju loket ganjil")
}
```

## Security and Privacy
Pada skenario dunia nyata seperti verifikasi PIN, kode pintu, atau OTP, nilai sensitif tidak boleh ditulis langsung (*hardcoded*) di dalam kode sumber dan harus dibandingkan melalui mekanisme *hashing* atau validasi sisi server (*backend*).

## Technical Summary
Penggunaan operator perbandingan dan aritmatika (`%`) dalam blok `if..else` berjalan dalam waktu konstan $O(1)$ dan memanfaatkan *string templates* (`$variable`) untuk menyisipkan nilai ke dalam teks keluaran secara efisien.

## Specifications
Implementasi standar percabangan `if..else` dan *string interpolation* pada bahasa pemrograman Kotlin.

## Compatibility
Dapat dijalankan di seluruh lingkungan Kotlin (Android Studio, IntelliJ IDEA, maupun Kotlin Playground).

## References
W3Schools Kotlin Tutorial: https://www.w3schools.com/kotlin/kotlin_conditions_reallife.php
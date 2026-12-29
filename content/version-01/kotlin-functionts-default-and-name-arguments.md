---
date: 2026-12-27T09:00:00+07:00
title: "Default dan Named Arguments"
group: "Kotlin"
sorts: 16
terms: "programing"
owner: Ghina Tsawab
description: "A guide to default and named arguments in Kotlin, covering their attributes, code examples, security considerations, and platform compatibility."
---

## General

Biasanya, saat memanggil fungsi, argumen diisi sesuai urutan parameternya. Kotlin memiliki dua fitur yang membuat pemanggilan fungsi lebih praktis (JetBrains, n.d.-b):

- **Default value (nilai bawaan):** parameter diberi nilai dengan tanda `=`, sehingga menjadi parameter opsional. Jika argumennya tidak diisi, nilai itulah yang dipakai. Fitur ini mengurangi kebutuhan *function overloading*.
- **Named arguments (argumen bernama):** nama parameter ditulis saat fungsi dipanggil. Kode lebih mudah dibaca, terutama jika argumennya banyak atau berupa `Boolean` dan `null`, dan urutan argumen boleh ditukar.

Keduanya dapat digabung. Jika sebuah fungsi memiliki banyak nilai bawaan, cukup sebut nama parameter yang ingin diubah.

```kotlin
fun namaFungsi(parameter: Tipe = nilaiBawaan) { }

namaFungsi(parameter = nilaiBaru)
```

## Attribute

| Atribut | Fungsi | Contoh |
|---|---|---|
| `=` pada parameter | Menetapkan nilai bawaan | `fun sapa(nama: String = "Teman")` |
| `namaParameter = nilai` | Mengirim argumen berdasarkan nama | `sapa(nama = "Budi")` |
| Argumen posisional | Mengirim argumen berdasarkan urutan | `sapa("Budi")` |
| Campuran | Setelah ada nilai bawaan yang dilewati, semua argumen berikutnya harus bernama | `pesan("Mie", pedas = true)` |
| Nilai bawaan berupa ekspresi | Boleh berupa pemanggilan fungsi atau perhitungan dari parameter yang dideklarasikan lebih dahulu | `len: Int = b.size` |
| `override` | Selalu memakai nilai bawaan dari fungsi induk, tidak boleh ditulis ulang | `override fun draw(width: Int, height: Int)` |
| `@JvmOverloads` | Membuat *overload* agar nilai bawaan dapat dimanfaatkan dari Java | `@JvmOverloads fun sapa(...)` |

## Example

Setiap bagian berikut memuat satu contoh default parameter (A) dan satu contoh named arguments (B). Contoh disusun sendiri berdasarkan aturan pada dokumentasi Kotlin (JetBrains, n.d.-b).

###  code snipet 1

**A. Default parameter: salam**

```kotlin
fun sapa(nama: String = "Teman") {
    println("Halo, $nama")
}

fun main() {
    sapa("Budi")
    sapa()
}
```

Output:

```
Halo, Budi
Halo, Teman
```

**B. Named arguments: biodata**

```kotlin
fun biodata(nama: String, umur: Int) {
    println("$nama, $umur tahun")
}

fun main() {
    biodata(umur = 20, nama = "Rina")
}
```

Output:

```
Rina, 20 tahun
```

###  code snipet 2

**A. Default parameter: pangkat**

```kotlin
fun pangkat(angka: Int, eksponen: Int = 2): Int {
    var hasil = 1
    for (i in 1..eksponen) {
        hasil *= angka
    }
    return hasil
}

fun main() {
    println(pangkat(5))
    println(pangkat(2, 4))
}
```

Output:

```
25
16
```

**B. Named arguments: luas persegi panjang**

```kotlin
fun luas(panjang: Int, lebar: Int) {
    println("Luas: ${panjang * lebar}")
}

fun main() {
    luas(lebar = 4, panjang = 7)
}
```

Output:

```
Luas: 28
```

###  code snipet 3

**A. Default parameter: harga setelah diskon**

```kotlin
fun hargaAkhir(harga: Int, diskon: Int = 10): Int {
    return harga - (harga * diskon / 100)
}

fun main() {
    println(hargaAkhir(50000))
    println(hargaAkhir(50000, 25))
}
```

Output:

```
45000
37500
```

**B. Named arguments: pengurangan**

```kotlin
fun kurang(a: Int, b: Int) {
    println(a - b)
}

fun main() {
    kurang(a = 10, b = 3)
    kurang(b = 10, a = 3)
}
```

Output:

```
7
-7
```

###  code snipet 4

**A. Default parameter: garis pembatas**

```kotlin
fun garis(simbol: String = "-", panjang: Int = 10) {
    println(simbol.repeat(panjang))
}

fun main() {
    garis()
    garis("=")
    garis("*", 5)
}
```

Output:

```
----------
==========
*****
```

**B. Named arguments: jadwal kuliah**

```kotlin
fun jadwal(matkul: String, hari: String, ruang: String) {
    println("$matkul: $hari, ruang $ruang")
}

fun main() {
    jadwal(ruang = "B2", matkul = "Basis Data", hari = "Senin")
}
```

Output:

```
Basis Data: Senin, ruang B2
```

###  code snipet 5

**A. Default parameter: data mahasiswa**

```kotlin
fun daftar(nama: String, semester: Int = 1) {
    println("$nama - semester $semester")
}

fun main() {
    daftar("Sari")
    daftar("Dani", 3)
}
```

Output:

```
Sari - semester 1
Dani - semester 3
```

**B. Named arguments digabung dengan default value**

```kotlin
fun pesan(menu: String, jumlah: Int = 1, pedas: Boolean = false) {
    println("$menu x$jumlah, pedas: $pedas")
}

fun main() {
    pesan("Bakso", pedas = true)
    pesan("Mie", jumlah = 3)
}
```

Output:

```
Bakso x1, pedas: true
Mie x3, pedas: false
```

## Security and Privacy

Bagian ini berisi saran praktik dari penulis dan tidak diambil dari daftar referensi.

- **Nilai bawaan yang aman.** Pilih nilai paling ketat, misalnya `isAdmin: Boolean = false`, agar kelalaian mengisi argumen tidak membuka akses.
- **Tanpa rahasia di kode.** Jangan menjadikan kata sandi, token, atau *API key* sebagai nilai bawaan.
- **Validasi input.** Nilai dari pengguna tetap perlu diperiksa, misalnya diskon harus berada di antara 0 dan 100 dengan `require()`.
- **Parameter bertipe sama.** Gunakan named arguments agar nilai tidak tertukar, misalnya pengirim dan penerima pada transaksi.
- **Data pribadi.** Hindari mencetak data pribadi seperti nama dan umur ke log pada aplikasi produksi.

## Technical Summary

- Nilai bawaan hanya dievaluasi jika fungsi dipanggil tanpa argumen untuk parameter tersebut (JetBrains, n.d.-b).
- Jika parameter bernilai bawaan berada sebelum parameter wajib, nilai bawaannya hanya dapat digunakan dengan memanggil argumen berikutnya memakai nama. Pengecualiannya adalah *trailing lambda* sebagai parameter terakhir (JetBrains, n.d.-b).
- Saat memanggil fungsi Java di JVM, sintaks named arguments tidak dapat digunakan (JetBrains, n.d.-b).
- Untuk setiap parameter bernilai bawaan, `@JvmOverloads` menambah satu *overload* tanpa parameter tersebut dan semua parameter di sebelah kanannya (JetBrains, n.d.-a).
- `@JvmOverloads` dapat dipakai pada fungsi dan konstruktor, tetapi tidak pada metode abstrak, termasuk metode di *interface* (JetBrains, n.d.-a, n.d.-c).
- Jika semua parameter konstruktor memiliki nilai bawaan, konstruktor publik tanpa argumen dibuat meskipun tanpa `@JvmOverloads` (JetBrains, n.d.-a).
- `@IntroducedAt` adalah alternatif untuk membuat *overload* berdasarkan versi API. Menggabungkannya dengan `@JvmOverloads` memunculkan peringatan kompilator (JetBrains, n.d.-a).
- Catatan penulis: mengganti nama parameter pada sebuah library dapat merusak kode pemanggil yang memakai named arguments.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Versi stabil terbaru | 2.5.0, dirilis 2 Desember 2026 (JetBrains, n.d.-d) |
| Pengembang | JetBrains dan kontributor |
| Jenis fitur | Fitur deklarasi dan pemanggilan fungsi |
| Berlaku pada | Fungsi dan konstruktor |
| Ekstensi file | `.kt`, `.kts` |

## Compability

| Teknologi | Default value | Named arguments | Catatan |
|---|---|---|---|
| Kotlin/JVM | Ya | Ya | Untuk fungsi Kotlin |
| Android | Ya | Ya | Melalui Kotlin/JVM |
| Kotlin/JS | Ya | Ya | Untuk pemanggilan dari kode Kotlin |
| Kotlin/Native | Ya | Ya | Untuk pemanggilan dari kode Kotlin |
| Kotlin/Wasm | Ya | Ya | Untuk pemanggilan dari kode Kotlin |
| Java memanggil Kotlin | Terbatas | Tidak | Default value memerlukan `@JvmOverloads` atau `@IntroducedAt` |
| Kotlin memanggil Java | Tidak | Tidak | Java tidak memiliki default value |

Referensi di bawah tidak merinci dukungan per platform. Baris Kotlin/JVM sampai Kotlin/Wasm didasarkan pada sifat keduanya sebagai fitur bahasa Kotlin.

## Reference

- JetBrains. (n.d.-a). *Calling Kotlin from Java*. Kotlin Documentation. https://kotlinlang.org/docs/java-to-kotlin-interop.html
- JetBrains. (n.d.-b). *Functions*. Kotlin Documentation. https://kotlinlang.org/docs/functions.html
- JetBrains. (n.d.-c). *JvmOverloads*. Kotlin API Reference. https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.jvm/-jvm-overloads/
- JetBrains. (n.d.-d). *Kotlin release process*. Kotlin Documentation. https://kotlinlang.org/docs/releases.html


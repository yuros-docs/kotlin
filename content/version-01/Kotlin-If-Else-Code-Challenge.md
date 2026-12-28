---
Date: 2026-12-27T09:00:00+07:00
Title: "Kotlin If...Else Code Challenge"
Grup: Kotlin
Sorts: 22
Terms: "Programing"
Owner: Nur Adelia Sispa
Description: "Explanation of if, else, and else if branching in Kotlin along with code examples."
---

## General

`if...else` adalah struktur percabangan yang digunakan untuk membuat pilihan atau menentukan keputusan dalam program. Jadi, program akan mengecek kondisinya terlebih dahulu. Jika kondisinya benar (true), program akan menjalankan perintah yang sesuai. Tapi jika salah (false), program akan menjalankan perintah lainnya. Jika kondisinya lebih dari satu, gunakan `else if`. Pengecekan dilakukan dari atas sampai menemukan kondisi yang benar (true). Jika tidak ada yang benar, bagian `else` yang dijalankan.

Di Kotlin, `if` juga bisa digunakan untuk menghasilkan suatu nilai, bukan hanya menjalankan perintah. Sedangkan Code Challenge adalah latihan yang digunakan untuk mencoba membuat kode sendiri agar lebih memahami materi yang sudah dipelajari.

## Atribute

| Elemen | Fungsi |
|---|---|
| `if` | Digunakan jika kondisi yang diperiksa bernilai benar (true). |
| `else if` | Digunakan untuk mengecek kondisi lain jika kondisi sebelumnya bernilai salah (false). |
| `else` | Digunakan jika semua kondisi yang diperiksa ternyata bernilai salah (false). |
| `=`, `!=` | Digunakan untuk membandingkan apakah nilai di dalamnya bernilai sama atau tidak sama. |
| `<`, `>`, `<=`, `>=` | Digunakan untuk membandingkan apakah nilai di dalamnya bernilai lebih kecil, lebih besar, atau sama dengan nilai lainnya. |
| `&&`, `\|\|`, `!` | Digunakan untuk logika DAN, ATAU, dan TIDAK dalam sebuah kondisi. |

## Example

Bentuk umum:

```Kotlin
if (kondisi 1) {
    // kondisi 1 benar
} else if (kondisi 2) {
    // kondisi 1 salah, kondisi 2 benar
} else {
    // semua salah
}
```

### code snipet 1

If sederhana.

```kotlin
fun main() {
    val nilai = 80
    if (nilai >= 75) {
        println("lulus")
    }
}
```

Output:

```
Lulus
```

### code snipet 2

If...else.

Cek kuota internet

```kotlin
fun main() {
    val sisaKuota = 0
    if (sisaKuota > 0) {
        println("Internet aktif")
    } else {
        println("Kuota habis")
    }
}
```

Output:

```
Kuota habis
```

### code snipet 3

Else if.

Status baterai.

```kotlin
fun main() {
    val baterai = 35
    if (baterai >= 80) {
        println("Baterai penuh")
    } else if (baterai >= 30) {
        println("Baterai cukup)
    } else {
        println("Segera isi daya)
    }
}    
```

Output:

```
Baterai cukup
```

### code snipet 4

If sebagai pemberi nilai. Bagian 'else' wajib ada.

Gratis ongkir dengan if sebagai ekspresi.

```kotlin
fun main () {
    val belanja = 75000
    val ongkir = if (belanja >= 50000) 0 else 10000
    println("Total bayar: Rp${belanja + ongkir}")
}
```

Output:

```
Total bayar: Rp75000
```

### code snipet 5

If dengan operator logika.

```kotlin
fun main() {
    val punyaTiket = true
    val umur = 12
    if (punyaTiket && umur >= 13) {
        println("Silakan masuk")
    } else {
        println("Tidak bisa masuk")
    }
}
```

Output

```
Tidak bisa masuk
```

## Security and Privacy

- Periksa terlebih dahulu data yang dimasukkan pengguna sebelum digunakan dalam program.
- Jangan menuliskan kata sandi atau PIN secara langsung di dalam kode.
- Jika kondisi tidak terpenuhi, `else` harus menolak akses.
- Jangan menampilkan atau menyimpan data pribadi pengguna ke dalam log.

## Technical Summary

- Kondisi yang digunakan harus bertipe `Boolean`. yaitu hanya memiliki nilai `true` atau `false`. Angka seperti `1` atau `0` tidak bisa langsung digunakan sebagai kondisi.
- Kotlin tidak menggunakan operator ternary seperti bahasan pemrograman lain. Sebagai gantinya, kotlin menggunakan `if...else` untuk menentukan dan memberikan nilai.
- Jika menggunakan `if...else` dalam bentuk blok kode, nilai yang dihasilkan diambil dari baris terakhir pada setiap blok.
- Jika memiliki banyak pilihan kondisi, `when` biasanya lebih mudah digunakan dan dibaca.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Pengembang | JetBrains |
| Ekstensi file | `.kt` |
| Paradigma | Berorientasi objek dan fungsional |
| Jenis fitur | Alur kontrol (control flow) |

## Compability

| Teknologi / Platform | Dukungan `if...else` | Keterangan |
|---|---|---|
| Kotlin/JVM | Ya | Berjalan di Java Virtual Machine |
| Android | Ya | Dipakai dalam pengembangan aplikasi Android |
| Kotlin/JS | Ya | Dikompilasi ke JavaScript|
| Kotlin/Native | Ya | Dikompilasi ke kode mesin |
| Kotlin/Wasm | Ya | Dikompilasi ke WebAssembly |

## Reference

- W3Schools. (n.d.-a). Kotlin conditions code challenge. https://www.w3schools.com/kotlin/kotlin_challenges_conditions.php
- W3Schools. (n.d.-b). Kotlin if ... else. https://www.w3schools.com/kotlin/kotlin_conditions.php 

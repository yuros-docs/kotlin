---
date: 2026-12-27 
title: "Kotlin While Loop: Real-Life Examples"
group: "Kotlin"
sorts: 2
terms: "programming"
owner: "[Firsya Faridah]"
description: "Arithmetic, assignment, comparison, and logical operators in Kotlin."
---

## General
while menjalankan sekumpulan perintah berulang-ulang selama kondisinya masih
true. Supaya perulangan bisa berhenti, ada nilai di dalamnya yang harus berubah 
menuju kondisi false.

## Contoh dari w3school
Logika dan angkanya mengikuti halaman sumber, sedangkan nama variabel, teks, dan penjelasannya ditulis ulang.
fun main() {
    var hitung = 5
    while (hitung > 0) {
        println(hitung)
        hitung--
    }
    println("Mulai!")
}

Output:
5
4
3
2
1
Mulai!

Angka di cetak lalu dikurangi 1 sampai nilainya tidak lagi lebih dari 0. 

## Attribute
- Prasyarat: variabel dan operator
- Jenis materi: penerapan perulangan
- Tingkat materi: pemula

## Example
1. Code snippet 1: Mengisi baterai
fun main() {
    var baterai = 20 
    while (baterai < 100) {
        baterai += 20 
        println("Baterai $baterai%")
    }
}

Output:
Baterai 40%
Baterai 60%
Baterai 80%
Baterai 100%

Pengisian berhenti saat baterai penuh.

2. Code snippet 2: Membeli jajan
fun main() {
    var uang = 10000
    var jumlah = 0 
    while (uang >= 3000) {
        uang -= 3000
        jumlah+++
    }
    println ("Dapat $jumlah jajan, sisa $uang")
}

Output:
Dapat 3 jajan, sisa 1000

Perulangan berjalan selama uang masih cukup.

3. Code snippet 3: Membaca buku
fun main() {
    var halaman = 0 
    var hari = 0 
    while (halaman < 50) {
        halaman += 12
        hari++
    }
    println("Selesai dalam $hari hari")
}

Output:
Selesai dalam, 5 hari 

Setiap hari dibaca 12 halaman sampai buku 50 halaman selesai.

4. Code snippet 4: Nomor antrean 
fun main() {
    var nomor = 1
    while (nomor <= 3) {
        println("Antrean nomor $nomor")
        nomor+++
    }
}

Output:
Antrean nomor 1
Antrean nomor 2
Antrean nomor 3

Nomor dipanggil berurutan sampai nomor 3

5. Code snippet 5: Menjumlahkan angka
fun main() {
    var i = 0 
    var total = 0 
    while (i <= 10) {
        total += i 
        i++
    }
    println("Total: $total")
}

Output: 
Total: 55

Menjumlahkan angka 1 sampai 10

## Security and Privacy
Perulangan yang kodisinya tidak pernah false akan berjalan terus dan menghabiskan 
sumber daya peringkat 

## Technical Summary
- Kondisi dicek sebelum setiap putaran
- Nilai dalam kondisi harus berubah di dalam perulangan 

## Spesifications
Tidak ada spesifikasi teknis khusus

## Compability
- Kotlin/JVM: Didukung
- Android: Didukung
- Kotlin/JS: Didukung
- Kotlin/Native: Didukung

## Reference: W3Schools. (n.d.). *Kotlin while loop real-life examples*. https://www.w3schools.com/kotlin/kotlin_while_loop_reallife.php

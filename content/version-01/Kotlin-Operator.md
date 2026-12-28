| **date**       | 2026-12-27 14:02:00 +0700                                                        |
|----------------|----------------------------------------------------------------------------------|
| **title**      | Kotlin Operators                                                                 |
|----------------|----------------------------------------------------------------------------------|                                                                                  
| **group**      | Kotlin Tutorial                                                                  |
|----------------|----------------------------------------------------------------------------------|                                                             
| **sorts**      | 30                                                                               |
| ---------------|----------------------------------------------------------------------------------|                                                                               
| **terms**      | progamming                                                                       |
|----------------|----------------------------------------------------------------------------------|                                                                            
| **owner**      | Kayla Muthmainnah                                                                |
|----------------|----------------------------------------------------------------------------------|                                                                     
| **description**| Translation of Operators in the Kotlin Progamming Language                       |

## General

Operator menjalankan operasi pada variabel dan nilai. Nilai yang diolah disebut **oper	and**, dan operator menentukan operasinya.

| Operand | Operator | Operand |
|---------|----------|---------|
|   100   |     +    |    50   |



Kotlin punya beberapa kelompok operator Utama:
- **Operator Aritmatika (*Arithmetic operators*):** untuk menghitung operasi matematika umum.
- **Operator Penugasan (*Assignment operators*):** untuk memberikan nilai pada variabel.
- **Operator Perbandingan (*Comparison operators*):** untuk membandingkan dua nilai (mengembalikan nilai Boolean 'true' atau 'false').
- **Operator Logika (*Logical operators*): ** untuk menentukan logika di antara variabel atau nilai.

## Attribute

Berikut ini adalah atribut atau daftar simbol operator aritmatika dasar dalam Kotlin:

| Operator | Nama                        | Fungsi                                                        | Contoh |
|----------|-----------------------------|---------------------------------------------------------------|--------|
|    +     | Penjumlahan (addition)      | Untuk menjumlahkan dua nilai                                  | x + y  |
|    -     | Pengurangan (substraction)  | Untuk mengurangi nilai pertama dan nilai kedua                | x - y  |
|    *     | Perkalian (multiplication)  | Untuk mengalikan dua nilai                                    | x * y  |
|    /     | Pembagian (division)        | Untuk membagi nilai membagi nilai pertama dengan nilai kedua  | x / y  |
|    %     | Sisa bagi (modulus)         | Untuk menghasilkan sisa pembagian                             | x % y  |
|    ++    | Kenaikan (increment)        | Untuk menambah nilai sebesar 1                                | ++x    |
|    --    | Penurunan (digrement)       | Untuk mengurangi nilai sebesar 1                              | --x    |

## Example

Berikut ini adalah contoh penggunaan operator dan penyelesaian tantangan kode 

### code snipet 1
Menjumlahkan dua angka
'''kotlin
var x = 100 + 50

### code snipet 2 
Operator + dapat digunakan untuk menjumlahkan variabel dengan nilai atau  dengan variabel lain:

Kotlin 

var sum1 = 100 + 50      // 150 (100 + 50)
var sum2 = sum1 + 250    // 400 (150 + 250)
var sum3 = sum2 + sum2   // 800 (400 + 400)

### code snipet 3 
Operator penugasan = memberikan nilai 10 ke variabel x.

Kotlin

var x = 10

### code snipet 4
Operator penugasan pemjumlahan (+=) untuk mnambahkan suatu nilai ke sebuah variabel:

Kotlin

var x = 10
x += 5

### code snipet 5
Contoh penggunaan operator aritmatika lainnya seperti pengurangan, perkalian, dan modulus:

Kotlin

var x = 10
var y = 3
println(x - y) //  7
println(x * y) //  30
println(x % y) //  1

## Security and Privacy
Kotlin menjalankan operasi aritmatika dan penugasan di memori lokal, dan operasi itu sendiri tidak mengirim data ke luar. Saat membangun aplikasi, waspadai dua hal:

Integer overflow: hasil yang melewati batas Int akan berputar (wrap around) ke nilai yang salah tanpa memunculkan error. Pakai Long untuk angka besar.
Pembagian dengan nol: pada bilangan bulat, / dan % dengan pembagi nol melempar ArithmeticException. Periksa input pengguna sebelum menghitung.

## Technical Summary
- Operand dan operator: ekspresi operasi menghubungkan nilai atau variabel (operand) dengan simbol operasi (operator).
- Prioritas operator (precedence): Kotlin menghitung perkalian, pembagian, dan sisa bagi sebelum penjumlahan dan pengurangan.

## Spesification
- Bahasa pemrograman: Kotlin
- Tipe data umum: Int, Long, Float, Double, Boolean
- Platform: JVM, Android, Kotlin Multiplatform, atau kompilator online seperti W3Schools Kotlin Compiler

## Compability

| Teknologi/platform       | Status Kompatibilitas | Keterangan                                          |
|--------------------------|-----------------------|-----------------------------------------------------|
| JVM / Java               | Kompatibel penuh      | Dapat dijalankan di semua versi modern Java/JVM     |
| Android Studio           | Kompatibel penuh      | Bahasa resmi pengembangan aplikasi Android          |
| W3Schools Online Compiler| Kompatibel penuh      | Mendukung seluruh contoh sintaks operator Kotlin    |

## Reference
W3Schools. (2026). Kotlin Operators. W3Schools. https://www.w3schools.com/kotlin/kotlin_operators.php



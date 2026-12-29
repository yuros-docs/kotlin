---
date: 2026-12-28T09:00:00+07:00
title: "Syntax"
group: "Kotlin"
sorts: 43
terms: "programming"
owner: "Divania-Choirunnisa"
description: "introduces Kotlin syntax, including the main() function, the fun keyword, println() function, curly braces, and main function parameters."
---

## General
### Sintaks Kotlin
Di bab sebelumnya, kita membuat file Kotlin dengan nama `Main.kt`, dan kita menggunakan kode pada contoh untuk menampilkan "Hello World" di layar:
**Contoh:**

```
fun main() {
      println("Hello World")
}
```
**Penjelasan contoh:**
Kata kunci ```fun``` digunakan untuk mendeklarasikan suatu fungsi. Suatu fungsi adalah sekelompok kode yang dibuat untuk mengerjakan tugas tertentu. Pada contoh di atas, itu ```fun``` mendeklarasikan fungsi ```main()```.
Fungsi ```main()``` akan kamu lihat di setiap Kotlin program. fungsi ini digunakan untuk menjalankan kode. Setiap kode yang ada di dalam kurung kurawal ```{}``` fungsi ```main``` akan dijalankan.
Contoh, fungsi ```println()``` di dalam ```main()```, maka itu akan dijalankan. Fungsi ```println()``` digunakan untuk output/menampilkan text, di contoh tadi itu akan menampilkan output "Hello World."
**Bagus untuk tau:** Di Kotlin, pertanyaan kode tidak harus diakhiri dengan tanda titik koma atau semicolon (;), yang sering diharuskan di bahasa pemrograman lain seperti Java, C++, C#, dan lain-lain.

### Parameter Utama
Sebelum kotlin versi 1.3, fungsi ```main``` harus digunakan bersama parameternya, misal: ```fun main(args: Array<String>). Contoh di atas harus ditulis seperti ini:

```
fun main(args: Array<String>) {
    println("Hello World")
}
```
**Catatan:** Aturan ini sudah tidak diharuskan lagi, program akan tetap berjalan tanpa itu. Tetapi, itu tidak akan berbahaya jika masih tetap ingin menggunakannya.

## Attribute
Kotlin tidak mengharuskan penggunaan tanda titik koma (;) di akhir pernyataan kode. Sejak Kotlin versi 1.3, fungsi `main()` dapat ditulis tanpa parameter `args: Array<String>`.

## Example
###  code snipet 1 
```
 fun main() {
        println("Hai Ohyul")
    }
```
###  code snipet 2
```
fun main() {
    println("Bismillah Edinburgh")
}
```
###  code snipet 3
```
fun main() {
    println("Ke Edinburgh sama ohyul")
}
```

###  code snipet 4 
```
fun main(args: Array<String>) {
    println("Haaaai")
}
```
###  code snipet 5
```
fun main(args: Array<String>) {
    println("Newjeans never die")
}
```
## Security and Privacy

Tidak ada pembahasan khusus pada halaman ini

## Technical Summary
Program Kotlin menggunakan fungsi `main()` sebagai titik awal untuk menjalankan kode. Kata kunci `fun` digunakan untuk mendeklarasikan fungsi, sedangkan `println()` digunakan untuk menampilkan teks ke layar. Kode di dalam fungsi ditulis menggunakan tanda kurung kurawal {}.


## Spesifications

Tidak ada pembahasan khusus pada halaman ini.

## Compability

| **Fitur** | **Kompatibilitas** |
| ----------|------------------ |
| main() tanpa parameter | Kompatibel sejak Kotlin 1.3 |
| main(args: Array< String >) | Tetap kompatibel setelah Kotlin 1.3 |

## Reference

W3Schools. (n.d.). *Kotlin Syntax*. https://www.w3schools.com/kotlin/kotlin_syntax.php 

    

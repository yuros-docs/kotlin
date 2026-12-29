---
date: 2026-12-28
title: "Kotlin While Loop Code Challenge"
group: "Kotlin"
sorts: 53  
terms: "loop"
owner: Annisa Salsabila
description: "Example of a kotlin while loop code challenge"
---  

## Challenge: Hitung dari 1 sampai 5
### Intruksi
 Di dalam `main()`, Selesaikan langkah berikut:
 1. Buat variabel bernama `i` dengan `var`, dan atur nilainya menjadi 1
 2. Gunakan `while` perulangan yang berjalan selama i<=5
 3. Di dalam loop, cetak `i` dengan `println()`
 4. Di dalam loop, tambahkan `i` dari 1 `(i++)`  
 Catatan: Gunakan `var`, karena nilai `i` berubah, jika lupa menambahkan `i` maka perulangan tidak akan pernah selesai.
    
## Exampple
### Contoh 1
```kotlin
fun main() {
    var i = 1
    while (i<=5) {
        println(i)
        i++
    }
}
```
### Contoh 2
```kotlin
fun main() {
    var i = 1
    while (i<=15) {
        println(i)
        i +=2
    }
}
```
### Contoh 3
```kotlin
fun main() {
    var i = 1
    var total = 0

    while (i<=8) {
        total += i
        i++
    }
    println("Jumlah: $total")
}
```
### Contoh 4
```kotlin
fun main() {
    var char = 'A'
    while (char <= 'J') {
        println("$char")
        char++
    }
}
```
### Contoh 5
```kotlin
fun main() {
    var vokal = "AIUEO"
    var i = 0

    while (i < vokal.length) {
        println(vokal[i])
        i++
    }
}
```

## Referensi
* W3Schools. (n.d.). Kotlin while loop code challenge. https://www.w3schools.com/kotlin/kotlin_challenges_while_loop.php
---
date: 2026-12-29T20:31:00+07:00
title: "Kotlin String Template: Membuat Pesan Sapaan"
group: "Kotlin"
sorts: 1
terms: "programming, Kotlin, string, string template"
owner: "Maulana Malik Ibrahim"
description: "Basic documentation on the use of Strings and String Templates in Kotlin through a greeting message program example.."
---

## General

### 1. Pengertian String

String adalah tipe data yang digunakan untuk menyimpan teks, seperti nama, alamat, pesan, atau kalimat. Nilai `String` ditulis dengan tanda petik dua (`"`).

Contoh:

```kotlin
val nama = "John"
val pesan = "Hello"
```

Variabel `nama` dan `pesan` menyimpan teks. Kotlin memperlakukan `String` sebagai objek yang nilainya tidak dapat diubah (*immutable*). Jika teks perlu diolah, operasi seperti `uppercase()` menghasilkan nilai `String` baru dan tidak mengubah nilai awalnya.

### 2. Deklarasi Variabel String

Kotlin menyediakan dua kata kunci umum untuk membuat variabel:

- `val`: referensi hanya dapat diberi nilai satu kali.
- `var`: nilai variabel dapat diubah kembali.

Contoh:

```kotlin
val name = "John"
var greeting = "Hello"

greeting = "Welcome"
```

Kotlin dapat menyimpulkan tipe data dari nilai yang diberikan (*type inference*). Tipe `String` juga dapat ditulis secara eksplisit:

```kotlin
val name: String = "John"
```

### 3. String Template

*String template* adalah fitur Kotlin untuk memasukkan nilai variabel atau hasil ekspresi langsung ke dalam teks.

Ada dua bentuk utama:

1. `$variable` digunakan untuk memasukkan nilai variabel sederhana.
2. `${expression}` digunakan untuk memasukkan ekspresi, pemanggilan fungsi, atau operasi yang lebih kompleks.

Contoh penggunaan variabel:

```kotlin
val name = "John"
println("Hello, $name")
```

Output:

```text
Hello, John
```

Contoh penggunaan ekspresi:

```kotlin
val name = "John"
println("Name length: ${name.length}")
```

Output:

```text
Name length: 4
```

### 4. String Biasa dan Raw String

Kotlin memiliki dua bentuk literal string:

- *Escaped string*, menggunakan tanda petik dua (`"..."`). Karakter khusus seperti baris baru dapat ditulis menggunakan escape sequence, misalnya `\n`.
- *Raw string*, menggunakan tiga tanda petik dua (`"""..."""`). Bentuk ini dapat memuat beberapa baris dan tidak memproses escape sequence dengan cara yang sama seperti string biasa.

Contoh:

```kotlin
val normal = "Hello\nKotlin"
val raw = """Hello
Kotlin"""
```

### 5. Mengolah String

Kotlin menyediakan sejumlah properti dan fungsi untuk mengolah teks. Beberapa yang umum digunakan:

| Properti/Fungsi | Kegunaan | Contoh |
|---|---|---|
| `length` | Mengambil jumlah karakter dalam string | `name.length` |
| `uppercase()` | Menghasilkan teks huruf kapital | `name.uppercase()` |
| `lowercase()` | Menghasilkan teks huruf kecil | `name.lowercase()` |
| `isEmpty()` | Memeriksa apakah string kosong | `name.isEmpty()` |
| `ifEmpty { ... }` | Menggunakan nilai pengganti jika string kosong | `name.ifEmpty { "Guest" }` |
| `trim()` | Menghapus spasi di awal dan akhir | `name.trim()` |

Fungsi-fungsi tersebut menghasilkan nilai baru atau nilai pemeriksaan; fungsi itu tidak mengubah isi `String` awal.

### 6. Tantangan

Tantangannya adalah untuk membuat program sederhana yang menyimpan nama ke dalam variabel `name`, kemudian menampilkan pesan sapaan dengan *string template*.

Langkah pengerjaan:

1. Buat fungsi `main()` sebagai titik awal program.
2. Deklarasikan variabel `name` dan isi dengan teks, misalnya `"John"`.
3. Gunakan `println()` untuk menampilkan teks `"Hello, "` diikuti nilai variabel melalui `$name`.
4. Jalankan program dan periksa hasilnya.

Program dasar:

```kotlin
fun main() {
    val name = "John"
    println("Hello, $name")
}
```

Output:

```text
Hello, John
```

---

## Attributes

Bagian ini berisi karakteristik dan elemen yang digunakan dalam dokumentasi:

| Elemen | Keterangan |
|---|---|
| `String` | Tipe data untuk menyimpan teks. |
| `val` | Mendeklarasikan variabel yang nilainya tidak dapat ditetapkan ulang. |
| `var` | Mendeklarasikan variabel yang nilainya dapat diubah. |
| `$name` | Menyisipkan nilai variabel `name` ke dalam string. |
| `${...}` | Menyisipkan ekspresi Kotlin ke dalam string. |
| `println()` | Menampilkan teks ke keluaran dan mengakhiri baris. |
| `main()` | Fungsi utama yang menjadi titik masuk program Kotlin sederhana. |
| `uppercase()` | Menghasilkan string dengan huruf kapital. |
| `ifEmpty { ... }` | Menyediakan nilai alternatif ketika string kosong. |

---

## Example

Lima contoh berikut menunjukkan variasi penggunaan string dan *string template* untuk membuat pesan sapaan.

### Code Snippet 1 — Variabel Val

Menyimpan nama menggunakan `val`, lalu memasukkannya ke dalam pesan dengan `$name`.

```kotlin
fun main() {
    val name = "John"
    println("Hello, $name")
}
```

Output:

```text
Hello, John
```

### Code Snippet 2 — Variabel `var`

Menggunakan `var` agar nilai nama dapat diubah sebelum dicetak.

```kotlin
fun main() {
    var name = "Budi"
    name = "Andi"
    println("Hello, $name")
}
```

Output:

```text
Hello, Andi
```

### Code Snippet 3 — Menggabungkan Nama Depan dan Belakang

Memasukkan dua variabel ke dalam satu string template.

```kotlin
fun main() {
    val first = "Siti"
    val last = "Aminah"
    println("Hello, $first $last")
}
```

Output:

```text
Hello, Siti Aminah
```

### Code Snippet 4 — Huruf Kapital

Menggunakan `${...}` karena isi template memanggil fungsi `uppercase()`.

```kotlin
fun main() {
    val name = "andi"
    println("Hello, ${name.uppercase()}")
}
```

Output:

```text
Hello, ANDI
```

### Code Snippet 5 — Nilai Bawaan Jika Nama Kosong

Menggunakan `ifEmpty { ... }` untuk menampilkan `"Guest"` ketika variabel `name` berisi string kosong.

```kotlin
fun main() {
    val name = ""
    println("Hello, ${name.ifEmpty { "Guest" }}")
}
```

Output:

```text
Hello, Guest
```

---

## Security and Privacy

Penggunaan *string template* untuk pesan sapaan sederhana tidak dengan sendirinya menimbulkan risiko keamanan yang berarti. Namun, teks yang berasal dari pengguna atau sumber eksternal tetap perlu ditangani sesuai konteks penggunaannya.

Hal-hal yang perlu diperhatikan:

1. **Jangan menganggap template sebagai sanitasi.** String template hanya menyisipkan nilai ke dalam teks. Fitur ini tidak otomatis membersihkan atau memvalidasi masukan pengguna.
2. **Keamanan database.** Jangan menyusun perintah SQL dengan menggabungkan masukan pengguna ke dalam teks SQL. Gunakan parameterized query atau prepared statement melalui pustaka database.
3. **Keamanan HTML dan web.** Jika teks akan ditampilkan sebagai HTML, lakukan *output encoding* sesuai konteks. String template Kotlin tidak otomatis mencegah XSS.
4. **Privasi.** Hindari mencetak kata sandi, token autentikasi, data pribadi, atau informasi rahasia ke log maupun terminal.

Untuk tantangan sapaan yang hanya menggunakan nama contoh seperti `"John"`, poin-poin tersebut merupakan pertimbangan umum ketika program dikembangkan lebih lanjut, bukan indikasi bahwa contoh tersebut memiliki kerentanan khusus.

---

## Technical Summary

- `String` digunakan untuk menyimpan teks.
- `val` digunakan ketika variabel tidak perlu diberi nilai ulang; `var` digunakan ketika nilainya perlu diubah.
- `$name` menyisipkan nilai variabel ke dalam string.
- `${...}` menyisipkan ekspresi atau pemanggilan fungsi.
- `println()` menampilkan hasil ke keluaran.
- `String` bersifat *immutable*: operasi pengolahan string menghasilkan nilai baru, bukan mengubah string awal.

---

## Specifications

Bagian ini tidak ada, karena dokumentasi membahas fitur bahasa Kotlin, bukan sebuah halaman atau produk dengan spesifikasi perangkat keras maupun layanan tersendiri.

---

## Compatibility

String dan *string template* merupakan fitur dasar bahasa Kotlin dan dapat digunakan pada berbagai target Kotlin. Detail pustaka dan lingkungan eksekusi dapat berbeda menurut target.

| Teknologi/Target | Kompatibilitas | Keterangan |
|---|---|---|
| Kotlin/JVM | Didukung | Kode Kotlin dijalankan pada Java Virtual Machine (JVM). |
| Kotlin/Android | Didukung | Kotlin dapat digunakan untuk mengembangkan aplikasi Android. |
| Kotlin/JS | Didukung | Kotlin dapat dikompilasi ke JavaScript. |
| Kotlin/Native | Didukung | Kotlin dapat dikompilasi menjadi kode native untuk platform yang didukung. |
| Java | Interoperabilitas melalui JVM | Kotlin/JVM dapat bekerja bersama Java, tetapi sintaks *string template* Kotlin bukan sintaks Java. |

---

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com

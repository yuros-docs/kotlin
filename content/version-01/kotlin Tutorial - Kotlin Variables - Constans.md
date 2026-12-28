---
date: 2026-12-24T09:00:00+07:00
title: "Kotlin Constants"
group: "Kotlin Variables"
sorts: 45
terms: "programing"
owner: "Safarah Nadia Shifa"
description: "A complete guide on using compile-time constants in Kotlin with const val."
---

## General
Dalam pengembangan aplikasi dengan Kotlin, kita sering membutuhkan nilai tetap yang tidak boleh diubah sama sekali selama program berjalan, misalnya batas maksimal percobaan login, nilai matematika Pi, atau alamat dasar API. Di sinilah konstanta berperan penting. Berbeda dengan `val` biasa yang nilainya baru dievaluasi saat aplikasi berjalan (*runtime*), kata kunci `const val` memastikan nilai tersebut sudah tertanam sejak proses kompilasi (*compile-time*). Hal ini membuat akses data menjadi sedikit lebih cepat dan menghemat memori saat aplikasi dieksekusi.

## Attribute
- **`const`**: Modifier yang menandakan bahwa suatu properti nilainya sudah pasti diketahui saat kompilasi.
- **`val`**: Deklarasi variabel *read-only* (tidak dapat diisi ulang).
- **Top-level / Object Scope**: Hanya bisa dideklarasikan di luar kelas/fungsi utama, atau di dalam blok `object` dan `companion object`.
- **Primitive & String Only**: Hanya menerima tipe data primitif (`Int`, `Double`, `Float`, `Long`, `Short`, `Byte`, `Char`, `Boolean`) dan `String`.

## Example

Berikut beberapa contoh penerapan konstanta di dalam kode Kotlin sehari-hari.

### code snipet 1
Mendeklarasikan konstanta pada level teratas (*top-level*).
```kotlin
const val APP_NAME = "Belajar Kotlin"
const val APP_VERSION = "1.0.0"

fun main() {
    println("Aplikasi: $APP_NAME v$APP_VERSION")
}
```

### code snipet 2
Menyimpan nilai konstanta matematika atau konfigurasi angka.
```kotlin
const val PI = 3.14159
const val MAX_RETRY = 3

fun main() {
    val jariJari = 7.0
    val luas = PI * jariJari * jariJari
    println("Luas lingkaran: $luas (maks percobaan: $MAX_RETRY)")
}
```

### code snipet 3
Meletakkan konstanta di dalam `companion object` sebuah kelas.
```kotlin
class KoneksiDatabase {
    companion object {
        const val HOST = "localhost"
        const val PORT = 5432
    }
}

fun main() {
    println("Terhubung ke ${KoneksiDatabase.HOST}:${KoneksiDatabase.PORT}")
}
```

### code snipet 4
Mengelompokkan konstanta konfigurasi dalam satu `object` tunggal (*singleton*).
```kotlin
object ApiConfig {
    const val BASE_URL = "https://api.contoh.com/v1"
    const val TIMEOUT_MS = 5000L
}

fun main() {
    println("Endpoint: ${ApiConfig.BASE_URL}")
}
```

### code snipet 5
Perbandingan antara `const val` (valid) dan hasil fungsi yang tidak bisa dijadikan `const val`.
```kotlin
const val VALID_MSG = "Halo!"
// const val INVALID_MSG = ambilPesan() // Akan error saat kompilasi

val runtimeMsg = ambilPesan() // Solusi: pakai val biasa

fun ambilPesan(): String = "Data dari runtime"

fun main() {
    println("$VALID_MSG - $runtimeMsg")
}
```

## Security and Privacy
Sangat disarankan untuk **tidak** menyimpan data sensitif seperti *API Key*, kata sandi database, atau token rahasia di dalam `const val`. Karena nilainya langsung ditanam (*inlined*) ke dalam *bytecode* saat kompilasi, siapa pun yang melakukan *decompile* pada file `.jar` atau `.apk` dapat membaca nilai konstanta tersebut dengan sangat mudah.

## Technical Summary
Konstanta `const val` di Kotlin diperlakukan sebagai nilai konstan waktu kompilasi yang secara otomatis di-*inline* oleh kompiler ke setiap titik pemanggilannya. Ini menghilangkan kebutuhan untuk mengakses getter tambahan saat runtime.

## Spesifications
- **Paradigma**: Berorientasi Objek & Fungsional (Kotlin).
- **Konvensi Penamaan**: `UPPER_SNAKE_CASE`.
- **Evaluasi Nilai**: *Compile-time* (Statis).
- **Tipe yang Didukung**: `Byte`, `Short`, `Int`, `Long`, `Float`, `Double`, `Char`, `Boolean`, dan `String`.

## Compability

| Teknologi / Target | Dukungan | Catatan |
| :--- | :--- | :--- |
| Kotlin/JVM | Penuh | Diterjemahkan menjadi `public static final` di Java |
| Kotlin/JS | Penuh | Didukung sejak versi awal Kotlin |
| Kotlin/Native | Penuh | Dievaluasi pada tahap kompilasi biner |
| Interoperabilitas Java | Penuh | Dapat diakses langsung tanpa memanggil getter |

## Reference
- W3Schools. (2026). *Kotlin Variables*. Diakses dari https://www.w3schools.com/kotlin/kotlin_variables.php
- JetBrains. (2026). *Properties: Compile-time constants - Kotlin Documentation*. Diakses dari https://kotlinlang.org/docs/properties.html#compile-time-constants

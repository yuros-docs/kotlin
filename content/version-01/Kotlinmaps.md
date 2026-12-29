---
date: 2026-12-29T09:00:00+07:00
title: "Kotlin Maps"
group: "Kotlin Collections"
sorts: 57
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan Map pada Kotlin beserta contoh kode dan outputnya"
---

## General

**Map** adalah koleksi yang menyimpan data berpasangan, yaitu **key** (kunci) dan **value** (nilai). Berbeda dengan *list* yang datanya diambil berdasarkan nomor urut (indeks), data pada map dicari melalui kuncinya.

Contohnya di perpustakaan: kode buku menjadi *key* dan judul buku menjadi *value*. Untuk mengetahui judul sebuah buku, kita cukup menyebutkan kodenya. Setiap *key* harus unik, sedangkan *value* boleh sama.

## Attribute

| Atribut / Fungsi | Kegunaan | Berlaku pada |
|---|---|---|
| `mapOf()` | Membuat map yang hanya bisa dibaca | Map |
| `mutableMapOf()` | Membuat map yang isinya bisa diubah | MutableMap |
| `key to value` | Membentuk satu pasangan data | Keduanya |
| `map[key]` | Mengambil nilai berdasarkan kunci | Keduanya |
| `?:` (operator Elvis) | Memberi nilai pengganti jika hasilnya `null` | Keduanya |
| `map[key] = value` | Menambah atau mengubah data | MutableMap |
| `remove(key)` | Menghapus data berdasarkan kunci | MutableMap |
| `keys` | Mengambil semua kunci | Keduanya |
| `values` | Mengambil semua nilai | Keduanya |
| `size` | Menghitung jumlah pasangan data | Keduanya |
| `containsKey(key)` | Memeriksa apakah kunci tersedia | Keduanya |

## Example

Semua contoh berikut telah dikompilasi dan dijalankan dengan Kotlin 2.2.20 (JDK 21).

###  code snipet 1: Membuat Map

Map dibuat dengan `mapOf()`. Kata `to` menghubungkan kunci dengan nilainya.

```kotlin
fun main() {
    val buku = mapOf("B001" to "Katalogisasi", "B002" to "Klasifikasi", "B003" to "Preservasi")
    println(buku)
}
```

Output:

```text
{B001=Katalogisasi, B002=Klasifikasi, B003=Preservasi}
```

###  code snipet 2: Mengakses Nilai

Nilai diambil dengan menulis kuncinya di dalam kurung siku. Jika kunci tidak ada, hasilnya `null`. Operator `?:` dapat dipakai untuk menggantinya dengan nilai bawaan.

```kotlin
fun main() {
    val stok = mapOf("Katalogisasi" to 4, "Klasifikasi" to 2)
    println(stok["Katalogisasi"])
    println(stok["Preservasi"])
    println(stok["Klasifikasi"] ?: 0)
    println(stok["Preservasi"] ?: 0)
}
```

Output:

```text
4
null
2
0
```

###  code snipet 3: Menambah, Mengubah, dan Menghapus Data

Isi map hanya dapat diubah jika dibuat dengan `mutableMapOf()`. Penulisan `map[key] = value` akan menambah data jika kuncinya baru, atau mengganti nilai jika kuncinya sudah ada. Fungsi `remove()` menghapus pasangan data.

```kotlin
fun main() {
    val stok = mutableMapOf("Katalogisasi" to 4, "Klasifikasi" to 2)
    stok["Preservasi"] = 5      // tambah pasangan baru
    stok["Katalogisasi"] = 3    // ubah nilai
    println(stok)
    stok.remove("Klasifikasi")  // hapus pasangan
    println(stok)
}
```

Output:

```text
{Katalogisasi=3, Klasifikasi=2, Preservasi=5}
{Katalogisasi=3, Preservasi=5}
```

###  code snipet 4: Keys, Values, Size, dan Pengecekan Kunci

`keys` menampilkan semua kunci, `values` menampilkan semua nilai, dan `size` menunjukkan jumlah pasangan. `containsKey()` menghasilkan `true` jika kunci ditemukan dan `false` jika tidak.

```kotlin
fun main() {
    val buku = mapOf("B001" to "Katalogisasi", "B002" to "Klasifikasi", "B003" to "Preservasi")
    println(buku.keys)
    println(buku.values)
    println(buku.size)
    println(buku.containsKey("B002"))
    println(buku.containsKey("B009"))
}
```

Output:

```text
[B001, B002, B003]
[Katalogisasi, Klasifikasi, Preservasi]
3
true
false
```

###  code snipet 5: Perulangan pada Map

Perulangan `for` dapat mengambil kunci dan nilai sekaligus dengan menulis dua nama variabel di dalam tanda kurung. Nama variabelnya bebas.

```kotlin
fun main() {
    val buku = mapOf("B001" to "Katalogisasi", "B002" to "Klasifikasi", "B003" to "Preservasi")
    for ((kode, judul) in buku) {
        println("$kode: $judul")
    }
}
```

Output:

```text
B001: Katalogisasi
B002: Klasifikasi
B003: Preservasi
```

## Security and Privacy

- **Data pribadi:** jangan mencetak seluruh isi map ke log jika berisi data sensitif, misalnya data anggota perpustakaan.
- **Read-only bukan berarti kebal perubahan:** tipe `Map` tidak menyediakan fungsi ubah, tetapi isinya tetap bisa berubah jika objek yang sama juga dipegang sebagai `MutableMap`. Gunakan salinan (`toMap()`) bila perlu.
- **Nilai `null`:** hindari operator `!!` saat mengambil data. Gunakan `?:` atau `containsKey()` agar program tidak berhenti karena error.
- **Akses bersamaan:** map bawaan tidak dijamin aman jika diubah oleh beberapa *thread* sekaligus.

## Technical Summary

- Kunci bersifat unik. Jika kunci yang sama diisi lagi, nilai lama akan diganti.
- Keunikan kunci umumnya ditentukan dengan fungsi `equals()`.
- `mutableMapOf()` mempertahankan urutan data sesuai urutan dimasukkan (`LinkedHashMap`).
- Pada implementasi berbasis *hash*, pencarian, penambahan, dan penghapusan rata-rata berkecepatan O(1).
- Mengambil nilai dengan `map[key]` menghasilkan tipe *nullable*, misalnya `Int?`.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | Kotlin |
| Paket | `kotlin.collections` |
| Antarmuka | `Map<K, out V>` dan `MutableMap<K, V>` |
| Tersedia sejak | Kotlin 1.0 |
| Diuji dengan | Kotlin 2.2.20, JDK 21 |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Kotlin/JVM | Ya | Berjalan di atas koleksi Java |
| Java | Ya | Map Kotlin dapat digunakan dari kode Java. Sifat read-only tidak dijaga oleh Java |
| Android | Ya | Dapat dipakai langsung pada aplikasi Android berbahasa Kotlin |
| Kotlin/JS | Ya | Bagian dari pustaka standar |
| Kotlin/Native | Ya | Bagian dari pustaka standar |
| Kotlin/Wasm | Ya | Bagian dari pustaka standar |

## Reference

- JetBrains. (n.d.). *Map*. Kotlin standard library. https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-map/
- JetBrains. (n.d.). *Map-specific operations*. Kotlin documentation. https://kotlinlang.org/docs/map-operations.html
- W3Schools. (n.d.). *Kotlin maps*. https://www.w3schools.com/kotlin/kotlin_maps.php

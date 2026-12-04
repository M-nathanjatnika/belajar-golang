# BAB-III: Tipe Data Dasar Golang

## 1. Pengertian Tipe Data

Tipe data adalah jenis data yang digunakan untuk menentukan nilai yang dapat disimpan dalam sebuah variabel. Dalam Golang, terdapat beberapa tipe data dasar yang sering digunakan.

## 2. Jenis-Jenis Tipe Data

### A. Integer (int)
Integer digunakan untuk menyimpan bilangan bulat, baik positif maupun negatif.

Contoh: `10`, `20`, `100`, `-5`.

### B. Float
Float digunakan untuk menyimpan bilangan desimal.

Jenis float:
- `float32`
- `float64`

Contoh: `175.5`, `160.25`, `3.14`.

### C. String
String digunakan untuk menyimpan data berupa teks atau tulisan.

Contoh: `"Nathan"`, `"Golang"`, `"Belajar Pemrograman"`.

### D. Boolean (bool)
Boolean digunakan untuk menyimpan dua nilai, yaitu:
- `true` = Benar
- `false` = Salah

## 3. Contoh Program Tipe Data Dasar

```go
package main

import "fmt"

func main() {
    var nama string = "Nathan"
    var umur int = 18
    var tinggi float32 = 175.5
    var statusSiswa bool = true

    fmt.Println("Nama:", nama)
    fmt.Println("Umur:", umur)
    fmt.Println("Tinggi:", tinggi)
    fmt.Println("Status Siswa:", statusSiswa)
}
```

### Hasil Output

```text
Nama: Nathan
Umur: 18
Tinggi: 175.5
Status Siswa: true
```

## 4. Deklarasi Tanpa Menentukan Tipe Data

Golang dapat menentukan tipe data secara otomatis berdasarkan nilai yang diberikan. Cara ini disebut Short Declaration.

Contoh:

```go
nama := "Nathan"
umur := 18
lulus := true
```

## 5. Zero Value

Zero Value adalah nilai bawaan yang diberikan oleh Golang ketika variabel dibuat tanpa nilai awal.

| Tipe Data | Zero Value |
|---|---|
| int | 0 |
| float | 0.0 |
| bool | false |
| string | "" (kosong) |

## 6. Konversi Tipe Data

Konversi tipe data adalah proses mengubah suatu tipe data ke tipe data lainnya secara eksplisit.

Contoh:

```go
var angka int = 10
var hasil float64 = float64(angka)
```

## 7. Kesimpulan

Pada BAB-III ini, saya mempelajari tipe data dasar dalam bahasa pemrograman Golang, seperti Integer, Float, String, dan Boolean. Saya juga mempelajari Short Declaration, Zero Value, serta Konversi Tipe Data.

Dengan memahami tipe data dasar, saya dapat mengetahui cara menyimpan berbagai jenis nilai dalam sebuah program Golang.
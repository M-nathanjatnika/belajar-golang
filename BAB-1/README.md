# BAB I – Pengenalan Golang

## 1. Pengertian Golang

Golang atau Go adalah bahasa pemrograman yang dikembangkan oleh Google. Golang dirancang agar memiliki performa yang cepat, sintaks yang sederhana, serta mudah dipelajari oleh programmer pemula maupun profesional.

Golang banyak digunakan untuk membangun aplikasi backend, web server, API, dan berbagai sistem lainnya.

## 2. Tujuan Pembelajaran

Pada BAB I ini, tujuan pembelajaran yang ingin dicapai adalah:

- Mengenal bahasa pemrograman Golang.
- Memahami fungsi dan kegunaan Golang.
- Mengetahui cara menginstal Golang.
- Memahami cara menjalankan program Golang.
- Membuat program sederhana menggunakan Golang.

## 3. Persiapan Belajar Golang

Sebelum mulai membuat program, terdapat beberapa aplikasi yang perlu disiapkan:

1. **Golang** – Bahasa pemrograman yang digunakan.
2. **Visual Studio Code** – Editor untuk menulis kode program.
3. **Terminal** – Digunakan untuk menjalankan perintah Golang.

## 4. Memeriksa Instalasi Golang

Untuk memastikan Golang sudah berhasil diinstal, buka terminal dan ketik perintah berikut:

```bash
go version
```

Jika instalasi berhasil, terminal akan menampilkan versi Golang yang terpasang.

## 5. Program Hello World

Program pertama yang dibuat adalah program sederhana untuk menampilkan tulisan Hello World.

Contoh kode program:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello World")
}
```

### Penjelasan Kode

- `package main` digunakan untuk menentukan bahwa program merupakan aplikasi yang dapat dijalankan.
- `import "fmt"` digunakan untuk mengimpor package fmt.
- `func main()` merupakan fungsi utama yang pertama kali dijalankan.
- `fmt.Println()` digunakan untuk menampilkan teks ke terminal.

## 6. Menjalankan Program

Untuk menjalankan program Golang, gunakan perintah berikut pada terminal:

```bash
go run main.go
```

Hasil output:

```text
Hello World
```

## 7. Kesimpulan

Pada BAB I ini, saya telah mempelajari pengenalan dasar bahasa pemrograman Golang, memahami fungsi Golang, memeriksa instalasi Golang, serta membuat program sederhana Hello World.

Melalui pembelajaran ini, saya mulai memahami struktur dasar program Golang dan cara menjalankannya menggunakan Visual Studio Code.

## 8. Dokumentasi Pembelajaran

Berikut merupakan dokumentasi kegiatan praktik dan hasil pembelajaran pada BAB I.

- Screenshot instalasi dan pengecekan versi Golang.
- Screenshot kode program Hello World.
- Screenshot hasil output program Hello World.

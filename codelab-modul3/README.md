



## DocumentationPractice

## Deskripsi Proyek

Proyek **DocumentationPractice** dibuat sebagai latihan dalam **Codelab Modul 2** untuk memahami cara membuat dokumentasi program menggunakan **JavaDoc** pada proyek berbasis **Maven** di **IntelliJ IDEA**.
Melalui proyek ini, mahasiswa diharapkan mampu menambahkan komentar JavaDoc pada class dan method, lalu menghasilkan dokumentasi otomatis dalam bentuk file HTML.

---

## Panduan Penggunaan Proyek

### Menjalankan Program

1. Buka proyek **DocumentationPractice** di **IntelliJ IDEA**.
2. Jalankan file:

   ```
   src/main/java/com/bayhaqy/App.java
   ```
3. Program akan menampilkan hasil sebagai berikut:

   ```
   Halo! Ini proyek DocumentationPractice (Codelab Modul 2).
   Perulangan ke-1
   Perulangan ke-2
   Perulangan ke-3
   Perulangan ke-4
   Perulangan ke-5
   Program selesai dijalankan dengan sukses!
   ```

---

### Melihat Dokumentasi JavaDoc

1. Buka menu di IntelliJ:
   **Tools → Generate JavaDoc...**
2. Setelah proses selesai, buka file hasil generate pada folder:

   ```
   DocumentationPractice/javadoc/index.html
   ```
3. File tersebut akan menampilkan halaman dokumentasi otomatis berisi deskripsi class `App` dan method `main()`.

---

## Struktur Proyek

```
DocumentationPractice/
├── pom.xml
├── README.md
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── bayhaqy/
│                   └── App.java
└── javadoc/
    └── index.html
```

---

## Informasi Pembuat

| Keterangan             | Detail              |
| ---------------------- |---------------------|
| **Nama**               | Bayhaqy             |
| **NIM**                | *(202410370110502)* |


---

## Kesimpulan

Proyek **DocumentationPractice** menunjukkan bahwa dokumentasi program menggunakan **JavaDoc** membantu pengembang memahami struktur kode secara lebih jelas.
Dengan dukungan **Maven** dan **IntelliJ IDEA**, pembuatan serta pembacaan dokumentasi menjadi lebih mudah, terorganisir, dan profesional.

---



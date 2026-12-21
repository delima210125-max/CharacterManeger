# Character Manager

## TP3 - AP3 | Sprint #1

### Build, Extend & Analyze Class Skeleton

**Nama:** Putri Delimayanti Sumbayak  
**NIM:** 253303621223  
**Program Studi:** Sistem Informasi  
**Universitas:** Universitas Prima Indonesia (UNPRI)

---

## 1. Deskripsi Project

Character Manager merupakan aplikasi sederhana berbasis bahasa pemrograman Java yang digunakan untuk membuat, mengelola, dan menampilkan data karakter dalam sebuah permainan.

Project ini dibuat sebagai bagian dari tugas TP3 AP3 Sprint #1 dengan tujuan memahami konsep dasar Object-Oriented Programming (OOP), seperti class, object, constructor, attribute, method, encapsulation, dan enum.

## 2. Struktur Project

```text
CharacterManeger/
├── out/
├── screenshot/
│   └── Screenshot_AP3_Sprint1.png
├── src/
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               ├── Main.java
│               └── model/
│                   ├── Character.java
│                   └── CharacterType.java
└── README.md
```

## 3. Fitur Program

- Membuat object karakter menggunakan constructor.
- Menyimpan data karakter seperti ID, nama, jenis karakter, level, HP, attack power, dan mana.
- Menggunakan enum untuk menentukan jenis karakter.
- Menggunakan getter dan setter untuk mengakses serta mengubah data.
- Melakukan validasi nama, jenis karakter, dan level.
- Memeriksa kondisi karakter menggunakan method `isAlive()`.
- Menampilkan informasi karakter menggunakan method `toString()`.
- Membandingkan karakter menggunakan method `equals()`.

## 4. Jenis Karakter

Jenis karakter yang tersedia pada enum `CharacterType` adalah:

- WARRIOR
- MAGE
- ARCHER
- HEALER

## 5. Penerapan Konsep OOP

### A. Class dan Object

Class `Character` digunakan sebagai rancangan untuk membuat object karakter. Setiap object mempunyai data seperti nama, jenis karakter, level, HP, attack power, dan mana.

### B. Constructor

Class Character memiliki dua constructor. Constructor pertama menerima nama, jenis karakter, dan level. Constructor kedua menerima ID, nama, jenis karakter, level, HP, dan attack power.

### C. Encapsulation

Atribut pada class Character menggunakan access modifier `private` agar tidak dapat diakses secara langsung dari luar class. Akses data dilakukan melalui getter dan setter.

### D. Validasi Data

Program memiliki validasi untuk memastikan nama tidak kosong, jenis karakter tidak bernilai null, dan level berada pada rentang 1 sampai 99. Khusus karakter MAGE, level maksimal adalah 60.

### E. Method

Beberapa method yang digunakan adalah:

- `isAlive()` untuk memeriksa apakah karakter masih hidup berdasarkan nilai HP.
- `toString()` untuk menampilkan informasi karakter.
- `equals()` untuk membandingkan karakter berdasarkan nama tanpa membedakan huruf besar dan kecil.

### F. Enum

Enum `CharacterType` digunakan untuk membatasi pilihan jenis karakter agar data lebih terstruktur dan konsisten.

## 6. Teknologi yang Digunakan

- Java JDK 21
- Visual Studio Code
- Git
- GitHub

## 7. Screenshot Hasil Program

![Screenshot AP3 Sprint 1](screenshot/Screenshot_AP3_Sprint1.png)

---

## 8. Tujuan Pembelajaran

1. Memahami konsep dasar Object-Oriented Programming.
2. Membuat class dan object menggunakan Java.
3. Memahami penggunaan constructor, attribute, dan method.
4. Menerapkan encapsulation menggunakan private, getter, dan setter.
5. Memahami penggunaan enum.
6. Mengorganisasikan source code menggunakan package.
7. Mempelajari validasi data dalam sebuah class.
8. Mengembangkan kemampuan pemrograman Java.

---

## 9. Google Docs - Analisis Tugas

Dokumen analisis lengkap Character Manager Sprint #1 dapat dilihat melalui tautan berikut:

[Analisis AP3 Sprint #1 - Putri Delimayanti](https://docs.google.com/document/d/1sMcuGFXTfInupO2VkzyzNcitwLG_WbOjvqvMDk-RiYw/edit?usp=sharing)

---

**Universitas Prima Indonesia (UNPRI)**  
**Program Studi Sistem Informasi**  
**TP3 – AP3 Character Manager Sprint #1**
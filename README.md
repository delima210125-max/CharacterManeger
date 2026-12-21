# CHARACTER MANAGER – TP8

## Sprint #3: MainWindow, Data Dinamis & Analisis MVC

### 1. Deskripsi Project

Character Manager merupakan aplikasi berbasis Java yang dikembangkan menggunakan Java Swing. Aplikasi ini digunakan untuk menampilkan daftar karakter secara dinamis melalui Graphical User Interface (GUI).

Pada TP8, aplikasi dikembangkan dengan menerapkan konsep Event-Driven Programming dan prinsip MVC (Model-View-Controller).

### 2. Screenshot Aplikasi

**A. Sebelum Penambahan Karakter (3 Karakter)**

![Screenshot Sebelum - 3 Karakter](screenshot/Screenshot_AP10_Sebelum.png)

**B. Sesudah Penambahan Karakter (5 Karakter)**

![Screenshot Sesudah - 5 Karakter](screenshot/Screenshot_AP10_Sesudah.png)

Hasil terbaru menampilkan lima karakter dengan rata-rata level sebesar 5.0.

### 3. Alur Data dan Penerapan MVC

**A. Model**

Bagian Model terdapat pada package `model`, yang terdiri dari `Character.java`, `CharacterType.java`, dan `CharacterManager.java`. Bagian ini bertanggung jawab menyimpan, mengelola, dan memproses data karakter, termasuk menghitung rata-rata level.

**B. View**

Bagian View terdapat pada package `view`, yaitu `MainWindow.java`. Class ini menggunakan Java Swing untuk menampilkan daftar karakter dan rata-rata level melalui komponen JLabel.

**C. Penghubung Alur Program**

File `Main.java` menjadi titik awal sekaligus pengatur alur program. File ini membuat objek CharacterManager, menambahkan data karakter, kemudian mengirimkan daftar karakter dan hasil perhitungan rata-rata ke MainWindow.

Pada implementasi ini belum terdapat class Controller terpisah. Main.java mengatur alur antara Model dan View.

### 4. Karakter Baru

| Nama Karakter | Tipe | Level | Alasan Pemilihan |
|---|---|---:|---|
| Srikandi | ARCHER | 6 | Karakter pemanah dengan kemampuan menyerang dari jarak jauh. |
| Bima | WARRIOR | 7 | Karakter petarung dengan kekuatan dan kemampuan bertahan. |

### 5. Statistik Rata-rata Level

Program menggunakan method `getAverageLevel()` pada class CharacterManager untuk menghitung rata-rata level seluruh karakter.

Perhitungan:

(5 + 3 + 4 + 6 + 7) / 5 = 5.0

Hasil ditampilkan pada MainWindow melalui label **Rata-rata Level: 5.0**.

### 6. Analisis GUI dan MVC

Dokumen analisis lengkap TP8 dapat dibaca melalui Google Docs berikut:

[Analisis TP8 - GUI dan MVC](https://docs.google.com/document/d/1C5xtZOWdQmej3NW3K-TW6Vq1Yfk8pEGkuPadXgzA4cA/edit?usp=sharing)

### 7. Kesimpulan

Melalui TP8, aplikasi Character Manager berhasil dikembangkan menggunakan Java Swing. Aplikasi dapat menampilkan lima karakter secara dinamis dan menghitung rata-rata level secara otomatis.

Praktik ini memberikan pemahaman mengenai GUI, Event-Driven Programming, penggunaan SwingUtilities.invokeLater(), serta pemisahan tanggung jawab Model dan View dalam penerapan prinsip MVC.
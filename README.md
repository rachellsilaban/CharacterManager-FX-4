# Character Manager FX v0.7 — Kelompok 04

**Character Manager** merupakan aplikasi pengelolaan data karakter yang dikembangkan dari versi sebelumnya berbasis Java Swing (v0.6) menjadi aplikasi berbasis **JavaFX dan FXML (v0.7)** dengan menerapkan pola arsitektur **Model-View-Controller (MVC)**.

Pengembangan aplikasi ini bertujuan untuk menerapkan konsep pemrograman Java, pengembangan antarmuka grafis, pengelolaan data, serta kolaborasi pengembangan perangkat lunak menggunakan Git dan GitHub.

Proyek ini dikembangkan untuk memenuhi tugas mata kuliah **Java Visual (SIH-6406)**, Program Studi Sistem Informasi, Universitas Prima Indonesia (UNPRI).

---

## Anggota Kelompok dan Pembagian Peran

| Nama | NIM | Peran | Username GitHub | Branch |
|---|---|---|---|---|
| Rachel Silaban | 253303621203 | Model Manager | [@rachellsilaban](https://github.com/rachellsilaban) | `feature/model` |
| Putri Sumbayak | 253303621223 | View Manager | [@delima210125-max](https://github.com/delima210125-max) | `feature/view` |
| Sola Surbakti | 253303621205 | Controller Manager | [@solavide05](https://github.com/solavide05) | `feature/controller` |

---

## Teknologi yang Digunakan

| Teknologi | Keterangan |
|---|---|
| Java 17 | Kompatibilitas kompilasi program |
| JavaFX 21 | Pengembangan antarmuka grafis |
| FXML | Pendefinisian struktur tampilan aplikasi |
| Maven | Pengelolaan dependensi dan proses build |
| Visual Studio Code | Lingkungan pengembangan |
| Git | Pengelolaan versi kode |
| GitHub | Penyimpanan repository dan kolaborasi tim |

---

## Fitur Aplikasi

Aplikasi Character Manager FX v0.7 memiliki beberapa fitur utama:

1. Menambahkan karakter baru.
2. Memilih tipe karakter, yaitu WARRIOR, MAGE, ARCHER, dan HEALER.
3. Mengatur level karakter dalam rentang 1–99.
4. Melakukan validasi input karakter.
5. Mencegah penambahan nama karakter duplikat.
6. Menampilkan daftar karakter dalam bentuk kartu.
7. Menampilkan jumlah karakter yang tersimpan.
8. Menghitung rata-rata level karakter.
9. Mengosongkan kembali formulir melalui tombol Reset.
10. Menampilkan pesan informasi dan validasi kepada pengguna.

---

## Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan perangkat telah memiliki:

1. JDK 17 atau versi lebih baru yang kompatibel.
2. Apache Maven.
3. Koneksi internet ketika Maven perlu mengunduh dependensi.
4. Sistem operasi yang mendukung JavaFX.

---

## Cara Menjalankan Aplikasi

### 1. Clone Repository

Buka terminal atau Git Bash, kemudian jalankan perintah:

```bash
git clone https://github.com/rachellsilaban/CharacterManager-FX-04.git
```

### 2. Masuk ke Direktori Proyek

```bash
cd CharacterManager-FX-04
```

### 3. Kompilasi Proyek

Jalankan perintah:

```bash
mvn clean compile
```

Perintah tersebut digunakan untuk membersihkan hasil build sebelumnya dan mengompilasi seluruh source code proyek.

### 4. Menjalankan Aplikasi

Jalankan perintah:

```bash
mvn javafx:run
```

Jika proses berhasil, jendela aplikasi Character Manager FX v0.7 akan ditampilkan.

---

## Struktur Proyek

Struktur direktori utama proyek adalah sebagai berikut:

```text
CharacterManager-FX-04/
│
├── .github/
│   └── pull_request_template.md
│
├── docs/
│   ├── 01-kosong.png
│   ├── 02-data.png
│   ├── 03-error.png
│   └── 04-scene-builder.png
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/unpri/charactermanager/
│       │       ├── CharacterManagerApp.java
│       │       ├── ModelCheck.java
│       │       │
│       │       ├── model/
│       │       │   ├── Character.java
│       │       │   ├── CharacterType.java
│       │       │   └── CharacterManager.java
│       │       │
│       │       └── view/
│       │           └── CharacterController.java
│       │
│       └── resources/
│           └── com/unpri/charactermanager/view/
│               └── CharacterView.fxml
│
├── .gitignore
├── CONTRACT.md
├── pom.xml
└── README.md
```

---

## Penerapan Arsitektur Model-View-Controller (MVC)

Proyek Character Manager FX v0.7 menerapkan arsitektur MVC yang membagi aplikasi menjadi beberapa bagian berdasarkan tanggung jawab masing-masing.

| Lapisan | Class/File | Tanggung Jawab |
|---|---|---|
| Model | `Character.java` | Merepresentasikan data karakter dan melakukan validasi atribut |
| Model | `CharacterType.java` | Mendefinisikan pilihan tipe karakter |
| Model | `CharacterManager.java` | Mengelola koleksi karakter dan perhitungan statistik |
| View | `CharacterView.fxml` | Mendefinisikan antarmuka aplikasi |
| Controller | `CharacterController.java` | Menghubungkan interaksi pengguna dengan Model dan memperbarui tampilan |
| Application | `CharacterManagerApp.java` | Menjalankan aplikasi JavaFX dan memuat FXML |

### 1. Model

Model bertanggung jawab terhadap pengelolaan data dan aturan bisnis aplikasi.

Bagian Model terdiri dari:

- `Character.java`: menyimpan informasi karakter seperti nama, tipe, dan level.
- `CharacterType.java`: menyediakan pilihan tipe karakter WARRIOR, MAGE, ARCHER, dan HEALER.
- `CharacterManager.java`: mengelola penambahan karakter, pemeriksaan nama duplikat, pengambilan data, jumlah karakter, dan rata-rata level.

Model dirancang agar tidak bergantung pada JavaFX maupun Java Swing.

### 2. View

View bertanggung jawab terhadap tampilan antarmuka aplikasi.

Bagian View menggunakan file `CharacterView.fxml` untuk mendefinisikan komponen seperti:

- Judul dan subjudul aplikasi.
- Formulir input nama karakter.
- Pilihan tipe karakter.
- Input level karakter.
- Tombol Simpan dan Reset.
- Area daftar kartu karakter.
- Informasi jumlah karakter dan rata-rata level.
- Pesan informasi dan status aplikasi.

### 3. Controller

Controller bertanggung jawab menghubungkan View dengan Model.

Bagian Controller menggunakan `CharacterController.java` untuk menangani:

- Inisialisasi komponen tampilan.
- Pengambilan input pengguna.
- Proses penyimpanan karakter.
- Validasi input.
- Penanganan nama karakter duplikat.
- Pengosongan formulir.
- Pembaruan daftar karakter dan statistik.

### 4. Application

`CharacterManagerApp.java` merupakan class utama yang digunakan untuk menjalankan aplikasi JavaFX.

Class ini bertanggung jawab memuat file FXML, menghubungkan Controller dengan Model, serta menampilkan aplikasi melalui Stage dan Scene.

### Alur Proses Tombol Simpan

Berikut gambaran alur proses ketika pengguna menambahkan karakter:

```text
Pengguna mengisi formulir
          |
          v
Pengguna menekan tombol Simpan
          |
          v
Controller.handleSave()
          |
          v
Mengambil dan memvalidasi input
          |
          v
Membuat objek Character
          |
          v
CharacterManager.addCharacter()
          |
          v
Controller.refreshList()
          |
          v
View memperbarui daftar karakter
dan statistik aplikasi
```

---

## Pengujian Aplikasi

Pengujian dilakukan untuk memastikan setiap komponen dan fitur aplikasi berjalan sesuai dengan kebutuhan yang telah ditentukan.

### A. Pengujian Model

Pengujian Model dilakukan menggunakan file `ModelCheck.java`.

Pengujian ini bertujuan memastikan fungsi dan aturan bisnis pada bagian Model berjalan dengan benar tanpa bergantung pada JavaFX maupun Java Swing.

Perintah pengujian manual melalui Git Bash:

```bash
mkdir -p out

javac -d out src/main/java/com/unpri/charactermanager/model/*.java src/main/java/com/unpri/charactermanager/ModelCheck.java

java -cp out com.unpri.charactermanager.ModelCheck
```

**Hasil Pengujian Model:**

| Keterangan | Hasil |
|---|---:|
| Jumlah pengujian | 8 |
| Pengujian berhasil | 8 |
| Pengujian gagal | 0 |
| Status | LULUS |

### B. Pengujian Kompilasi

Pengujian kompilasi dilakukan menggunakan Maven dengan perintah:

```bash
mvn clean compile
```

**Hasil:** `BUILD SUCCESS`.

Hasil tersebut menunjukkan bahwa source code berhasil dikompilasi tanpa kesalahan kompilasi.

### C. Tabel Pengujian Fungsional Aplikasi

Pengujian fungsional dilakukan dengan mencoba fitur aplikasi secara langsung melalui antarmuka JavaFX. Berdasarkan hasil pengujian, seluruh fitur berjalan sesuai dengan hasil yang diharapkan.

| No. | Skenario Pengujian | Hasil yang Diharapkan | Hasil Aktual |
|---|---|---|---|
| 1 | Menambahkan karakter dengan data valid | Karakter berhasil ditambahkan ke daftar | Berhasil |
| 2 | Mengisi nama karakter kosong | Muncul pesan validasi | Berhasil |
| 3 | Tidak memilih tipe karakter | Input ditolak dan muncul pesan validasi | Berhasil |
| 4 | Memasukkan level di bawah 1 | Input ditolak | Berhasil |
| 5 | Memasukkan level di atas 99 | Input ditolak | Berhasil |
| 6 | Menambahkan nama karakter duplikat | Karakter duplikat tidak ditambahkan | Berhasil |
| 7 | Menekan tombol Reset | Formulir kembali ke kondisi awal | Berhasil |
| 8 | Menambahkan beberapa karakter | Daftar karakter diperbarui | Berhasil |
| 9 | Memeriksa jumlah karakter | Jumlah karakter ditampilkan dengan benar | Berhasil |
| 10 | Memeriksa rata-rata level | Rata-rata level ditampilkan dengan benar | Berhasil |

**Kesimpulan Pengujian:**

Berdasarkan 10 skenario pengujian fungsional yang telah dilakukan, seluruh pengujian memperoleh hasil **Berhasil**. Hal ini menunjukkan bahwa fitur utama aplikasi Character Manager JavaFX v0.7 telah berjalan sesuai dengan kebutuhan dan hasil yang diharapkan.

### D. Pengujian Independensi Model

Salah satu ketentuan dalam penerapan MVC adalah Model tidak bergantung pada komponen antarmuka seperti JavaFX maupun Java Swing.

Pemeriksaan dilakukan melalui Git Bash menggunakan perintah:

```bash
grep -rnE "javafx|javax.swing" src/main/java/com/unpri/charactermanager/model
```

**Hasil yang diharapkan:** tidak terdapat keluaran yang menunjukkan ketergantungan Model terhadap JavaFX maupun Java Swing.

Pengujian ini dilakukan untuk memastikan bahwa pengelolaan data dan aturan bisnis tetap terpisah dari antarmuka aplikasi.

### E. Kesimpulan Pengujian

Pengujian dilakukan pada bagian Model, proses kompilasi, dan fitur fungsional aplikasi. Pengujian Model mencakup delapan skenario dan pengujian kompilasi dilakukan menggunakan Maven.

Hasil pengujian fungsional dicatat berdasarkan percobaan langsung terhadap setiap fitur aplikasi. Dengan demikian, hasil akhir pengujian dapat digunakan untuk mengevaluasi kesesuaian implementasi dengan kebutuhan aplikasi Character Manager FX v0.7.

---

## Screenshot Aplikasi

Bagian ini digunakan untuk menampilkan dokumentasi visual aplikasi setelah proses implementasi dan pengujian.

Screenshot yang ditambahkan ke dalam folder `docs/`:

| Nama File | Keterangan |
|---|---|
| `docs/01-kosong.png` | Tampilan awal aplikasi tanpa karakter |
| `docs/02-data.png` | Tampilan aplikasi setelah karakter ditambahkan |
| `docs/03-error.png` | Tampilan pesan validasi input |
| `docs/04-scene-builder.png` | Tampilan desain FXML di Scene Builder |

### Tampilan Awal Aplikasi

![Tampilan awal aplikasi](docs/01-kosong.png)

### Tampilan Setelah Data Ditambahkan

![Tampilan aplikasi dengan data karakter](docs/02-data.png)

### Tampilan Validasi Input

![Tampilan pesan validasi](docs/03-error.png)

### Desain FXML Menggunakan Scene Builder

![Desain FXML](docs/04-scene-builder.png)

---

## Kolaborasi Git dan GitHub

Pengembangan aplikasi dilakukan secara kolaboratif menggunakan Git dan GitHub.

Setiap anggota kelompok memiliki tanggung jawab terhadap satu lapisan aplikasi dan mengerjakan implementasi melalui branch masing-masing.

| Branch | Penanggung Jawab | Tanggung Jawab |
|---|---|---|
| `feature/model` | Rachel Silaban | Implementasi Model |
| `feature/view` | Putri Sumbayak | Implementasi tampilan FXML |
| `feature/controller` | Sola Surbakti | Implementasi Controller dan integrasi aplikasi |

Setiap perubahan kode diajukan melalui Pull Request (PR) untuk diperiksa oleh anggota kelompok sebelum digabungkan ke branch `main`.

### Daftar Pull Request

| No. | Anggota | Pull Request | Tautan |
|---|---|---|---|
| 1 | Rachel Silaban | PR 1 — Implementasi Character dan CharacterType | [PR #1](https://github.com/rachellsilaban/CharacterManager-FX-04/pull/1) |
| 2 | Rachel Silaban | PR 2 — CharacterManager dan Pengujian Model | [PR #2](https://github.com/rachellsilaban/CharacterManager-FX-04/pull/2) |
| 3 | Putri Sumbayak | PR 1 — Struktur Tampilan dan Form Input | [PR #3](https://github.com/rachellsilaban/CharacterManager-FX-04/pull/3) |
| 4 | Putri Sumbayak | PR 2 — Koleksi Karakter dan Statistik Aplikasi | [PR #4](https://github.com/rachellsilaban/CharacterManager-FX-04/pull/4) |
| 5 | Sola Surbakti | PR 1 — Struktur Awal dan Integrasi Controller | [PR #5](https://github.com/rachellsilaban/CharacterManager-FX-04/pull/5) |
| 6 | Sola Surbakti | PR 2 — Fitur Controller dan Integrasi Aplikasi | [PR #6](https://github.com/rachellsilaban/CharacterManager-FX-04/pull/6) |

**Strategi Merge:**

[Isi sesuai strategi merge yang benar-benar digunakan pada GitHub, misalnya Create a merge commit, Squash and merge, atau Rebase and merge.]

---

## Pembagian Tugas Kelompok

### 1. Rachel Silaban — Model Manager

Bertanggung jawab atas implementasi lapisan Model, meliputi:

- Pembuatan class `Character.java`.
- Pembuatan enum `CharacterType.java`.
- Implementasi `CharacterManager.java`.
- Pengelolaan data dan koleksi karakter.
- Validasi atribut karakter.
- Pemeriksaan nama karakter duplikat.
- Perhitungan jumlah dan rata-rata level karakter.
- Pengujian fungsi Model.

### 2. Putri Sumbayak — View Manager

Bertanggung jawab atas implementasi antarmuka aplikasi menggunakan JavaFX dan FXML, meliputi:

- Pembuatan file `CharacterView.fxml`.
- Penyusunan tata letak aplikasi.
- Pembuatan formulir input karakter.
- Penambahan tombol Simpan dan Reset.
- Penyusunan area kartu karakter.
- Penambahan informasi statistik.
- Penyusunan tampilan status aplikasi.

### 3. Sola Surbakti — Controller Manager

Bertanggung jawab atas implementasi Controller dan integrasi aplikasi, meliputi:

- Pembuatan class `CharacterController.java`.
- Inisialisasi komponen FXML.
- Integrasi Controller dengan Model.
- Implementasi proses penyimpanan karakter.
- Implementasi validasi input.
- Implementasi fitur Reset.
- Penampilan daftar karakter.
- Pembaruan informasi statistik.
- Pembuatan class utama `CharacterManagerApp.java`.
- Integrasi aplikasi JavaFX dengan FXML.

---

## Analisis Individu

Dokumen analisis individu dibuat oleh setiap anggota kelompok sebagai bagian dari pemenuhan tugas AP22.

Tautan dokumen analisis individu:

- **Rachel Silaban:** [Dokumen Analisis Individu](https://docs.google.com/document/d/1vpI2IA_fNmQOztL-N5VeM6bLuF4G9I5bH8Rwc4cXfZA/edit?usp=sharing)
- **Putri Sumbayak:** [Dokumen Analisis Individu](https://docs.google.com/document/d/1a02K3OqOZZQ20DJqhFdWN9vU9JVBpK8N095RbIxn6ew/edit?usp=sharing)
- **Sola Surbakti:** [Dokumen Analisis Individu](https://docs.google.com/document/d/1Z1AHTEHjvEkgn9yaxYuFIR9SbYAsSQV_8l70IoHQN7E/edit?usp=sharing)

---

## Penutup

Pengembangan Character Manager FX v0.7 merupakan penerapan konsep pemrograman Java dan pengembangan aplikasi berbasis antarmuka grafis menggunakan JavaFX dan FXML.

Melalui penerapan arsitektur Model-View-Controller (MVC), aplikasi memiliki pemisahan tanggung jawab antara pengelolaan data, tampilan antarmuka, dan pengendalian interaksi pengguna.

Selain itu, penggunaan Git dan GitHub membantu setiap anggota kelompok mengembangkan bagian aplikasi secara terstruktur melalui branch dan Pull Request.

Diharapkan aplikasi ini dapat menjadi implementasi pembelajaran Java Visual, khususnya dalam pengembangan aplikasi desktop, penerapan MVC, pengujian program, dan kolaborasi pengembangan perangkat lunak.

---

**Universitas Prima Indonesia (UNPRI)**  
Program Studi Sistem Informasi  
Mata Kuliah Java Visual (SIH-6406)  
**Character Manager FX v0.7 — Kelompok 04**
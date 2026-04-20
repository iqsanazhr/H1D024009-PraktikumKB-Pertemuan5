# Sistem Pakar Diagnosa Penyakit THT

Laporan Praktikum Kecerdasan Buatan - Pertemuan 5

**Nama Lengkap:** Iqsan Azhar N
**NIM:** H1D024009

---

## Deskripsi Aplikasi

Aplikasi ini merupakan sebuah **Sistem Pakar Diagnosa Penyakit Telinga, Hidung, dan Tenggorokan (THT)** berbasis Desktop (GUI) yang dikembangkan menggunakan bahasa pemrograman Python dan pustaka Tkinter. Aplikasi ini bekerja menggunakan pendekatan forward chaining sederhana (pencocokan persentase gejala) di mana pengguna dapat memilih berbagai gejala yang sedang dialami melalui _checkbox_ yang telah disediakan.

Berdasarkan dari basis pengetahuan (knowledge base) dan rule/aturan yang terdapat di dalam modul, sistem pakar akan menghitung persentase kecocokan dari tiap penyakit dan menampilkan kemungkinan penyakit terbesar (teratas) beserta persentase pastinya, serta beberapa kemungkinan penyakit lain di bawahnya.

## Basis Pengetahuan (Knowledge Base)

Terdapat 37 daftar gejala utama yang diprogram di dalam sistem, ditandai dari G1 sampai dengan G37. Beberapa di antaranya meliputi:

- G1: Nafas abnormal
- G37: Demam
- G12: Sakit kepala
- G5: Nyeri bicara menelan
- dan seterusnya.

Aturan (Rule Base) menampung informasi untuk 23 jenis penyakit THT, antara lain:

- **Tonsilitis:** [G37, G12, G5, G27, G6, G21]
- **Sinusitis Maksilaris:** [G37, G12, G27, G17, G33, G36, G29]
- **Abses Peritonsiler:** [G37, G12, G6, G15, G2, G29, G10]
- **Faringitis:** [G37, G5, G6, G7, G15]
- dan penyakit THT lainnya...

## Cara Menjalankan Program

Pastikan Anda sudah menginstal Python (minimal versi 3.x) pada perangkat Anda, karena pustaka Tkinter sudah otomatis terpasang (built-in standard library).

1. Clone repositori ini atau download source code.
2. Navigasikan _command prompt/terminal_ ke folder proyek ini.
3. Jalankan aplikasi dengan perintah:
   ```bash
   python main.py
   ```
4. Jendela GUI akan terbuka. Silakan centang semua gejala yang saat ini dirasakan.
5. Klik tombol **DIAGNOSA SEKARANG** untuk melihat hasil analisis. Hasil (kemungkinan penyakit) akan dimunculkan di jendela baru berserta nilai persentasenya.

## Penjelasan Singkat Struktur Kode

- **Dictionary `data_gejala`:** Digunakan untuk memetakan ID Gejala (contoh: "G1") dengan nama gejala (contoh: "Nafas abnormal").
- **Dictionary `data_penyakit`:** Digunakan sebagai sistem tabel basis pengetahuan. Key/kunci berupa nama penyakit, dan nilainya (value) adalah _list_ berisi kumpulan ID Gejala.
- **Class `AplikasiSistemPakar (tk.Tk)`:** Merupakan kelas utama aplikasi (main interface) yang dibuat dari library `tkinter`.
  - **Method `create_widgets()`:** Berfungsi untuk membangun elemen tata letak UI (termasuk kanvas yang bisa di-scroll dan menyusun komponen checkbutton).
  - **Method `diagnosa()`:** Ini adalah _Inference Engine_ aplikasinya. Mencocokkan gejala yang dicentang oleh user (menggunakan metode _Intersection of Set_) ke basis data penyakit dan menghitung persentase kecocokannya. Penyakit diurutkan secara descending dari yang paling tinggi potensi kecocokannya.
  - **Method `tampilkan_hasil()`:** Digunakan untuk membuat popup yang menampilkan informasi penyakit THT dengan tingkat probabilitas terbesar.

## Dokumentasi Output

Berikut adalah hasil tangkapan layar (screenshot) dari aplikasi Sistem Pakar Diagnosa THT:

### 1. Tampilan Utama (Form Gejala)
![Tampilan Utama](output/Output.png)
*Gambar di atas menunjukkan antarmuka utama aplikasi ketika baru dijalankan. Terdapat pilihan checkbox untuk 37 gejala yang tersedia dalam modul.*

### 2. Tampilan Hasil Diagnosa
![Hasil Diagnosa](output/Hasil.png)
*Gambar di atas merupakan contoh jendela popup hasil yang muncul setelah pengguna menekan tombol "Diagnosa Sekarang". Menampilkan persentase kecocokan untuk kemungkinan penyakit teratas dan probabilitas penyakit relevan lainnya.*

---

_(Tugas selesai di waktu praktikum -- CPMK)_

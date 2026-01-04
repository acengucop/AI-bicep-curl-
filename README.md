#  Penghitung Repetisi Bicep Curl AI (YOLOv8)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![YOLOv8](https://img.shields.io/badge/AI-YOLOv8_Pose-green)
![OpenCV](https://img.shields.io/badge/Vision-OpenCV-red)

Aplikasi Computer Vision berbasis Python yang menggunakan **YOLOv8 Pose Estimation** untuk mendeteksi gerakan manusia secara real-time dan menghitung repetisi latihan *Bicep Curl* secara otomatis. Aplikasi ini mendukung deteksi tangan kiri dan kanan secara bersamaan.

##  Daftar Isi
- [Fitur](#-fitur)
- [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
- [Instalasi](#-instalasi)
- [Cara Penggunaan](#-cara-penggunaan)
- [Penjelasan Teknis & Logika Kode](#-penjelasan-teknis--logika-kode)

##  Fitur

1.  **Deteksi Real-Time:** Menggunakan model `yolov8s-pose.pt` yang cepat dan akurat.
2.  **Pelacakan Dua Tangan:** Menghitung repetisi tangan Kiri (L) dan Kanan (R) secara independen dan simultan.
3.  **Antarmuka GUI (Tkinter):** Memudahkan pengguna memilih input antara **Webcam** atau **File Video** tanpa mengubah kode.
4.  **Visualisasi Data:** Menampilkan kerangka tubuh (skeleton), sudut siku saat ini, dan jumlah repetisi langsung di layar.
5.  **Logika Anti-Cheat:** Repetisi hanya dihitung jika gerakan dilakukan secara penuh (Full Range of Motion).

##  Teknologi yang Digunakan

* **Python:** Bahasa pemrograman utama.
* **Ultralytics YOLOv8:** Model AI untuk mendeteksi *keypoints* (titik sendi) tubuh manusia.
* **OpenCV (`cv2`):** Untuk pemrosesan frame video dan manipulasi gambar.
* **Cvzone:** Library bantu untuk mempercantik tampilan visual (teks dan kotak).
* **NumPy:** Untuk perhitungan matematika vektor (menghitung besaran sudut).
* **Tkinter:** Untuk membuat jendela dialog pemilihan file/kamera.

##  Instalasi

Pastikan Python sudah terinstal di komputer Anda. Ikuti langkah berikut:

1.  **Clone repositori ini (atau download file-nya):**
    ```bash
    git clone [https://github.com/username-anda/nama-repo.git](https://github.com/username-anda/nama-repo.git)
    cd nama-repo
    ```

2.  **Install library yang dibutuhkan:**
    Buka terminal/CMD dan jalankan perintah berikut:
    ```bash
    pip install opencv-python cvzone numpy ultralytics
    ```

3.  **Model YOLO:**
    Saat pertama kali dijalankan, script akan otomatis mendownload file model `yolov8s-pose.pt`. Pastikan internet aktif pada run pertama.

##  Cara Penggunaan

1.  **Jalankan Script:**
    ```bash
    python main.py
    ```
    *(Sesuaikan `main.py` dengan nama file kode Anda)*

2.  **Pilih Sumber Video:**
    Akan muncul jendela kecil dengan dua tombol:
    * **Gunakan Kamera:** Menggunakan webcam default laptop/PC.
    * **Pilih File Video:** Membuka file explorer untuk memilih video rekaman (`.mp4`, `.avi`, dll).

3.  **Mulai Latihan:**
    * Pastikan seluruh tubuh bagian atas (bahu hingga pergelangan tangan) terlihat di kamera.
    * Lakukan gerakan Bicep Curl.
    * Tekan tombol **`q`** pada keyboard untuk keluar/menutup aplikasi.

##  Penjelasan Teknis & Logika Kode

Bagian ini menjelaskan bagaimana kode bekerja di balik layar.

### 1. Deteksi Keypoints (Titik Sendi)
YOLOv8 memetakan 17 titik pada tubuh manusia. Kode ini mengambil koordinat (x, y) spesifik untuk lengan:

| Bagian Tubuh | Index Kiri (Left) | Index Kanan (Right) |
| :--- | :---: | :---: |
| **Bahu (Shoulder)** | 5 | 6 |
| **Siku (Elbow)** | 7 | 8 |
| **Pergelangan (Wrist)** | 9 | 10 |

### 2. Perhitungan Sudut (Matematika Vektor)
Sudut dihitung pada titik **Siku** (Elbow). Kode menggunakan pustaka `NumPy` untuk menghitung sudut antara tiga titik ($p1, p2, p3$) menggunakan rumus vektor:

$$ \text{Sudut} = \arccos \left( \frac{\vec{a} \cdot \vec{b}}{\|\vec{a}\| \|\vec{b}\|} \right) $$

Dimana vektor dibuat dari garis (Siku ke Bahu) dan (Siku ke Pergelangan).

### 3. Logika Penghitungan (Algorithm)
Agar repetisi dihitung valid, lengan harus melewati ambang batas sudut tertentu.

* **Ekstensi (Lengan Lurus ke Bawah):**
    * Sudut harus **>= 100°**.
    * Ini menandakan posisi awal atau istirahat.
* **Fleksi (Lengan Ditekuk ke Atas):**
    * Sudut harus **<= 70°**.
    * Ini menandakan posisi puncak kontraksi otot bicep.

**Mekanisme Counter:**
Kode menggunakan variabel `counter` dan `direction` (arah):
1.  Saat lengan lurus (**>100°**), `direction` di-set ke `0`.
2.  Saat lengan ditekuk (**<70°**) DAN `direction` sebelumnya adalah `0`:
    * `counter` ditambah **0.5**.
    * `direction` diubah menjadi `1`.
3.  Saat lengan kembali lurus (**>100°**) DAN `direction` sebelumnya adalah `1`:
    * `counter` ditambah **0.5**.
    * `direction` diubah menjadi `0`.

> **Mengapa ditambah 0.5?**
> Karena satu gerakan lengkap terdiri dari dua fase (Naik dan Turun).
> 0.5 (Naik) + 0.5 (Turun) = **1 Repetisi Penuh**.

### 4. Struktur Kode (OOP)
Kode menggunakan Class `Angles` untuk membungkus logika matematika, sehingga kode lebih rapi dan bisa digunakan ulang (reusable) untuk tangan kiri maupun kanan tanpa menulis ulang rumus matematika.

---
*BY Afyu.*

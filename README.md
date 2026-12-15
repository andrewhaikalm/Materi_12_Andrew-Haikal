# AlgorithmLab – MCS101 Pertemuan 12

Aplikasi pembelajaran interaktif untuk materi **Divide and Conquer** dan **Decrease and Conquer**.

## Fitur
- Beranda, ringkasan materi, halaman Deskripsi aplikasi, dan halaman Why? yang menjelaskan alasan penggunaan kedua strategi.
- Simulasi Merge Sort, MinMaks, dan gambaran proses Closest Pair.
- Simulasi Algoritma Euclid (GCD), Binary Search, dan perpangkatan rekursif.
- Kontrol Mulai/Jeda, Langkah berikutnya, Ulangi, dan kecepatan.
- Tabel komparasi dua strategi.
- Tampilan responsif untuk desktop dan ponsel.

## Menjalankan secara lokal
Buka `index.html` di browser. Tidak membutuhkan instalasi atau backend.

## Publikasi ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `algorithm-lab-mcs101`.
2. Unggah `index.html`, `style.css`, `script.js`, dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi. GitHub akan menampilkan URL GitHub Pages di halaman tersebut.

## Catatan materi
Konten dan contoh mengikuti slide MCS101 Pertemuan 12. Animasi Closest Pair merupakan ilustrasi tahapan divide–conquer–combine, bukan implementasi lengkap pencarian jarak minimum. Materi slide menyebut optimasi konversi desimal ke biner dengan pembagian 8; fitur tersebut belum dibuat sebagai simulasi tersendiri.


## Mengubah identitas mahasiswa
Buka `index.html`, cari komentar/section `IDENTITAS MAHASISWA` atau teks `id="identity-title"` di dalam section Beranda. Ubah teks placeholder pada elemen `<strong>` untuk Nama Lengkap, Fakultas/Universitas, NIM, Program Studi, dan Dosen Pengampu. Mata kuliah sudah diisi `MCS101 – Topics in Programming`, tetapi dapat diubah juga. Tidak perlu mengubah `script.js`.

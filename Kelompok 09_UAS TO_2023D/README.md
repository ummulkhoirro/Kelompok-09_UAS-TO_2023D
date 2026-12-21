# Optimasi Rencana Produksi Patchwork dengan Integer Linear Programming

Mini journal review untuk UAS Teknik Optimasi oleh **Kelompok 9**, S1 Sains Data 2023D, FMIPA Universitas Negeri Surabaya.

Pertanyaan yang dibahas: **berapa unit Prayer Mat, Table Runner, dan Cushion Cover yang perlu diproduksi per bulan agar keuntungannya maksimum**, dengan jam kerja, modal, permintaan, dan waktu tunggu bahan yang terbatas?

## Deskripsi proyek

Repositori ini mendokumentasikan review artikel tentang perencanaan produksi pada UMKM *patchwork* berbahan batik Bali di Medan. Cakupannya formulasi model, perhitungan manual, verifikasi dengan Python, analisis sensitivitas, dan evaluasi kritis terhadap artikel. Data artikel dikumpulkan melalui survei, wawancara, dan observasi selama dua bulan pada empat UMKM.

## Artikel yang direview

Afnaria, R. F. Sari, D. Octariani, dan I. H. Rambe. (2025). *Integer Linear Programming for Patchwork Production Planning Optimization with Demand Uncertainty*. ZERO: Jurnal Sains, Matematika dan Terapan, 9(1), 191–200. [doi:10.30829/zero.v9i1.24349](https://doi.org/10.30829/zero.v9i1.24349) · [Baca artikel](https://jurnal.uinsu.ac.id/index.php/zero/article/view/24349/10328)

Artikel berlisensi CC BY-SA dan merupakan karya penulis aslinya. Kelompok kami mereview, memverifikasi, dan menambahkan analisis.

## Data parameter

| Parameter (per unit) | Prayer Mat | Table Runner | Cushion Cover |
|---|---|---|---|
| Harga jual (Rp) | 1.379.400 | 1.340.400 | 1.203.600 |
| Biaya *handling* (Rp) | 279.500 | 292.000 | 292.000 |
| Biaya material (Rp) | 299.000 | 484.000 | 756.000 |
| Biaya operasional (Rp) | 30.000 | 30.000 | 30.000 |
| Waktu produksi (jam) | 24 | 21 | 15 |
| Batas permintaan (unit) | 5 | 10 | 8 |
| *Lead time* (hari) | 2 | 4 | 3 |

Sumber: Tabel 6 artikel; batas permintaan dan *lead time* diambil dari subbab 3.3. Disajikan ulang oleh kelompok.

## Model singkat

`x1`, `x2`, `x3` adalah jumlah unit Prayer Mat, Table Runner, dan Cushion Cover (bilangan bulat, tidak negatif).

```
Maks Z = 1.069.900 x1 + 1.018.400 x2 + 881.600 x3

24 x1 + 21 x2 + 15 x3 <= 240                    (jam kerja)
x1 <= 5,  x2 <= 10,  x3 <= 8                    (permintaan)
24 x1 <= 224,  21 x2 <= 208,  15 x3 <= 216      (lead time)
299.000 x1 + 484.000 x2 + 756.000 x3 <= 15.000.000   (modal)
```

**Catatan penting:** koefisien di atas adalah harga jual dikurangi biaya *handling* dan operasional. Jika semua biaya (termasuk material dan upah) dikurangkan seperti persamaan literal artikel, setiap produk merugi sehingga solusinya (0, 0, 0). Hasil artikel hanya bisa direproduksi dengan koefisien di atas.

## Metode penyelesaian

Model ini termasuk *Integer Linear Programming* (ILP) dan diselesaikan dengan **Branch and Bound**:

1. **Relaksasi LP.** Syarat bilangan bulat dihilangkan, menghasilkan (0; 5,71; 8) dengan Z = Rp12.872.229 sebagai batas atas.
2. **Pencabangan.** Variabel yang masih pecahan dibagi menjadi dua submasalah.
3. **Pemangkasan.** Cabang dihentikan jika tidak layak, sudah bulat, atau tidak bisa mengungguli solusi terbaik.
4. **Terminasi.** Solusi bulat terbaik yang tersisa adalah optimum global.

Artikel menggunakan LINGO 18.0, sedangkan kelompok memakai Python.

## Hasil

| Produk | Produksi per bulan |
|---|---|
| Prayer Mat | 1 unit |
| Table Runner | 6 unit |
| Cushion Cover | 6 unit |
| **Keuntungan maksimum** | **Rp12.469.900** |

Jam kerja terpakai penuh (240 jam), sedangkan modal baru terpakai 51,6%.

![Rencana produksi optimal](<Revisi/Rencana Produksi.png>)

Solusi yang sama diperoleh dari SciPy `milp` (HiGHS), enumerasi 335 solusi layak, dan Branch and Bound manual (69 simpul).

### Verifikasi

| Metode | Solusi | Z (Rp) |
|---|---|---|
| Artikel (LINGO 18.0) | (1, 6, 6) | 12.469.900 |
| SciPy `milp` (HiGHS) | (1, 6, 6) | 12.469.900 |
| Enumerasi 335 solusi layak | (1, 6, 6) | 12.469.900 |
| Branch and Bound manual (69 simpul) | (1, 6, 6) | 12.469.900 |

### Skenario permintaan

| Skenario | Batas permintaan | Solusi | Z (Rp) |
|---|---|---|---|
| Pesimis (70%) | (3, 7, 5) | (2, 7, 3) | 11.913.400 |
| Dasar (100%) | (5, 10, 8) | (1, 6, 6) | 12.469.900 |
| Optimis (125%) | (6, 12, 10) | (0, 5, 9) | 13.026.400 |

## Temuan kami

- **Jam kerja paling membatasi.** Kapasitas 200 jam menurunkan keuntungan 16,3%, sedangkan 280 jam menaikkannya 15,9%.
- **Lead time belum berpengaruh** pada pergeseran −3 sampai +7 hari. Dampaknya baru muncul sekitar +11 hari.
- **Rencana hati-hati** (2, 7, 3), yang dihitung dari permintaan 70%, menghasilkan Rp11.913.400 atau 4,5% di bawah optimum dasar.
- **Artikel memiliki beberapa ketidakkonsistenan**, terutama pada skenario sensitivitas, persentase penurunan keuntungan, dan data antartabel.

![Pemakaian sumber daya](<Revisi/Pemakaian Sumber Daya.png>)

![Sensitivitas permintaan](<Revisi/Sensitivitas Permintaan.png>)

![Sensitivitas lead time](<Revisi/Sensitivitas Lead Time.png>)

## Evaluasi kritis terhadap artikel

**Kelebihan:** modelnya sederhana, transparan, dan memakai data lapangan sehingga mudah dipakai perajin.

**Keterbatasan dan ketidakkonsistenan:**

- Fungsi tujuan literal memberi keuntungan negatif, dan biaya listrik berpotensi terhitung ganda.
- Kedua skenario sensitivitas melonggarkan kendala, tetapi keuntungannya dilaporkan turun.
- Grafik artikel menampilkan (1, 6, 6) pada semua skenario, berbeda dengan isi teksnya.
- Persentase penurunan 33,8% dan 17,1% tidak cocok dengan tabel hasil (32,6% dan 32,2%).
- Jumlah produk dan perajin di abstrak tidak cocok dengan model, dan data antartabel berbeda.
- Model tetap deterministik meskipun judulnya menyebut *demand uncertainty*.

## Isi repositori

| Berkas | Isi |
|---|---|
| [Laporan revisi](<Revisi/Kelompok_09_UAS_TO_2023D_Laporan_Revisi.pdf>) | Laporan review versi akhir |
| [Notebook revisi](<Revisi/Kelompok_09_UAS_Teknik_Optimasi_2023D_Revisi.ipynb>) | Implementasi, verifikasi, dan sensitivitas |
| [Perhitungan manual](<Revisi/Kelompok_09_UAS TO_2023_Perhitungan_Manual.pdf>) | Langkah perhitungan lengkap |
| [Sumber LaTeX laporan](<Revisi/Kelompok_09_UAS_TO_2023D_Laporan_Revisi.zip>) | File `.tex` dan gambar |

## Cara menjalankan

Pastikan Python 3 sudah terpasang, lalu jalankan dari folder utama:

```bash
python -m pip install numpy pandas matplotlib networkx scipy notebook
python -m notebook
```

Buka notebook revisi di folder `Revisi`, lalu pilih **Run All**. Hasil dasar yang diharapkan adalah (1, 6, 6) dengan Z = Rp12.469.900. PuLP bersifat opsional sebagai pembanding dan tidak dihitung sebagai verifikasi di laporan.

Perhitungan manual bisa dibaca langsung dari PDF tanpa Python.

## Batasan

Permintaan dimodelkan sebagai batas atas yang pasti, bukan peluang. Semua produksi dalam batas tersebut dianggap terjual, dan hasil hanya berlaku untuk data serta asumsi di atas. Pengembangan yang disarankan adalah ILP stokastik atau *robust*.

## Referensi

1. Afnaria dkk. (2025). Artikel utama di atas.
2. Land, A. H., & Doig, A. G. (1960). An automatic method of solving discrete programming problems. *Econometrica*, 28(3), 497–520.
3. Wolsey, L. A. (1998). *Integer Programming*. Wiley.
4. Taha, H. A. (2017). *Operations Research: An Introduction* (10th ed.). Pearson.
5. Mitchell, S., O’Sullivan, M., & Dunning, I. (2011). *PuLP: A Linear Programming Toolkit for Python*. University of Auckland.
6. Virtanen, P., dkk. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods*, 17, 261–272.

## Lisensi dan atribusi

Artikel dinyatakan berlisensi **CC BY-SA**. Data dan model yang diadaptasi dari artikel wajib mencantumkan atribusi, menjelaskan perubahan, dan mengikuti ketentuan berbagi serupa. Perubahan kami berupa penyajian ulang, penyesuaian penulisan fungsi tujuan, implementasi Python, dan analisis tambahan.

Laporan, notebook, dan perhitungan manual disusun oleh Kelompok 9 untuk keperluan akademik. Pustaka Python yang digunakan mengikuti lisensi masing-masing.

## Pernyataan akademik dan privasi

Repositori ini dibuat untuk pembelajaran dan reproduksi hasil, bukan untuk mengklaim kepemilikan artikel asli. Laporan memuat identitas anggota, sehingga publikasinya memerlukan persetujuan anggota.

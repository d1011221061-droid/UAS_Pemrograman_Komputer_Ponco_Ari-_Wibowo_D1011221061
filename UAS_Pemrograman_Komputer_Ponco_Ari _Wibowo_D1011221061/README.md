# UAS Pemrograman Komputer - Ponco Ari Wibowo

**Nama:** Ponco Ari Wibowo  
**NIM:** D1011221061  
**Tema:** D - Subvarian D1  
**Topik:** Analisis Kinerja Ruas Jalan dan Level of Service (LOS) berdasarkan PKJI 2023.

## Struktur folder
- `notebooks/`: notebook utama Jupyter.
- `data/`: dataset baseline yang diberikan.
- `output/`: grafik dan tabel hasil perhitungan.
- `requirements.txt`: library Python yang diperlukan.

## Cara menjalankan
1. Ekstrak `Ponco_UAS.zip`.
2. Buka `notebooks/Ponco_Ari_Wibowo_D1011221061_Tema_D1.ipynb` menggunakan Jupyter Notebook atau Google Colab.
3. Jika menggunakan Google Colab dan membuka notebook secara terpisah, unggah `data/baseline.csv` ke sesi Colab. Notebook mencari dataset di folder `data` maupun `/content`.
4. Jalankan seluruh sel dari awal sampai akhir (`Runtime > Run all` di Colab).
5. Hasil grafik dan tabel akan disimpan ke folder `output`.

## Penyesuaian NIM dari file baseline
- MC = MC dasar x (1 + 1/100)
- LV = LV dasar x (1 + 1/100)
- HV = HV dasar x (1 + 61/500)

## Catatan metodologis
Notebook menggunakan ruas jalan perkotaan 2/2 Tidak Terbagi (2/2 TT), C0 = 2.900 smp/jam, dan faktor penyesuaian kapasitas yang ditulis eksplisit di dalam notebook. Nilai faktor kapasitas serta ekivalensi kendaraan merupakan parameter awal dan harus diverifikasi terhadap tabel PKJI 2023 dan kondisi lapangan yang ditetapkan dosen. Dataset tidak memisahkan arus per arah, sehingga pengolahan dilakukan terhadap volume dua arah.

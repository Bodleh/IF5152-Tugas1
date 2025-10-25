# Computer Vision — Image Processing Tasks

Project ini berisi implementasi empat fitur pengolahan citra digital yaitu Filtering, Edge Detection, Feature Points Detection, dan Geometry Processing yang masing-masing dijalankan melalui file Jupyter Notebook. Setiap fitur menggunakan kombinasi library python seperti Numpy, Pandas, Scikit-image, dan OpenCV.

## Persyaratan Sistem

Pastikan sistem anda telah memiliki:
- Python 3.8 atau lebih baru
- pip
- Jupyter Notebook

## Instalasi Dependensi
```
pip install numpy pandas scikit-image opencv-python jupyter

```

## Struktur Folder

<img src="folder_structure.png" alt="folder structure" height="400">

## Cara Menjalankan Program

1. Buka terminal atau command prompt, lalu pindah ke direktori proyek.
2. Jalankan perintah berikut untuk membuka Jupyter Notebook:
```
python -m notebook
```
3. Buka salah satu file .ipynb sesuai fitur yang ingin dijalankan:
- 01_filtering/filtering.ipynb
- 02_edge/edge.ipynb
- 03_featurepoints/featurepoints.ipynb
- 04_geometry/geometry.ipynb
4. Jalankan semua sel secara berurutan (Run All Cells) untuk memproses seluruh gambar di folder ../data/.
5. Hasil keluaran berupa:
- Gambar asli dan hasil pemrosesan (tersimpan di folder output/)
- File CSV ringkasan parameter dan hasil metrik (misalnya filter_results.csv, edge_results.csv, dsb.)
- File .txt matriks hasil homografi untuk geometry processing
# Analisis Tugas Tambahan UTS
## Quick Tutorial — The Pyramid Web Framework v2.0.2

Nama: Nadya Shafwah Yusuf  
NIM: 123140167  
Kelas: RB  

---

## Topik 02 — Python Packages for Pyramid Applications

### Tujuan Pembelajaran
Tujuan dari bagian ini adalah untuk memahami bagaimana mengubah proyek Pyramid sederhana menjadi **paket Python (Python package)** yang lebih terstruktur dan mudah dikelola.  

Dengan mengubah struktur proyek menjadi package, pengembang dapat:
- Mengatur kode secara modular.
- Memanfaatkan fitur instalasi Python standar melalui `setup.py`.
- Mengembangkan aplikasi dengan mode *editable* (`pip install -e .`), sehingga perubahan langsung tercermin tanpa instal ulang.

---

### Langkah-Langkah Implementasi

1. Mempersiapkan struktur direktori proyek:

quick_tutorial/
├── tutorial/
│ └── app.py
└── setup.py

2. Membuat file `tutorial/app.py`

3. Membuat file setup.py

4. Menginstal package dalam mode editable:
```
pip install -e .

```

5. Menjalankan aplikasi:
```
python tutorial/app.py
```

6. Menguji hasil:

Buka browser dan akses:
```
http://localhost:6543/
```

Hasilnya akan sama seperti sebelumnya — menampilkan teks “Hello World!” di halaman web.

### Konsep Penting yang Diperkenalkan

1. Python Package

Struktur proyek yang dikemas dalam direktori dengan file __init__.py, membuat kode lebih modular dan mudah diimpor.

2. setup.py

File konfigurasi utama untuk mendefinisikan metadata proyek (nama, dependensi, versi, dll).
Memungkinkan instalasi aplikasi menggunakan pip.

3. Editable Mode (-e .)

Mode instalasi khusus untuk pengembangan.
Setiap perubahan kode langsung berdampak tanpa instal ulang.
Cocok digunakan selama proses belajar atau pengembangan aktif.

4. Struktur Proyek Modular

Dengan menempatkan aplikasi di dalam folder tutorial/, Pyramid dapat dikembangkan lebih lanjut dengan menambah modul, view, atau konfigurasi tambahan tanpa mencampur file utama.

5. Menjalankan Modul di Dalam Package

Menjalankan file dengan python tutorial/app.py tidak disarankan dalam praktik nyata karena dapat menimbulkan masalah impor antar modul.
Namun, dalam konteks tutorial ini, cara tersebut digunakan agar proses belajar lebih bertahap dan mudah dipahami.
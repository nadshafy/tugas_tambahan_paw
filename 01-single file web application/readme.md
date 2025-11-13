# Analisis Tugas Tambahan UTS
## Quick Tutorial — The Pyramid Web Framework v2.0.2

Nama: Nadya Shafwah Yusuf

NIM: 123140167

Kelas: RB

---

## Topik 01 — Single-File Web Applications

### Tujuan Pembelajaran
Tujuan dari bagian ini adalah untuk memahami bagaimana membuat aplikasi web sederhana menggunakan **Pyramid** hanya dengan **satu file Python (single-file module)**.  
Pendekatan ini memperlihatkan bahwa Pyramid dapat berfungsi sebagai *microframework* yang ringan, seperti Flask, namun tetap menyediakan kemampuan untuk dikembangkan menjadi aplikasi yang besar dan kompleks.

Topik ini juga memperkenalkan konsep dasar:
- Struktur minimal aplikasi Pyramid
- Prinsip kerja **WSGI (Web Server Gateway Interface)**
- Hubungan antara **route**, **view**, dan **response**
- Peran **Configurator** dalam mengatur komponen aplikasi

---

### Langkah-Langkah Implementasi

1. Mempersiapkan direktori proyek
   ```bash
   cd ~/projects/quick_tutorial
   mkdir hello_world
   cd hello_world

2. Membuat file app.py

3. Menjalankan aplikasi
```
python app.py
```

4. Menguji hasil

Buka browser dan akses:
```
http://localhost:6543/
```

Maka akan tampil halaman dengan tulisan “Hello World!”.

### Konsep Penting yang Diperkenalkan
1. WSGI (Web Server Gateway Interface)

Standar komunikasi antara web server dan aplikasi Python.
Dengan WSGI, Pyramid bisa dijalankan di berbagai server tanpa modifikasi kode.

2. View

Fungsi Python yang menangani request dan menghasilkan response.
Dalam contoh ini, hello_world() adalah view yang menampilkan HTML sederhana.

3. Route

Rute URL yang menentukan ke view mana permintaan tertentu diarahkan.
Contohnya / diarahkan ke route 'hello'.

4. Configurator

Objek utama dalam Pyramid untuk mengatur konfigurasi aplikasi seperti route, view, template, dan pengaturan lain.

5. Response

Objek yang berisi data yang akan dikirim ke browser (biasanya HTML, JSON, atau teks).
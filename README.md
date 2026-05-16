# 🌿 GreenChiper — Image Steganography Web Application

GreenChiper adalah aplikasi web yang memungkinkan pengguna menyembunyikan pesan rahasia di dalam gambar menggunakan berbagai teknik steganografi. Dibangun di atas **Laravel** dan **Python**, aplikasi ini menawarkan antarmuka yang ramah pengguna untuk encoding dan dekoding pesan secara aman dan tidak terdeteksi.

---

## ✨ Fitur Utama

### 🔒 Metode Steganografi
| Metode | Deskripsi |
|--------|-----------|
| **LSB** (Least Significant Bit) | Teknik klasik yang menyisipkan pesan pada bit terkecil pixel gambar |
| **GAN** (Generative Adversarial Network) | Pendekatan deep learning berbasis PyTorch untuk encoding yang lebih canggih |

### ⚙️ Fungsionalitas
- 🖼️ Encoding pesan ke dalam gambar
- 🔍 Ekstraksi pesan dari stego image
- 📥 Download hasil encoded image
- 📊 Metrik kualitas visual: **PSNR** & **SSIM**
- 📁 Dukungan format **JPEG** dan **PNG**

---

## 🛠️ Instalasi

### 1. Clone Repository
```bash
git clone https://github.com/kevinibra25/GreenChiper.git
cd GreenChiper
```

### 2. Install Dependensi PHP
```bash
composer install
```

### 3. Install Dependensi Python
```bash
pip install pillow numpy torch torchvision
```

### 4. Setup Environment
```bash
cp .env.example .env
php artisan key:generate
```

### 5. Buat Storage Link
```bash
php artisan storage:link
```

### 6. Jalankan Aplikasi
```bash
php artisan serve
```

---

## 🚀 Cara Penggunaan

### Encoding Pesan
1. Upload gambar (JPEG/PNG)
2. Masukkan pesan rahasia
3. Pilih metode encoding (**LSB** atau **GAN**)
4. Klik **"Encode Image"**
5. Download stego image hasil encoding

### Decoding Pesan
1. Upload stego image
2. Pilih metode decoding yang sesuai
3. Klik **"Decode Message"**
4. Pesan rahasia akan ditampilkan

---

## 🔐 Fitur Keamanan

- ✅ Validasi MIME type
- ✅ Batasan ukuran file
- ✅ Proteksi path traversal
- ✅ CSRF protection
- ✅ Secure file handling

---

## 📋 Persyaratan Sistem

- **PHP** >= 8.1
- **Python** >= 3.8
- **Composer**
- **Node.js** & NPM
- Web server (Apache / Nginx)
- Library: PIL, NumPy, PyTorch

---

## 🤝 Kontribusi

Kontribusi sangat disambut! Silakan buat **Pull Request** atau buka **Issue** untuk melaporkan bug dan saran fitur.

1. Fork repository ini
2. Buat branch fitur: `git checkout -b feature/nama-fitur`
3. Commit perubahan: `git commit -m 'Add: nama fitur'`
4. Push ke branch: `git push origin feature/nama-fitur`
5. Buat Pull Request

---

## 📄 Lisensi

Project ini dilisensikan di bawah **MIT License** — lihat file [LICENSE](LICENSE) untuk detail lebih lanjut.

---

## 🙏 Acknowledgments

Dibangun dengan dukungan teknologi berikut:

- [Laravel Framework](https://laravel.com)
- [PyTorch](https://pytorch.org)
- [NumPy](https://numpy.org)
- [Pillow (PIL)](https://python-pillow.org)

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/kevinibra25">kevinibra25</a>
</p>

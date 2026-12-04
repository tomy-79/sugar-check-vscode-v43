# Sugar Check! v43

Aplikasi direktori, pemindai barcode/label, komparator nutrisi, dan asisten analisis gula **Gulu AI** berbasis **100% logika lokal + Open Food Facts** (tanpa LLM eksternal, tanpa API key pribadi, dan tanpa pencarian barcode via Google Search).

## Keunggulan untuk Pengumpulan & Demo
- **Aman & Mandiri:** Tidak membutuhkan file `.env`, API key eksternal, atau backend proxy pihak ketiga.
- **Alur Barcode 2 Lapis:**
  1. **Katalog Lokal (`data.js`):** Mengecek 200 produk minuman kemasan & saset (termasuk barcode `8998866500388` untuk Teh Rio Gula Batu Cup dan `8998866610391` untuk Teh Rio Madu Cup).
  2. **Open Food Facts:** Mengecek database publik Open Food Facts bila tidak ada di katalog lokal, dan tetap jujur tanpa mengarang `0g` jika angka gizi tidak tersedia.
- **Gulu AI Berbasis Aturan Lokal:** Menghitung selisih gula, konversi sendok teh (`1 sdt = 4g`), gula alami vs tambahan, sisa target gula harian, serta evaluasi catatan konsumsi dari data nyata di aplikasi.

## Cara Menjalankan
- Buka `index.html` menggunakan **Live Server** di VS Code atau buka file `sugar_check_v43_standalone.html` langsung di browser.

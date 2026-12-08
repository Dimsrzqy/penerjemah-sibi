# Panduan Model Deep Learning TensorFlow.js (SIBI)

Folder ini disiapkan untuk menyimpan file model Deep Learning TensorFlow.js yang telah Anda latih.

### Format Model yang Didukung
Aplikasi Penerjemah SIBI mendukung format model TensorFlow.js:

1. **Model Layers / Graph Model Standar (TensorFlow.js)**:
   - File utama: `model.json`
   - File bobot: `group1-shard1of1.bin` (atau beberapa file `.bin`)
   - Label kelas: `label_map.json`
   - Kontrak input ekspor lokal: `dataset_metadata.json`

   *Lokasi penyimpanan default*:
   ```
   public/models/model.json
   public/models/group1-shard1of1.bin
   public/models/label_map.json
   public/models/dataset_metadata.json
   ```

2. **Model Teachable Machine (Google)**:
   - Jika Anda melatih model menggunakan Google Teachable Machine (Image Project), Anda bisa mengekspornya ke format **TensorFlow.js** lalu menyalin URL model (misal `https://teachablemachine.withgoogle.com/models/xxxx/`) atau mengunduh file `model.json` dan `metadata.json` ke folder ini.

---

### Cara Menggunakan Model Anda Sendiri:
1. Model aktif dimuat dari `/models/model.json`.
2. Buka halaman **Penerjemah** di browser.
3. Klik tombol **"Pengaturan Model" (ikon gear)** di halaman penerjemah.
4. Pilih sumber model lokal `/models/model.json` atau masukkan URL model lain yang sesuai dengan bentuk input aplikasi.
5. Klik **"Muat Model"** dan aktifkan kamera.

Ekspor dari `trainging model/convert_to_tfjs.py` memperbarui model, label, dan metadata aktif di folder ini.

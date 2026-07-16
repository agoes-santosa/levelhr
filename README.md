# JenjangHR

**Peta Pengembangan Karier HR di Indonesia, Berbasis Kompetensi SKKNI**

JenjangHR adalah alat bantu asesmen mandiri untuk praktisi HR di Indonesia. Alih-alih menebak-nebak "saya ini levelnya apa?", pengguna mencentang kompetensi yang sudah mereka kuasai secara konsisten di pekerjaan, lalu aplikasi ini menghitung estimasi jenjang karier mereka berdasarkan **SKKNI No. 149 Tahun 2020** dan **KKNI Bidang MSDM (Kepmenaker No. 297 Tahun 2020)** — standar kompetensi nasional yang menjadi acuan sertifikasi BNSP untuk profesi SDM di Indonesia.

Terinspirasi oleh visualisasi roda kompetensi [Grow dari Pyn](https://www.pyn.ai/grow/), tetapi dibangun khusus untuk konteks HR Indonesia: 5 jenjang okupasi resmi (Staf → GM SDM), 61 unit kompetensi, dan rekomendasi peran HR modern (HRBP, People Experience, People Analytics, dll.) yang belum punya padanan resmi di standar nasional.

**🔗 Live demo:** [agoes-santosa.github.io/levelhr](https://agoes-santosa.github.io/levelhr/)

---

## Fitur

- **Roda kompetensi interaktif** — 9 kelompok fungsi (pilar) × 5 jenjang KKNI (III–VII), disusun melingkar dari Staf di tengah hingga General Manager di luar. Warna sel menunjukkan tingkat penyelesaian; centang ✓ muncul saat sebuah kelompok tuntas pada suatu jenjang.
- **Asesmen mandiri per unit kompetensi** — setiap unit menampilkan elemen kompetensi dan kriteria unjuk kerja resmi dari SKKNI, dengan checkbox untuk mencentang yang sudah dikuasai.
- **Estimasi jenjang otomatis** — mengikuti aturan pengemasan resmi BNSP (jumlah unit inti + unit pilihan minimum per jenjang).
- **Rekomendasi peran HR modern** — 15 peran (dari Staf Administrasi hingga CHRO, termasuk HRBP, People Experience, HRIS/People Analytics) dipetakan ke kombinasi unit SKKNI spesifik, diberi skor berdasarkan kompetensi yang sudah dicentang.
- **Kompetensi Pelengkap (di luar SKKNI)** — enam kompetensi modern yang belum tercakup standar (business acumen, people analytics, AI, employee experience design, etika & privasi data, learning agility), ditampilkan terpisah secara visual agar tidak tercampur dengan hasil resmi.
- **Tampilan mobile khusus** — navigasi berbasis chip yang mudah disentuh, terpisah dari tampilan roda desktop, otomatis aktif di layar sempit tanpa memengaruhi tampilan desktop.
- **Ekspor gambar laporan** — unduh ringkasan progres (roda, estimasi jenjang, rekomendasi peran) sebagai PNG untuk disimpan atau dibagikan.
- **Ekspor/impor progres** — cadangkan progres sebagai file JSON, pindahkan antar perangkat.
- **100% privat** — seluruh data tersimpan di `localStorage` browser Anda sendiri. Tidak ada server, tidak ada tracking, tidak ada data yang dikirim ke mana pun.

## Sumber data

| Dokumen | Digunakan untuk |
|---|---|
| Keputusan Menteri Ketenagakerjaan RI No. 149 Tahun 2020 (SKKNI Bidang MSDM) | 61 unit kompetensi, elemen kompetensi, kriteria unjuk kerja |
| Keputusan Menteri Ketenagakerjaan RI No. 297 Tahun 2020 (KKNI Bidang MSDM) | 5 jenjang kualifikasi, aturan pengemasan unit inti/pilihan, daftar kemungkinan jabatan per jenjang |

Nama jabatan modern (HRBP, People Experience, dll.) dan enam "Kompetensi Pelengkap" **bukan** bagian dari dokumen resmi di atas — itu adalah lapisan tambahan yang disusun secara editorial berdasarkan pola deskripsi pekerjaan HR modern, KKNI (untuk jabatan yang memang disebutkan eksplisit seperti HRBP), dan sumber seperti Dave Ulrich HR Competency Study, SHRM BASK, CIPD Profession Map, dan WEF Future of Jobs Report. Sumber untuk tiap Kompetensi Pelengkap dicantumkan langsung di dalam aplikasi.

## ⚠️ Penting

JenjangHR adalah **alat bantu refleksi karier**, bukan produk resmi BNSP maupun Kementerian Ketenagakerjaan, dan **bukan pengganti** uji kompetensi oleh asesor bersertifikat di LSP (Lembaga Sertifikasi Profesi) berlisensi BNSP. Hasil di aplikasi ini adalah estimasi mandiri untuk membantu perencanaan karier — bukan sertifikasi.

## Teknologi

Satu file HTML tunggal (`index.html`) — tanpa build step, tanpa dependensi eksternal, tanpa framework. HTML/CSS/JavaScript murni dengan data SKKNI/KKNI (61 unit, definisi peran, dsb.) tertanam langsung sebagai JSON di dalam file. SVG dipakai untuk roda kompetensi, Canvas API untuk ekspor gambar laporan.

Dipilih secara sengaja: mudah di-hosting di mana saja (GitHub Pages, Netlify, atau bahkan dibuka langsung dari file lokal), tidak butuh server backend, dan seluruh data pengguna tetap di perangkat mereka sendiri.

## Menjalankan secara lokal

Tidak perlu instalasi apa pun — cukup buka `index.html` langsung di browser, atau jalankan static server sederhana:

```bash
python -m http.server 8000
# lalu buka http://localhost:8000
```

## Deploy ke GitHub Pages

1. Unggah `index.html` ke repository (di root, atau folder yang dikonfigurasi sebagai sumber GitHub Pages).
2. Pastikan nama file tetap `index.html` agar otomatis menjadi halaman utama.
3. **Jangan unggah** file PDF sumber SKKNI/KKNI ke repository — ukurannya besar dan tidak dibutuhkan aplikasi (datanya sudah tertanam di `index.html`).
4. GitHub Pages kadang menyimpan cache beberapa menit — lakukan hard refresh (Ctrl+Shift+R) setelah update jika perubahan belum terlihat.

## Lisensi

Kode aplikasi ini dirilis di bawah [Lisensi MIT](LICENSE) — bebas digunakan, dimodifikasi, dan didistribusikan ulang. Lisensi ini berlaku untuk kode program, bukan untuk isi SKKNI/KKNI itu sendiri, yang tetap merupakan dokumen resmi Kementerian Ketenagakerjaan RI.

## Kredit

Dibuat oleh **Agoes Santosa**. Terinspirasi oleh [Grow — Pyn](https://www.pyn.ai/grow/).

# ScamOSINT Analyzer

Alat bantu OSINT (*Open Source Intelligence*) berbasis web (*single-file* `index.html`) untuk analisis awal, normalisasi data, dan pembuatan kueri pencarian terkait indikasi penipuan online.

## Live Demo
- GitHub Pages: `https://hrdkacangsanghai-ui.github.io/Osint/`

## Fitur Saat Ini (MVP v0.1)
- Input nomor HP/WhatsApp, nomor rekening/e-wallet, bank/platform, username media sosial, dan kronologi singkat.
- Normalisasi dasar nomor HP dan deteksi awal *prefix* / operator seluler.
- Indikator awal kelengkapan jejak & tingkat risiko.
- Generator tautan Google Dorking otomatis untuk penelusuran nomor HP, TikTok, Facebook, dan jejak digital umum.

## Cara Menggunakan
1. Buka halaman **Live Demo** di browser, atau buka file `index.html` secara lokal.
2. Masukkan data yang ingin dianalisis awal.
3. Klik **Analisis & Jalankan OSINT**, lalu tinjau hasil serta tautan dorking yang dihasilkan.

## Rencana Pengembangan (v0.2+)
- Perapihan validasi/normalisasi input (format `62...`, pembersihan spasi/@, peringatan non-digit).
- Dorking khusus rekening/e-wallet, Instagram, Telegram, dan WhatsApp.
- Ekstraksi kata kunci/URL dari kronologi, *checklist* bukti, serta ekspor ringkasan kasus.
- Mode privasi (sensor/blur data sensitif) dan pengamanan *escaping* output.

## Disclaimer & Privasi
- Alat ini dibuat untuk melengkapi teknik OSINT dan investigasi awal dari sumber terbuka, **bukan** pengganti verifikasi resmi atau penegakan hukum.
- Pemrosesan berjalan di sisi klien (*browser*); hindari memasukkan data sensitif berlebih ke perangkat publik.
- Gunakan secara etis dan patuhi hukum serta ketentuan platform yang berlaku.

## Lisensi
Proyek ini menggunakan lisensi **MIT** (lihat file `LICENSE`).

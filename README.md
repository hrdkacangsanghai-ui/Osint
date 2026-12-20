# ScamOSINT Analyzer

Alat bantu OSINT (*Open Source Intelligence*) berbasis web (*single-file* `index.html`) yang berjalan 100% di sisi klien (*browser*) untuk analisis awal, normalisasi data, forensik foto lokal, dan pembuatan kueri pencarian terkait indikasi penipuan online.

## Live Demo
- [Buka ScamOSINT Analyzer](https://hrdkacangsanghai-ui.github.io/Osint/)

## Fitur Saat Ini (v0.5)
- **Normalisasi & Validasi Input:** konversi nomor HP ke format `62...` / `08...` + `wa.me`, deteksi *prefix* operator seluler, validasi nomor rekening/e-wallet, serta *fallback* username/handle.
- **Parser URL Media Sosial:** ekstrak platform, *clean URL*, dan ID akun (misalnya `profile.php?id=...` pada Facebook, Instagram, TikTok, Telegram, dan X) agar lebih presisi dibanding username saja.
- **Dorking Mendalam:** generator kueri Google Dorking untuk nomor HP, rekening/e-wallet, profil, postingan/komentar, arsip web (*Wayback Machine*), serta penelusuran tagar publik.
- **Forensik Foto Lokal:** pratinjau gambar, hitung *hash* SHA-256, dimensi/ukuran file, sinyal heuristik awal AI vs foto kamera, dan tautan cepat ke *reverse image search* publik (Google Lens, Yandex Images, Bing Visual Search).
- **Tagar Caller ID (Input Manual):** pembersihan tagar multi-baris/koma, deteksi kata kunci berisiko, dan pengecekan ketidaksesuaian nama/handle.
- **AI Lokal & Cross-Match:** pencocokan lintas *draft* di `localStorage` (SHA-256 foto, rekening, URL/ID sosmed, nomor HP, irisan kronologi), deteksi kontradiksi & taktik manipulasi, rekomendasi langkah aman, serta tanya-jawab *offline*.
- **Privasi & Pelaporan:** Mode Blur untuk data sensitif, *evidence checklist*, penanda dork yang sudah diklik, *escaping* output (anti-XSS), serta salin/unduh ringkasan kasus (`.txt`).

## Cara Menggunakan
1. Buka [ScamOSINT Analyzer](https://hrdkacangsanghai-ui.github.io/Osint/) di browser atau buka `index.html` secara lokal.
2. Masukkan identitas target (prioritaskan URL profil sosmed), tagar manual bila ada, kronologi, dan foto (opsional).
3. Klik **Analisis Menyeluruh & Jalankan OSINT**, lalu tinjau hasil, kecocokan *draft*, dan tautan dorking.
4. Gunakan **Simpan Draft Lokal**, **Mode Blur**, dan **Salin Draf Laporan / Unduh Ringkasan (.txt)** sesuai kebutuhan.

## Rencana Pengembangan (v0.6+)
- Ekspor/impor *draft* JSON terenkripsi atau terstruktur untuk arsip lintas perangkat.
- Penyempurnaan deteksi pola URL khusus (misalnya tautan *share* atau *reel* terbaru).
- Opsi penyimpanan riwayat klik dork per kasus di `localStorage`.

## Disclaimer, Batasan & Privasi
- **Bukan alat verifikasi resmi:** deteksi AI foto bersifat heuristik awal, kueri sosmed tidak menjamin status akun terdaftar, dan postingan/komentar privat tidak dapat ditarik otomatis.
- **Tanpa *scraping* Caller ID:** tagar Getcontact/Truecaller diinput manual oleh pengguna sebagai bukti sekunder.
- **Pemrosesan lokal:** data diproses di *browser* dan *draft* disimpan di `localStorage` perangkat; gunakan **Reset & Hapus Draft** bila memakai perangkat bersama.
- Gunakan secara etis dan patuhi hukum serta ketentuan platform yang berlaku.

## Lisensi
Proyek ini menggunakan lisensi **MIT** (lihat file `LICENSE`).

# PanduIn — Panduan Dukungan Inklusif

[Next.js](https://nextjs.org) · [TypeScript](https://www.typescriptlang.org) · [Tailwind CSS](https://tailwindcss.com) · [Drizzle ORM](https://orm.drizzle.team) · [Pengujian & Kualitas Sistem](#pengujian--kualitas-sistem)


**PanduIn (Panduan Dukungan Inklusif)** adalah aplikasi web responsif berbasis *Artificial Intelligence* (AI) yang membantu guru Sekolah Luar Biasa (SLB) maupun sekolah inklusif membuat kartu peraga digital dan cetak dalam format PDF serta latihan interaktif adaptif secara cepat dan intuitif.

Dikembangkan oleh **Tim Fomo** (Politeknik Negeri Madiun) untuk kompetisi nasional **SEVENT X — Kategori *Software Development*** dengan tema *"Developing Sustainable Tech Solutions for Society"*, selaras dengan **SDG 4 (*Quality Education*)**.

- **Aplikasi Produksi (Live Demo):** [https://panduin.vercel.app](https://panduin.vercel.app)

---

## Latar Belakang & Solusi

Berdasarkan **Statistik Sekolah Luar Biasa Tahun Ajaran 2024/2025** (Pusdatin, 2025), terdapat **162.806 peserta didik SLB** di Indonesia yang didominasi siswa tunagrahita (**52,76%**) dan tunarungu (**16,10%**) atau **68,86% secara kumulatif**. Kelompok ini membutuhkan pembelajaran yang visual, konkret, bertahap, dan mudah diulang.

Melalui observasi dan wawancara pada **17 November 2026 di SLBN Manisrejo Kota Madiun** (15 tenaga pengajar; rombel gabungan antartingkat berisi 15–16 siswa dengan mayoritas tunagrahita, tunarungu, dan tunawicara), teridentifikasi empat kendala utama:
1. Ketergantungan pada pembuatan alat peraga fisik secara manual (menggunting dan melaminasi satu per satu).
2. Pemanfaatan laptop dan *Smart TV* sekolah masih bersifat pasif dalam kelompok besar.
3. Hambatan komunikasi instruksi verbal yang terlalu cepat bagi siswa tunarungu-wicara dan tunagrahita.
4. Belum terhubungnya materi kelas agar dapat diulang siswa bersama orang tua di rumah tanpa *login* yang rumit.

**PanduIn** hadir dengan pendekatan ***Human-in-the-Loop AI*** dan **hibrida digital–fisik**: guru memasukkan topik atau memotret halaman buku ajar, AI menyusun draf kartu peraga yang wajib ditinjau dan disetujui guru sebelum diterbitkan, lalu materi dapat ditayangkan di *Smart TV*, diekspor ke PDF siap cetak, maupun diakses siswa tanpa akun melalui *QR Code*.

---

## Ruang Lingkup MVP (14 Fitur Fungsional Inti)

### 1. Sisi Guru (10 Fitur)
1. Autentikasi akun guru dan isolasi data per materi.
2. Pembuatan draf materi otomatis dari topik teks atau foto/berkas buku ajar berbasis Gemini *Multimodal AI* (dengan *pipeline* terstruktur, *caching*, dan **Mode Cadangan** lokal).
3. Pengaturan visual kartu peraga terpadu: foto mandiri guru, pustaka **piktogram ARASAAC** lokal, dan peragaan ejaan isyarat tangan statis (**SIBI**).
4. Perekaman audio suara guru atau *Text-to-Speech* (TTS) *server-side* deterministik dengan format audio konsisten lintas perangkat.
5. Mekanisme peninjauan dan persetujuan (*approval*) guru sebelum materi berstatus *published*.
6. Mode Presentasi Layar Penuh yang dioptimalkan untuk *Smart TV* kelas.
7. Modul **Jembatan Instruksi Cepat (*Quick Visual Translator*)** untuk memecah instruksi lisan kelas menjadi kartu aksi visual.
8. Pembuatan latihan adaptif (pilihan ganda, mencocokkan, dan menyusun urutan) tanpa *timer* yang memicu tekanan.
9. Berbagi materi instan via *QR Code* dan tautan unik materi, serta ekspor **PDF kartu fisik siap gunting** (format A4).
10. Rekap kemajuan belajar siswa dan sistem rekomendasi tindakan pedagogis otomatis (**Aturan R1–R7**).

### 2. Sisi Siswa & Orang Tua (4 Fitur)
1. Masuk tanpa akun via pemindaian *QR Code* atau kode materi 6 digit sederhana.
2. Ruang belajar mandiri interaktif (kartu satu per satu: gambar/piktogram, teks jelas, audio sinkron, dan ejaan isyarat tangan).
3. Pengerjaan latihan adaptif dengan umpan balik visual dan audio positif secara instan.
4. Pengaturan preferensi aksesibilitas individual melalui modal **Tampilan (AA)** (kecepatan audio, tempo isyarat, kontras tinggi, dan ukuran teks).

---

## Aspek Keberlanjutan & Tumpukan Teknologi

- **Keberlanjutan (*Sustainability*):** Menggunakan **PGlite** (basis data lokal berbasis WebAssembly) dan pustaka **piktogram ARASAAC** lokal untuk mengurangi ketergantungan pada internet berkecepatan tinggi, **akses tanpa akun** yang memudahkan guru senior maupun orang tua, pemanfaatan *Smart TV* dan laptop sekolah yang sudah tersedia tanpa biaya perangkat keras tambahan, serta pengurangan penggunaan kertas dan plastik laminasi.

| Lapisan | Teknologi | Peran Utama |
| :--- | :--- | :--- |
| ***Frontend* & UI** | Next.js 16 (App Router), TypeScript, Tailwind CSS v4, Phosphor Icons | Antarmuka responsif WCAG AA, mode *Smart TV*, *print layout* A4, dan *QR Code* |
| ***Backend* & Basis Data** | Drizzle ORM, PostgreSQL (Supabase), PGlite (WASM) | Penyimpanan *cloud* di Vercel serta mode basis data lokal satu mesin |
| ***Pipeline* AI & Media** | Google Gemini API (`gemini-3.5-flash-lite` & `gemini-3.8-flash`), Sharp, `unpdf` | Ekstraksi buku, generasi terstruktur dengan *failover*, sanitasi EXIF, WebP 4:3, & *cache* audio WAV |
| **Aksesibilitas & Aset** | ARASAAC (lokal), Katalog SIBI, *Atkinson Hyperlegible* & *Lexend* | Dukungan AAC dan ejaan isyarat tangan yang ringan lintas perangkat |

---

## Menjalankan Secara Lokal (*Quickstart*)

PanduIn mendukung dua mode *deployment* dari satu basis kode: mode *cloud* (PostgreSQL/Supabase pada Vercel) dan mode lokal satu mesin (**PGlite** *embedded* + penyimpanan lokal + mode demo) tanpa memerlukan akun *cloud* atau instalasi PostgreSQL eksternal.

```bash
# 1. Pasang dependensi (Prasyarat: Node.js 20.x/22.x LTS)
npm install

# 2. Salin konfigurasi contoh (bawaan sudah siap untuk mode lokal)
cp .env.example .env.local

# 3. Inisialisasi skema & data demo (guru, kelas, materi, dan hasil latihan)
npm run db:reset

# 4. Jalankan server pengembangan di http://localhost:3000
npm run dev
```

*Catatan: API key Google Gemini pada `.env.local` bersifat opsional karena sistem dilengkapi **Mode Cadangan** lokal untuk penyusunan draf materi.*

| Peran / Fitur | Rute | Akses Demo |
| :--- | :--- | :--- |
| **Guru Demo** | `/guru/masuk` | Klik tombol **"Masuk sebagai Guru Demo"** |
| **Siswa Demo** | `/masuk` | Kode Kelas: **`123456`**, Nama: **`Budi`** |
| **Mode *Smart TV*** | `/tv/123456` | Tampilan presentasi layar penuh kelas |
| **Instruksi Cepat** | `/guru/instruksi-cepat` | Jembatan instruksi visual kelas untuk guru |

---

## Pengujian & Kualitas Sistem

- **Pengujian Otomatis (308 *Unit Tests*):** Validasi skema data, isolasi data guru, *pipeline* AI, *caching*, *fallback* PGlite, dan aturan R1–R7 melalui Vitest (`npm run test` dan `npm run check`).
- **Audit Google Lighthouse (v13.6.0):** Skor **Accessibility 90–100** dan **SEO 100** pada halaman inti (Beranda, Ruang Belajar Siswa, *Dashboard* Guru, dan Mode Presentasi *Smart TV*).

---

## Tim Pengembang & Lisensi

**Tim Fomo — D4 Teknologi Rekayasa Perangkat Lunak, Politeknik Negeri Madiun (2026)**
- Ardhana Syah Hidayat (244311037)
- Irham Najib Azimul Qowi (244311045)
- Alivia Rizka Wardani (244311035)
- Heksa Abdillah Al Ghofar (264311044)

Dirilis di bawah lisensi **MIT**. Aset piktogram menggunakan [ARASAAC](https://arasaac.org) ([CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)) serta merujuk pada kamus resmi **SIBI** Kemendikbud.
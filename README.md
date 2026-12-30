# 🎓 AsistenGuru — Ruang Kerja KBM Digital

<img width="682" height="342" alt="Screenshot 2026-12-30 092829" src="https://github.com/user-attachments/assets/09ac3086-cf6f-4394-9a83-b24e849643e0" />


> Asisten pribadi guru untuk mengelola seluruh aktivitas Kelas Belajar Mengajar (KBM) harian: RPP, absensi, kuis, jadwal, penilaian, dan catatan — dalam satu dashboard terintegrasi.

🔗 **Live Demo:** https://novri3h.github.io/AsistenGuru/
📦 **Repo:** https://github.com/novri3h/AsistenGuru

## 📌 Tentang Proyek

**AsistenGuru** adalah web app "ruang kerja digital" yang dirancang khusus untuk membantu guru mengelola aktivitas mengajar sehari-hari. Aplikasi ini berfokus pada **produktivitas guru** dengan fitur auto-save, dark mode, backup/restore data, dan dashboard yang menampilkan seluruh informasi penting dalam satu layar.

- **Nama Aplikasi:** AsistenGuru
- **Subtitle:** Ruang Kerja KBM
- **Tagline:** *"Selamat Pagi, Bapak/Ibu Guru! 👋 — Semua perubahan Anda tersimpan otomatis di perangkat ini."*
- **Target:** Guru SMP & SMA (terlihat dari contoh: Kelas 7A, Kelas 10 IPA 1)
- **Prinsip:** Offline-first, auto-save, dark mode default, ringan.

## 🧭 Navigasi Aplikasi (Sidebar)

### Menu Utama
| Ikon | Menu | Fungsi |
|---|---|---|
| 🏠 | **Dashboard Harian** | Ringkasan aktivitas hari ini (aktif) |
| 👥 | **Kelas & Siswa** | Kelola daftar kelas dan data siswa |
| 📅 | **Jadwal Mengajar** | Atur jadwal pelajaran mingguan |
| 📋 | **Absensi & Jurnal** | Input kehadiran & jurnal mengajar |
| 📊 | **Penilaian & Rubrik** | Kelola nilai & rubrik penilaian |

### Perangkat & Alat
| Ikon | Menu | Fungsi |
|---|---|---|
| 📄 | **Generator RPP / Modul** | Buat RPP & modul ajar instan |
| 📚 | **Bank Soal & Kuis** | Kelola bank soal untuk kuis/ujian |
| 🔧 | **Alat Bantu Kelas** | Tools pendukung saat mengajar |

### Panel Bawah Sidebar
| Elemen | Fungsi |
|---|---|
| 🟢 **Tersimpan otomatis** — Terakhir: 09.22.41 | Indikator auto-save dengan timestamp |
| 🌙 **Mode Terang** (toggle) | Switch dark/light mode |
| 💾 **Cadangkan** | Backup data ke file |
| 📤 **Pulihkan** | Restore data dari file backup |
| 🔄 **Reset Data Contoh** | Kembalikan ke data demo |

## 📊 Dashboard Harian

### 🔝 Header
- **Sapaan:** "Selamat Pagi, Bapak/Ibu Guru! 👋"
- **Tanggal:** Rabu, 30 Desember 2026 (badge hijau di kanan atas)
- **Subtitle:** "Semua perubahan Anda tersimpan otomatis di perangkat ini."

### ⚡ Quick Actions (4 Kartu Aksi Cepat)

| Kartu | Ikon | Judul | Subtitle |
|---|---|---|---|
| 1 | 📄 | **Buat RPP** | Modul ajar instan |
| 2 | ☑️ | **Input Absensi** | Jurnal & kehadiran |
| 3 | ✨ | **Buat Kuis** | Bank soal & LKS |
| 4 | 🔀 | **Acak Kelompok** | Timer & picker |

### 📈 Kartu Metrik (4 KPI)

| Kartu | Nilai | Keterangan |
|---|---|---|
| **Total Kelas** | **2** | Jumlah kelas yang diampu |
| **Total Siswa** | **13** | Total siswa dari semua kelas |
| **Rata-rata Kehadiran** | **71%** | Warna hijau (indikator sehat) |
| **Tugas Belum Diperiksa** | **2** | Warna oranye (peringatan) |

### 🕐 Jadwal Mengajar Hari Ini

Header: "🕐 Jadwal Mengajar Hari Ini" + badge hari `Rabu` + link `Kelola Jadwal`

| Waktu | Mata Pelajaran | Ruang / Kegiatan | Status |
|---|---|---|---|
| **07:15 – 08:45** | **Kelas 7A — Matematika** | Ruang: R.7A • Ulangan Harian / Kuis | 🔘 **Selesai** (badge abu-abu) |
| **09:00 – 10:30** | **Kelas 10 IPA 1 — Fisika** | Ruang: Lab Fisika • Diskusi kelompok | 🟢 **Berlangsung** (badge hijau) |

### ✅ Daftar Tugas & Koreksi

Header: "📋 Daftar Tugas & Koreksi" + tombol `+ Tambah`

| No | Tugas | Status | Aksi |
|---|---|---|---|
| 1 | Koreksi Tugas 1 Kelas 7A | ⬜ Belum | 🗑️ Hapus |
| 2 | Siapkan LKPD Praktikum Fisika | ⬜ Belum | 🗑️ Hapus |
| 3 | ~~Input nilai Ulangan Harian 1~~ | ✅ Selesai (dicoret) | 🗑️ Hapus |

### 📝 Catatan Cepat

Header: "📋 Catatan Cepat" + badge `Auto-save aktif`

Isi catatan (contoh):
- Siapkan lembar soal remedial untuk Kelas 7A.
- Cek alat praktikum jangka sorong untuk 10 IPA 1.
- Rapat koordinasi guru hari Jumat jam 13.30.

> Panel catatan berupa textarea besar dengan auto-save — guru bisa mengetik catatan cepat kapan saja.

## ✨ Fitur Unggulan

1. **Dashboard Terintegrasi** — Semua informasi penting (jadwal, tugas, catatan, metrik) dalam satu layar.
2. **Auto-Save Real-time** — Setiap perubahan tersimpan otomatis dengan timestamp (contoh: "Terakhir: 09.22.41").
3. **Quick Actions** — 4 tombol aksi cepat untuk tugas paling sering dilakukan guru.
4. **Jadwal Harian Dinamis** — Menampilkan jadwal hari ini dengan status real-time (Selesai / Berlangsung / Mendatang).
5. **Daftar Tugas & Koreksi** — Checklist interaktif dengan status selesai/belum.
6. **Catatan Cepat** — Notepad mini dengan auto-save untuk catatan spontan.
7. **Backup & Restore** — Amankan data lewat ekspor/impor file JSON.
8. **Dark Mode Default** — Nyaman untuk mata, dengan toggle ke Mode Terang.
9. **Reset Data Contoh** — Kembalikan ke data demo untuk eksplorasi.
10. **Offline-First** — Data tersimpan di `localStorage`, tidak butuh server.

## 🎨 Desain UI/UX

### Palet Warna (Dark Mode)
| Elemen | Warna |
|---|---|
| Background utama | `#0a0f1e` (biru-hitam gelap) |
| Panel/kartu | `#111827` (slate gelap) |
| Border | `#1f2937` (slate) |
| Aksen primer | `#10b981` (emerald hijau) |
| Aksen sekunder | `#3b82f6` (biru) |
| Peringatan | `#f59e0b` (amber/oranye) |
| Teks primer | `#f9fafb` (putih) |
| Teks sekunder | `#9ca3af` (abu-abu) |

### Gaya Visual
- **Tema:** Dark mode profesional, mirip dashboard SaaS modern
- **Layout:** Sidebar kiri (240px) + konten utama fleksibel
- **Kartu:** Rounded corners (~12px), border tipis, shadow halus
- **Tipografi:** Sans-serif modern (Inter / system-ui)
- **Ikon:** Emoji + outline icons (Feather/Lucide style)
- **Responsif:** Sidebar bisa di-collapse di mobile

## 🛠️ Tech Stack
- **HTML5** + **CSS3** (custom properties untuk theming)
- **JavaScript** vanilla atau framework (React/Vue)
- **Penyimpanan:** `localStorage` / `IndexedDB` untuk auto-save
- **Backup/Restore:** File API (export/import JSON)
- **Ikon:** Lucide Icons / Feather Icons / Emoji native
- **Hosting:** GitHub Pages


## 🚀 Cara Menggunakan

1. Buka aplikasi di browser
2. Atur **kelas & siswa** di menu sidebar
3. Lihat **Dashboard Harian** untuk ringkasan hari ini
4. Gunakan **Quick Actions** untuk tugas cepat (Buat RPP, Input Absensi, Buat Kuis, Acak Kelompok)
5. Tambahkan **Jadwal Mengajar** mingguan
6. Kelola **Daftar Tugas & Koreksi** sebagai checklist harian
7. Tulis **Catatan Cepat** kapan saja (auto-save aktif)
8. Rutin **Cadangkan** data untuk keamanan
9. Toggle **Mode Terang** jika diperlukan

## 🎯 Target Pengguna

- 👨‍🏫 Guru SMP & SMA (multi-kelas)
- 👩‍🏫 Wali kelas yang butuh rekap absensi & jurnal
- 🏫 Koordinator kurikulum untuk monitoring KBM

## MIT License
[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)

<div align="center">

# 🎵 Zetharics

**Real-Time Floating Lyrics Overlay & Now Playing Widget untuk Desktop & Streaming (OBS / TikTok Studio)**

[![Version](https://img.shields.io/badge/version-2.0.0-eb0000?style=for-the-badge)](https://github.com/zettadez/zetharics)
[![Electron](https://img.shields.io/badge/Electron-Desktop-1b0608?style=for-the-badge&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-2a0a0d?style=for-the-badge)](#pemutar-musik-yang-didukung)
[![OBS Ready](https://img.shields.io/badge/OBS-Browser%20Source-eb0000?style=for-the-badge&logo=obsstudio&logoColor=white)](#integrasi-obs--tiktok-live-studio)

*Tampilkan lirik tersinkronisasi per kata dengan efek **Torn Notes**, **Apple Music**, dan **Tilt 3D**, lengkap dengan kontrol pemutar musik langsung dari layar Anda.*

[Fitur Utama](#-fitur-utama) • [Instalasi](#-instalasi--cara-menjalankan) • [Cara Penggunaan](#-panduan-penggunaan) • [Integrasi OBS](#-integrasi-obs--tiktok-live-studio) • [Shortcut](#-shortcut-keyboard)

</div>

---

## 🖼️ Pratinjau Aplikasi

> 💡 *Tips: Ganti tautan gambar di bawah dengan tangkapan layar aplikasi Anda (simpan di folder `assets/`).*

| Dashboard & Live Preview | Overlay Now Playing (Vinyl) |
| :---: | :---: |
| ![Dashboard Preview](assets/preview-dashboard.png) | ![Overlay Preview](assets/preview-overlay.png) |

---

## ✨ Fitur Utama

### 🎛️ Dashboard Kontrol Modern (3-Kolom)
* **Antarmuka Dark Crimson:** Desain bersih dengan navigasi sidebar (*Lyrics*, *Overlay*, *Settings*) dan panel **Live Preview** real-time.
* **Kontrol Pemutar Terintegrasi:** Tombol *Previous*, *Play/Pause*, dan *Next* langsung di header dashboard serta di mode *Fullscreen*.
* **Pencarian Pengaturan & Dual Bahasa:** Filter pengaturan secara instan melalui kolom *Search* dan dukungan penuh bahasa **English (EN)** & **Indonesia (ID)**.
* **Edit Lirik Manual:** Sunting stempel waktu LRC (`[mm:ss.xx]`) secara manual dan simpan ke *cache* lokal, atau ambil ulang otomatis dari **LRCLIB**.

### 📝 Animasi Lirik & Efek Visual
* **Torn Notes (Word-by-Word):** Efek stiker sobekan kertas putih yang muncul **satu kata demi satu kata** mengikuti vokal (mendukung mode **60 fps** halus dan *stop-motion*).
* **10+ Preset Gaya Lirik:** *Torn Notes*, *Apple Music*, *Glow Scale*, *Smooth Bounce*, *Slide Fade*, *Cartoon*, *Neon Cyberpunk*, *Retro Arcade*, *Karaoke/Subtitle*, dan *Elegant Serif*.
* **Tilt 3D (GPU Transform):** Atur kemiringan kiri/kanan (*Tilt Y*), atas/bawah (*Tilt X*), dan tingkat *Perspective* secara bebas.
* **Idle & Drift Motion:** Tambahkan gerakan melayang (*Float*, *Pulse*, *Sway*), arah gerak (*Up/Down/Left/Right*), serta mode **Follow Beat**.
* **Sinkronisasi Presisi:** Slider **Lyrics Offset** (`-5s` hingga `+5s`) untuk menyelaraskan lirik secara instan.

### 💿 Overlay Now Playing & Mode Fullscreen
* **4 Layout Now Playing:** *Vinyl* (piringan hitam berputar di balik cover album), *Compact*, *Minimal*, dan *Apple Bar*.
* **Kustomisasi Jendela:** Opsi *Flip Left/Right*, *No Box* (transparan tanpa kotak), *Window Click-Through* (tembus klik untuk gaming), dan *Always on Top*.
* **Mode Fullscreen Artwork + Lirik:** Tampilan layar penuh ala Apple Music lengkap dengan *seek bar* interaktif, latar warna dinamis mengikuti cover album, dan klik baris lirik untuk melompat ke detik tertentu.
* **Branding Badge:** Tampilkan *watermark* atau *handle* channel Anda di pojok layar.

---

## 🎧 Pemutar Musik yang Didukung

| Sistem Operasi | Pemutar Musik / Sumber |
| :--- | :--- |
| **macOS** | Spotify, Apple Music, YouTube & YouTube Music (Google Chrome, Brave, Microsoft Edge, Arc) |
| **Windows** | Semua pemutar yang mendukung **Windows GSMTC** (Spotify, Apple Music, YouTube di Browser, dll.) |

---

## 🚀 Instalasi & Cara Menjalankan

### Prasyarat
* [Node.js](https://nodejs.org/) (disarankan versi 18 ke atas)
* `npm` (sudah termasuk dalam instalasi Node.js)

### Langkah Instalasi

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/zettadez/zetharics.git
   cd zetharics
   ```

2. **Pasang seluruh dependensi:**
   ```bash
   npm install
   ```

3. **Jalankan aplikasi:**
   ```bash
   npm start
   ```

---

## 📖 Panduan Penggunaan

1. **Putar Lagu:** Buka Spotify, Apple Music, atau YouTube/YouTube Music lalu putar lagu apa saja. Zetharics akan otomatis mendeteksi judul, artis, cover album, dan mengambil lirik tersinkronisasi dari LRCLIB.
2. **Atur Gaya Lirik:**
   * Buka tab **Lyrics** di sidebar kiri.
   * Pilih animasi favorit (misalnya **Torn Notes**), lalu aktifkan sakelar **Word** agar kata muncul satu per satu.
   * Geser slider **Tilt 3D** jika ingin memberikan efek perspektif miring.
3. **Aktifkan Jendela Overlay:**
   * Gunakan sakelar **Lyrics window** di kanan atas header untuk menampilkan/menyembunyikan jendela lirik mengambang.
   * Buka tab **Overlay → Now Playing**, lalu aktifkan **Show overlay window** untuk memunculkan widget *Vinyl* terpisah.
4. **Edit Lirik Kustom:**
   * Jika lirik kurang pas atau belum tersedia, klik tombol **Edit Lyrics**, tempel/ubah format `[mm:ss.xx] Teks lirik`, lalu klik **Save Lyrics**.

---

## 🎥 Integrasi OBS / TikTok Live Studio

Zetharics menjalankan server lokal bawaan pada port **`3939`** yang tersinkronisasi *real-time* via WebSocket:

1. Buka **OBS Studio** atau **TikTok Live Studio**.
2. Tambahkan sumber baru berjenis **Browser Source**.
3. Masukkan salah satu URL berikut (bisa langsung disalin dari tombol **Copy link** di tab *Overlay*):
   * **Overlay Lirik:**
     ```text
     http://localhost:3939/obs?mode=obs
     ```
     *(Ukuran disarankan: `800 × 450`)*
   * **Overlay Now Playing (Vinyl):**
     ```text
     http://localhost:3939/obs/nowplaying.html?mode=obs
     ```
     *(Ukuran disarankan: `560 × 220`)*
4. Centang **Refresh browser when scene becomes active** (opsional) dan klik **OK**.

---

## ⌨️ Shortcut Keyboard

| Shortcut (macOS / Windows) | Fungsi |
| :--- | :--- |
| `Cmd / Ctrl + Shift + H` | Tampilkan / Sembunyikan Jendela Lirik |
| `Cmd / Ctrl + Shift + F` | Masuk / Keluar Mode Fullscreen Artwork + Lirik |
| `Cmd / Ctrl + Shift + T` | Aktifkan / Matikan Mode Click-Through (Gaming Mode) |
| `Cmd / Ctrl + Shift + A` | Aktifkan / Matikan Always on Top |
| `Cmd / Ctrl + Shift + ←` | Percepat Lirik (`-0.10s`) |
| `Cmd / Ctrl + Shift + →` | Perlambat Lirik (`+0.10s`) |
| `Esc` | Keluar dari Mode Fullscreen |

---

## 📁 Struktur Proyek

```text
zetharics/
├── main.js                 # Proses utama Electron, Tray, IPC, & Server OBS (:3939)
├── preload.js              # Bridge aman antara main process dan renderer
├── media-poller-mac.js     # Pembaca status media & volume di macOS (JXA)
├── media-control-mac.js    # Pengendali playback (Play/Pause/Next/Prev/Seek) macOS
├── media-poller.ps1        # Pembaca status media Windows (GSMTC)
├── media-control.ps1       # Pengendali playback Windows (GSMTC)
├── package.json            # Konfigurasi proyek & build
└── renderer/
    ├── dashboard.html/css/js  # Antarmuka Dashboard 3-kolom & Live Preview
    ├── index.html/css/js      # Jendela Floating Lyrics & Mode Fullscreen
    └── nowplaying.html        # Jendela Overlay Now Playing (Vinyl / OBS)
```

---

## 🤝 Kontribusi & Lisensi

Kontribusi, laporan *bug*, dan saran fitur sangat terbuka melalui *Issues* atau *Pull Request*.

<div align="center">
  Dibuat dengan ❤️ oleh <strong>zettadez</strong> • © 2026 Zetharics
</div>

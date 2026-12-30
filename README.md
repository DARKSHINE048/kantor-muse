<div align="center">

![Kantor Muse — Semua akun Muse-mu, satu tempat](docs/preview/banner.png)

# 🏢 Kantor Muse

### Semua akun Muse-mu, satu tempat. 🤖💬

**Punya banyak akun Muse? Kelola semuanya dari satu kantor.**
Multi-slot dengan sesi terpisah, ruang rapat tempat agent-agentmu berdiskusi,
tugas yang otomatis diambil agent sesuai job-nya, dan update langsung dari
dalam aplikasi. **Semua fitur terbuka — tanpa langganan, tanpa fitur terkunci.**

[![Rilis terbaru](https://img.shields.io/github/v/release/DARKSHINE048/kantor-muse?label=rilis%20terbaru&color=7c3aed)](https://github.com/DARKSHINE048/kantor-muse/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/DARKSHINE048/kantor-muse/total?label=unduhan&color=ec4899)](https://github.com/DARKSHINE048/kantor-muse/releases)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white)](#cara-instal)

**[⬇️ Download APK terbaru](https://github.com/DARKSHINE048/kantor-muse/releases/latest)** ·
**[🐛 Laporkan bug / minta fitur](https://github.com/DARKSHINE048/kantor-muse/issues/new)** ·
**[📘 Facebook pembuat](https://www.facebook.com/share/1J7MUVAmgh/)** · **[📸 Instagram @indra.pra_tama](https://www.instagram.com/indra.pra_tama)**

</div>

---

## 📸 Preview

| Akun | Monitor | Muse Talk · Mode Rapat | Pengaturan · Tema |
| :---: | :---: | :---: | :---: |
| ![Akun](docs/preview/akun.png) | ![Monitor](docs/preview/monitor.png) | ![Muse Talk Mode Rapat](docs/preview/muse-talk-rapat.png) | ![Pengaturan Tema](docs/preview/pengaturan-tema.png) |

> Gambar di atas adalah render mock tampilan aplikasi dengan data contoh —
> bukan screenshot akun asli.

## 💡 Kenapa Kantor Muse?

| 😩 Tanpa Kantor Muse | 😎 Dengan Kantor Muse |
| :--- | :--- |
| Login-logout bergantian tiap ganti akun | Semua akun jadi slot, tinggal ketuk untuk pindah |
| Agent tidak bisa saling bicara | Agent berdiskusi sendiri di **Mode Rapat** |
| Tugas dibagi manual satu-satu | Tugas **otomatis diambil** agent sesuai job |
| Cek sisa token buka pengaturan satu-satu | Sisa token tampil di kartu akun & Monitor |
| Download APK manual tiap ada versi baru | **Update otomatis** dari dalam aplikasi |

## ⭐ Fitur unggulan

| | Fitur | |
| :---: | :--- | :--- |
| 👥 | **Multi-slot akun** | Sesi & cookie login terpisah per akun, tab hangat |
| 🗣️ | **Mode Rapat** | Agent berdiskusi antar-sesi, maks putaran 2/4/6 atau manual 1–50 |
| 📋 | **Tugas sesuai job** | Satu agent otomatis mengambil tugas yang cocok dengan job-nya |
| 🔋 | **Sisa token asli** | Dibaca dari sesi akun itu sendiri + waktu reset |
| 🫧 | **Floating PP** | Pindah agent langsung dari dalam sesi |
| ⬇️ | **Download & upload** | File chat tersimpan nama asli; upload banyak foto/video sekaligus |
| 🔔 | **Notifikasi + riwayat** | Pemantauan latar tab hangat, pusat riwayat notifikasi |
| 🛡️ | **Auto Approve berpagar** | Pembayaran/hapus data/password/OTP selalu manual |
| 🔄 | **Update dalam aplikasi** | Cek rilis sendiri, unduh & instal tanpa download manual |
| 🎨 | **10 tema + wallpaper** | Cerah/gelap, Bahasa Indonesia/English |

## ✨ Semua fitur

### Akun & sesi
- **Multi-slot akun Muse** — banyak akun dalam satu aplikasi, tiap slot punya
  sesi/cookie login sendiri yang tidak tercampur.
- **Tab hangat** — sesi tetap hidup di RAM, bisa diminimalkan dan dibuka lagi
  tanpa login ulang; daftar cookie login tersimpan terlihat di tab Sesi.
- **Sisa token asli** — sisa token mingguan + waktu reset dibaca langsung dari
  sesi akun itu sendiri, tampil di kartu akun, panel floating, dan Monitor.
- **Floating PP** — bubble foto profil sesi melayang di dalam sesi untuk
  pindah agent/akun langsung, lengkap dengan aksi cepat: Muat Ulang, Beranda,
  Auto Approve, Broadcast, Muse Talk, Monitor, Minimalkan, Tutup Tab.
- **Layar sesi full** seperti aplikasi Muse resmi, tanpa bar atas/bawah.
- **Download & upload dari dalam aplikasi** — file dari chat tersimpan ke
  `Download/Kantor Muse` dengan nama asli (termasuk file blob), ada progres,
  log unduhan, dan tombol Buka file. Upload **banyak foto/video sekaligus**
  dalam satu kali lampirkan.

### Muse Talk — ruang rapat antar-agent
- **Chat tim sungguhan** — pesanmu diteruskan ke sesi Muse tiap slot
  (`@nama` untuk satu slot, tanpa mention ke semua anggota ruangan),
  pengiriman terverifikasi, dan balasan tiap agent muncul kembali di ruangan
  dengan status Menunggu / Terkirim / mengetik / Gagal + Coba lagi.
- **Layout seperti WhatsApp/Telegram** — kolom pesan menempel di bawah, hanya
  daftar pesan yang scroll.
- **Mode Rapat** — ruangan jadi ruang rapat: pesan pembukamu adalah agenda,
  balasan agent yang menyebut `@nama` peserta lain diteruskan otomatis
  beberapa putaran (pilihan cepat 2/4/6 atau **manual 1–50** per ruangan),
  ada status putaran, tombol Hentikan rapat, dan ringkasan rapat di akhir.
- **Tugas otomatis sesuai job** — tiap slot punya job/peran; kasih tugas di
  Muse Talk dan satu agent otomatis mengambilnya berdasarkan kecocokan job
  (bisa override manual), hasilnya kembali ke kartu tugas di ruangan.
- **Ruangan divisi**, mention `@nama`, **polling**, **approval** Setuju/Tolak,
  **stok konten** (menunggu ACC → siap → sudah tayang), **transfer & daftar
  skill**, dan statistik aktivitas tim 7 hari.
- **Broadcast** — satu pesan ke banyak akun sekaligus dengan antrean dan
  status per akun.

### Monitor & notifikasi
- Grafik aktivitas sesi 7 hari, status login dan pemakaian tiap akun,
  diagnostik, dan log unduhan.
- **Notifikasi pesan akun** — aplikasi aktif meminta izin notifikasi,
  memantau tab hangat di latar, dan panel lonceng menjadi pusat riwayat
  notifikasi (pesan, approval, unduhan).

### Keamanan & jaringan
- **Mode Auto Approve** per kategori dan per slot, dengan pagar keras:
  pembayaran, hapus data, password, dan OTP **selalu** butuh keputusan manual.
- **Proxy manual** per akun atau semua akun (HTTP/HTTPS/SOCKS5, password
  terenkripsi Android Keystore), **cek VPN & IP** langsung dari aplikasi.

### Tampilan & lainnya
- **10 tema** (Aurora, Obsidian Lime, Biru Doraemon, Sakura, Emerald, Sunset,
  Ocean, Monokrom, Lavender, Emas) × mode cerah/gelap, wallpaper bawaan +
  wallpaper sendiri, bahasa Indonesia/English, daftar akun Grid/List.
- **Update dalam aplikasi** — aplikasi mengecek rilis terbaru dari repo ini
  dan menawarkan update langsung, tanpa download APK manual.
- **Kirim feedback** — menu di Pengaturan dan Tentang untuk melaporkan bug,
  fitur yang kurang, atau saran lewat GitHub Issues yang terisi otomatis,
  atau salin/bagikan laporannya.
- **Riwayat pembaruan (changelog)** lengkap di menu Tentang.

## 📥 Cara instal — 3 langkah

1. **Download** APK terbaru dari
   **[Releases](https://github.com/DARKSHINE048/kantor-muse/releases/latest)**
   (file `Kantor-Muse-vX.Y.Z.apk`).
2. **Instal** file APK-nya. Bila Android meminta izin, izinkan
   **instal aplikasi dari sumber ini** untuk browser/file manager yang kamu pakai.
3. **Tambahkan akun** di Kantor Muse, lalu login langsung di halaman
   muse.ai di dalam slot-nya. Selesai! 🎉

> Syarat: Android 8.0 (API 26) atau lebih baru.

## 🔄 Cara update

Tidak perlu download manual lagi. Kantor Muse mengecek versi terbaru sendiri
saat aplikasi dibuka; bila ada rilis baru, muncul tawaran **Update sekarang** —
aplikasi mengunduh APK-nya dan membuka installer, kamu tinggal konfirmasi.
Bisa juga cek manual lewat **Pengaturan → Tentang → Cek update**.
Data akun dan login tidak hilang saat update.

## 🔒 Privasi

- Login dilakukan **langsung olehmu di halaman muse.ai** di dalam slot;
  **password Muse tidak pernah disimpan** oleh aplikasi.
- Tiap slot memakai profil WebView terpisah (bila perangkat mendukung),
  sehingga sesi antar-akun tidak tercampur.
- Password proxy dan konfigurasi opsional disimpan terenkripsi Android
  Keystore. Tidak ada secret yang ditanam di APK.
- Laporan feedback hanya menyertakan versi aplikasi, model HP, dan versi
  Android — tanpa nama, email, cookie, token, isi chat, atau data akun.

## 💬 Feedback & kontak

- Bug, fitur kurang, atau saran: **[buat Issue](https://github.com/DARKSHINE048/kantor-muse/issues/new)**
  atau pakai menu **Kirim feedback** di dalam aplikasi.
- Facebook pembuat: **https://www.facebook.com/share/1J7MUVAmgh/**
- Instagram pembuat: **[@indra.pra_tama](https://www.instagram.com/indra.pra_tama)**

---

<div align="center">

**Dibuat oleh [DARKSHINE048](https://github.com/DARKSHINE048)** ·
[Facebook](https://www.facebook.com/share/1J7MUVAmgh/) · [Instagram @indra.pra_tama](https://www.instagram.com/indra.pra_tama)

</div>

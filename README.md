<p align="center">
  <img src="docs/readme/readme-banner.svg" alt="Banner Game 2.0" width="100%" />
</p>

<h1 align="center">Game 2.0, Tycoon Farm Simulator</h1>

<p align="center">
  <strong>Versi pendahulu game simulasi kebun berbasis web dengan Phaser 3.</strong><br>
  <em>Status arsip versi lama. Demo repo penerusnya tidak ditempel di sini.</em>
</p>

## Konteks

Halaman utama repo ini berjudul Tycoon 2.0 Advanced Farm Simulator. Antarmukanya menyediakan navigasi Shop, My Garden, dan Sell Market, penunjuk koin, hotbar, modal toko benih, dan modal pasar untuk menjual seluruh inventaris. Repo ini disimpan sebagai arsip iterasi sebelum versi farm berikutnya, jadi tampilannya adalah potret masa itu.

## Struktur Permainan

Script yang dimuat `index.html` menunjukkan pembagian modulnya:

- `js/core/` untuk SignalBus dan EconomyManager.
- `js/data/SeedData.js` untuk data benih.
- `js/entities/` untuk Player dan Crop.
- `js/scenes/` untuk BootScene, FarmScene, ShopScene, dan MarketScene.
- `js/ui/UIManager.js` untuk lapisan antarmuka HTML di atas canvas.
- `js/main.js` sebagai titik masuk, dengan Phaser 3.60.0 dimuat dari CDN.

Di root `js/` juga ada file lama seperti GameScene.js, PalmTree.js, dan duplikat beberapa modul. Itu sisa iterasi sebelumnya dan tidak semuanya dimuat halaman utama.

## Menjalankan Lokal

Prasyarat: browser modern dan koneksi internet untuk memuat Phaser dari CDN. Karena script dimuat sebagai file terpisah, jalankan lewat server lokal sederhana, bukan membuka file langsung.

```bash
git clone https://github.com/RahmannCH/Game-2.0.git
cd Game-2.0
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000` di browser. Dijalankan ulang pada 27 Desember 2026 dari server lokal: Phaser 3.60.0 termuat dari CDN, canvas kebun tampil, modal Seed Shop dan Sell Market terbuka, dan tidak ada error halaman pada console selain satu 404 aset. Itu bukti layar awal dan modalnya jalan, bukan bukti seluruh loop tanam panen jual sudah teruji tuntas.

<p align="center">
  <img src="docs/readme/01-kebun.svg" alt="Kebun Game 2.0" width="100%" />
</p>

*Layar kebun dari server lokal repo ini: grid lahan, pemain, hotbar benih, dan 500 koin awal.*

<p align="center">
  <img src="docs/readme/02-toko-benih.svg" alt="Toko benih Game 2.0" width="100%" />
</p>

*Modal Seed Shop dengan lima benih, waktu tumbuh, dan harga koin.*

<p align="center">
  <img src="docs/readme/03-pasar.svg" alt="Pasar Game 2.0" width="100%" />
</p>

*Modal Sell Market saat belum ada tanaman yang bisa dijual.*

<p align="center">
  <img src="docs/readme/04-mobile.svg" alt="Game 2.0 di layar mobile" width="100%" />
</p>

*Tampilan 390 piksel. Tombol Sell Market terpotong di kanan pada lebar ini, itu keadaan arsip apa adanya.*

## Struktur Direktori

```text
Game-2.0/
├── index.html        # Halaman utama dan lapisan UI
├── style.css         # Gaya root
├── css/              # Gaya tambahan yang dimuat halaman
├── js/               # Modul core, data, entities, scenes, ui, plus file iterasi lama
├── player_spritesheet.png.png
└── *.wav             # Aset audio beserta file .import Godot
```

File `.import` dan aset audio adalah sisa perpindahan antar engine pada masa eksperimen.

## Status dan Batasan

- Status: arsip versi pendahulu, tidak dikembangkan lagi di repo ini.
- Tidak ada demo terpetakan untuk repo ini. Tautan demo versi penerus sengaja tidak dipasang agar tidak menyesatkan.
- Phaser dimuat dari CDN, jadi tanpa internet halaman tidak berjalan penuh.
- Pada lebar mobile 390 piksel tombol Sell Market terpotong di kanan, seperti terlihat pada screenshot mobile.
- Provenance sprite dan audio belum diaudit, jadi lisensi belum ditetapkan.

## Lisensi

Belum ditetapkan, menunggu audit provenance aset dan keputusan pemilik repo.

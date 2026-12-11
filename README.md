# Sniper Arena

Game tembak 3D bergelombang (wave survival) dalam **satu file HTML**. Dimainkan langsung di browser, di HP (layar sentuh) maupun laptop (keyboard, mouse, atau kontroler). Dibuat dengan [three.js](https://threejs.org/) r128.

**Bertahanlah selama mungkin** dari gelombang musuh, bos, hantu, bencana alam, dan cuaca ekstrem, sambil mencari senjata dan perlengkapan di peta.

## Cara main

1. Buka `index.html` di browser (Chrome disarankan). Butuh internet karena three.js dimuat dari CDN.
2. Pilih **tingkat kesulitan** (Mudah / Normal / Susah) dan **mode**: **SOLO** atau **REKAN AI** (pilih sampai 3 rekan dengan tombol tambah, lalu tekan **MULAI**).
3. Bertahan hidup. Kamu mulai hanya dengan **Pisau** dan **Busur** (panah tak terbatas). Cari senjata lain di peta atau beli di toko dengan koin.

## Fitur

- **Dunia:** pohon, semak, danau, genangan, dan bangunan yang bisa dimasuki (2–3 lantai, tangga, pintu, jendela, pagar bergerbang, serta menara 10 lantai).
- **Cuaca dan waktu:** siang-malam, hujan, badai petir, salju, kabut, dan malam Jumat (bulan merah, kabut tebal).
- **Bencana:** tornado, kebakaran hutan, banjir bandang, dan badai. Ada peringatan 10 detik sebelumnya dan notifikasi saat akan berhenti. Berlindunglah di dalam bangunan.
- **Musuh:** dibedakan menurut waktu. Bos muncul tiap 5 gelombang.
  - Siang: zombie, monster, elang, buaya, ular, singa, harimau, beruang. Bos: Raksasa Batu, Berserk Zombie, Berserk Monster.
  - Malam: kuntilanak, pocong, bayangan putih, Banaspati (bola api terbang yang melempar api dan bisa membakar semak atau pohon di sekitar, kecil dan tidak menyebar), serigala, manusia serigala. Bos: Gendruwo dan Alfa Manusia Serigala.
  - Siang dan malam: alien, robot, Mecha Robot, drone, Laser Robot. Bos: Mecha Drone, UFO, Penyihir, Titan Mecha Robot.
  - Hantu = kuntilanak, pocong, bayangan putih, Banaspati, gendruwo. Makhluk malam = hantu + serigala + manusia serigala.
  - Binatang = kelinci, elang, buaya, ular, singa, harimau, beruang, serigala, dan binatang jinak.
- **Misi sampingan:** generator, jimat, tong meledak, buru hantu, dan buru mesin. Lokasinya ditandai di peta radar.
- **Perlengkapan (4 jenis, level 1–3, tiap pungutan menaikkan 1 level):**
  - Shoes: kecepatan +10% / +25% / +50%.
  - Vest: damage musuh ke badan dan bencana -10% / -25% / -50%.
  - Helm: damage musuh ke kepala -10% / -25% / -50%, waktu reload -10% / -25% / -50%.
  - Glasses: bidikan dan goyangan -10% / -25% / -50%; level 2 sedikit auto aim, level 3 auto aim.
  - Ikon dan levelnya tampil di kanan bawah, di bawah tombol isi ulang. Medkit memulihkan 50% nyawa.
- **Rekan AI (maks 3, tiap tipe sekali):**

| Tipe | Peran | Kelebihan | Kelemahan |
|---|---|---|---|
| BUTO | Raksasa hijau bercelana pendek | Darah 250%, gerak, serangan, dan damage hanya 40%. Paling diincar setelah BUNGLO yang berubah (di atas Rambo) | Tidak bisa melawan musuh jarak jauh |
| ALAP | Elang emas | Tombol kemampuan (bersama BUNGLO): pusaran angin 10 detik radius 13 m, musuh terdorong keluar dan yang mencoba masuk kehilangan 5% dari darahnya yang tersisa per detik. Cooldown 120 detik (berkurang Helm) | Darah 80%, hanya diserang musuh jarak jauh dan terbang |
| GEMINI | Kembaran pemain | Memanah (reload 3x lebih lama), mengerjakan misi: genset, jimat, tong | Bisa diserang, kena damage bencana, darah 100% |
| NUN | Perawat berpisau | Saat kamu diam (tidak bergerak/menyerang/terkena serangan) menyembuhkan kamu dan tim 1% per detik | Hanya jarak dekat, diincar setelah Rambo dan Rosa, darah 60% |
| KUDA | Hewan pembawa | Tambahan 5 slot senjata (total 10), tidak bisa diserang | Tidak menyerang |
| HAYHA | Sniper berpakaian hitam, 50 Cow, bersembunyi di semak saat musuh mendekat | Sangat akurat di jarak jauh | Reload lama, tidak bisa jarak dekat, darah 80% |
| DISAR | Robot anti bencana | Perahu banjir, pagar anti tornado, shield badai, anti petir, parasut otomatis; damage bencana tinggal 10% | Tidak bisa melawan musuh, darah 120% |
| RAMBO | Tentara, Remington 870 dan pentungan | Ahli jarak dekat sampai menengah, darah 150% | Lemah di jarak jauh, paling diincar musuh |
| NINJA | Pendekar pedang berpakaian merah | Tim menghilang 5 detik (cooldown 120 detik, berkurang oleh Helm) | Tidak bisa melawan musuh jarak jauh, darah 80% |
| ROSA | Pegulat berkapak besar | Damage dan darah tim naik 130% | Serangan lambat, diincar setelah Rambo, darah 125% |

  Musuh dan bencana menyerang rekan juga. Rekan yang gugur kembali setelah 30 detik. Peluru rekan tidak habis. Shoes, Vest, Helm, dan Glasses milikmu ikut menguat rekan (kecepatan, daya tahan, reload, akurasi).
- **Musuh jarak menengah dan jauh:** Laser Robot dan Alien (siang-malam); Mecha Drone, UFO, dan Penyihir kini menjadi bos.
- **Slot senjata:** maksimal 5 senjata termasuk Pisau dan Busur (10 jika membawa KUDA). Busur permanen dan tidak bisa dijual. Pisau boleh dijual. Peluru dibatasi per jenis (Pistol 250, Rifle 240, Sniper 40, Shotgun 60, MG 400), naik 4x lipat jika membawa KUDA.
- **Toko:** membuka toko otomatis menjeda game. Semua senjata, peluru, granat dan Medkit dijual dari termurah ke termahal. Setiap barang punya tombol Beli dan Jual. Jual hanya aktif untuk barang yang kamu punya, dengan harga 50% dari harga beli.
- **Granat:** dua tombol bulat kecil di kiri tombol isi ulang, dengan angka sisa granat. Granat ledak memberi damage area. Granat asap membuat musuh bingung dan tidak bisa melihat selama berada di dalam asap. Granat tersebar acak di peta. Tombol abu-abu jika kosong.
- **Saat kalah:** pilih LANJUTKAN (tetap di tempat, nyawa penuh, tapi semua senjata api, peluru, dan perlengkapan hilang) atau MULAI DARI AWAL.
- **Scope:** Assault Rifle 3x (satu tombol). Sniper 3x lalu 9x, tekan lagi untuk kembali normal. Damage semua senjata api sudah dinaikkan 150%.
- **Efek:** getaran HP saat terluka dan terkena bencana, penglihatan berkurang di asap, kabut, dan badai, bercak darah saat sekarat, kilat terang saat petir dekat.
- **Kontrol:** layar sentuh, keyboard dan mouse, serta kontroler (gamepad) USB atau Bluetooth.
- **POV:** pandangan mata atau pandangan belakang avatar (tubuh terlihat).

## Senjata

Peluru dibagi per kategori (Pistol, Assault Rifle, Sniper, Shotgun, Machine Gun). Tiap senjata punya mode tembak, kapasitas magasin, waktu reload, damage, dan jarak efektif sendiri. Di luar jarak efektif, damage berkurang.

| Kategori | Senjata | Mode tembak | Magasin | Reload | Damage | Jarak |
|---|---|---|---|---|---|---|
| Awal | Busur | 1 panah, jeda pasang 1,5 dtk | ∞ | – | Normal | Pendek–menengah |
| Jarak dekat | Pisau, Pedang, Pentungan Bisbol, Kapak Besar, Tongkat Panjang | Ayun | – | – | Normal–Sangat tinggi | Dekat |
| Pistol | Glock 17 | Semi | 17 | 1,4 dtk | Rendah | Pendek |
| | Desert Eagle | Semi | 7 | 1,9 dtk | Tinggi | Pendek–menengah |
| | USP Tactical | Semi | 12 | 1,5 dtk | Normal | Pendek–menengah |
| Assault Rifle | AK-47 | Otomatis / semi | 30 | 2,5 dtk | Tinggi | Menengah |
| | M4A1 | Otomatis / semi | 30 | 2,0 dtk | Normal | Menengah–jauh |
| | FAMAS | Burst 3 / semi | 25 | 2,2 dtk | Normal | Pendek–menengah |
| Sniper | AWP | Bolt | 5 | 2,8 dtk | Sangat tinggi | Jauh–sangat jauh |
| | Kar98k | Bolt | 5 | 3,0 dtk | Tinggi | Menengah–jauh |
| | M24 | Bolt | 5 | 2,6 dtk | Tinggi | Jauh–sangat jauh |
| | 50 Cow (.50 BMG) | Semi | 10 | 3,0 dtk | Sangat tinggi | Jauh–sangat jauh |
| Shotgun | SPAS-12 | Pump / semi | 8 | 2,6 dtk | Tinggi | Pendek |
| | Remington 870 | Pump | 6 | 2,4 dtk | Tinggi | Pendek |
| | AA-12 | Otomatis | 20 | 3,0 dtk | Normal | Pendek |
| Machine Gun | MP5 SMG | Otomatis / semi / burst | 30 | 1,9 dtk | Rendah | Pendek–menengah |
| | LMG M249 | Otomatis | 100 | 3,0 dtk | Normal | Menengah–jauh |
| | HMG M2 Browning | Otomatis | 100 | 3,0 dtk | Tinggi | Menengah–jauh |

## Kontrol

### Layar sentuh
Tombol di layar: joystick analog di kiri bawah (geser sedikit = jalan pelan, geser penuh = cepat), lompat, tembak, isi ulang, ganti senjata, scope, lari, senter, meditasi, Medkit, toko, jeda, dan mulai ulang. Geser layar untuk membidik. Ketuk teks senjata di kiri atas untuk mengganti mode tembak.

### Keyboard dan mouse

| Tombol | Fungsi |
|---|---|
| ↑ ↓ | Maju / mundur |
| ← → | Menoleh |
| Spasi | Tembak |
| Shift | Lompat |
| Z (tahan) | Lari (1,5× lebih cepat, memakai stamina) |
| C atau B (tahan) | Meditasi: memulihkan nyawa, tidak bisa bergerak atau menembak |
| R | Isi ulang |
| Q | Ganti senjata |
| 1–8 | Pilih jenis senjata (8 = Busur) |
| X | Ganti mode tembak |
| E | Scope |
| F | Senter |
| G | Granat ledak |
| Y | Granat asap |
| H | Medkit |
| T | Toko |
| V | Ganti POV (mata / tubuh) |
| M | Matikan / nyalakan suara |
| Esc atau P | Jeda |
| Roda mouse | Maju / mundur |
| Klik kiri tahan + geser | Membidik |
| Klik kanan | Tembak |

### Kontroler (gamepad)
Stik kiri jalan (LB lempar granat ledak, atau asap jika ledak habis), stik kanan membidik, **RT** tembak, **LT** scope, **A** lompat, **B** meditasi (tahan), **L3** lari (tahan), **X** isi ulang, **Y** atau D-pad kanan ganti senjata, D-pad kiri senjata sebelumnya, D-pad atas Medkit, D-pad bawah senter, **LB** granat, **RB** mode tembak, **R3** ganti POV, **Back** toko, **Start** jeda. Menu bisa dinavigasi dengan D-pad dan A.

> Kontroler hanya terdeteksi jika game dibuka langsung di browser (bukan di dalam pratinjau yang melarang akses gamepad).

## Tips bertahan

- Masuk ke dalam bangunan saat tornado, banjir, atau badai. Naik ke lantai 2 saat banjir.
- Jatuh dari ketinggian lebih dari sekitar 4 m melukai kamu.
- Setelah terluka ada jeda 1 detik sebelum luka berikutnya.
- Nyawa tidak pulih sendiri. Pakai Medkit atau meditasi.
- Lari bisa menghindari hampir semua musuh darat, tetapi stamina terbatas.
- Senter melukai hantu.

## Menjalankan secara lokal

Tidak perlu build. Unduh `index.html` lalu buka di browser, atau jalankan server sederhana:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Teknologi

- HTML, CSS, dan JavaScript dalam satu file
- [three.js](https://threejs.org/) r128 (dimuat dari cdnjs)
- WebAudio untuk suara sintetis, Vibration API dan Gamepad API untuk getaran dan kontroler

## Lisensi

Belum ditentukan. Tambahkan berkas `LICENSE` jika ingin membagikannya secara terbuka.


**Semak:** hanya muat 1 orang (pemain atau 1 rekan AI). Jika HAYHA sudah bersembunyi di semak, pemain tidak bisa masuk semak itu. DISAR memakaikan mantol pelindung saat kebakaran hutan; damage kebakaran tetap ada tetapi tinggal 10%, sama seperti bencana lain.

**Tombol informasi (i):** tombol bulat kecil di kanan atas peta. Isinya 15 slide bergambar (geser dengan ◀ ▶): kontrol, senjata, peluru & item, perlengkapan, tim AI, musuh, bos, simbol peta, misi, bencana, dan lainnya. Gambar senjata, musuh, dan rekan AI dirender dari model 3D game. Saat panel terbuka, game berhenti. Di menu pilih rekan hanya tampil nama; penjelasan lengkap ada di tombol (i).

**Misi tambahan:** naik ke lantai tertinggi tower; bunuh 3 musuh dengan senjata tertentu; jual senjata tertentu ke toko; kumpulkan 3 perlengkapan (jadi level 3). Untuk senjata dan perlengkapan, GEMINI bisa mencari dan menyerahkannya kepadamu (perlengkapan langsung terpasang); membunuh dan menjual dilakukan pemain. GEMINI diincar musuh setelah Rambo, Rosa, dan Nun. Jarak antar bencana kini 2x lebih lama.

**Batas jarak rekan AI dari pemain (meter):**

| Rekan | Jarak maks |
|---|---|
| BUTO | 16 |
| KUDA | 8 (selalu mengikuti) |
| HAYHA | 18 (hanya bersembunyi di semak dalam 20 m darinya dan dalam batas jaraknya; tanpa semak tidak bisa bersembunyi) |
| DISAR | 8 |
| RAMBO | 14 |
| NINJA | 18 |
| ROSA | 12 |
| ALAP | Elang emas | Tombol kemampuan (bersama BUNGLO): pusaran angin 10 detik radius 13 m, musuh terdorong keluar dan yang mencoba masuk kehilangan 5% dari darahnya yang tersisa per detik. Cooldown 120 detik (berkurang Helm) | Darah 80%, hanya diserang musuh jarak jauh dan terbang |
| GEMINI | 26 (hanya mengerjakan misi yang targetnya dalam jarak ini dari pemain) |
| NUN | 8 |

Rekan tidak mengejar musuh melewati batas ini; jika terlalu jauh mereka kembali ke dekat pemain. Tombol tembak dipindah ke bawah tombol senter dan lari.

**Musuh Monster** sekarang berbentuk humanoid bertanduk yang berdiri seperti manusia.

**Rekan AI tambahan:**

| Rekan | Darah | Kemampuan |
|---|---|---|
| BUNGLO | 60% | Bunglon, kecepatan 70% pemain, menyerang dengan lidah (damage pisau, jeda 1 detik), paling terakhir diincar musuh. Tombol bulat 🦎 di kiri granat ledak (muncul jika memilih BUNGLO, atau tekan B): berubah menjadi kamu 20 detik, memakai semua senjatamu dengan kecepatan, damage, jeda tembak, reload, dan darah 120%. Saat berubah dia paling diincar musuh (di atas Rambo), petir, dan tornado. Cooldown 120 detik. |
| MAFIA | 100% | Berjas hitam. Pendapatan koin (musuh dan misi) dan harga jual barang naik 50% selama hidup. Hanya pistol: damage 60%, jeda 0,55 detik, reload 40% lebih lama. Jarak maks 16 m. |

Jarak maks dari pemain: BUNGLO 10 m, MAFIA 16 m.

**Rekan hewan** (KUDA, ALAP, BUNGLO, TEMONGGO, PURCO, PARASIT) hanya boleh dipilih satu. ALAP dan BUNGLO memakai satu tombol kemampuan yang sama (kiri granat ledak, atau tombol B); KUDA pasif tanpa tombol.

**Kekuatan musuh:** darah dan damage musuh 2x lipat dari sebelumnya; damage musuh naik 4% tiap gelombang (maksimal +100%). Damage bencana tidak ikut berubah.

**Slide Kontrol & Tampilan** pada tombol (i) kini berupa gambar mini layar bernomor dengan keterangan di bawahnya.

## Daftar Agen AI (lengkap)

Angka damage = nilai dasar sebelum dikali ROSA (x1,3). Jeda serang makin cepat jika Helm dipakai (Level 1: x0,9, 2: x0,75, 3: x0,5). Maksimal 3 rekan, rekan hewan (KUDA, ALAP, BUNGLO, TEMONGGO, PURCO, PARASIT) hanya satu. Di peta semua rekan berupa segitiga kuning kecil.

| Nama | Darah | Damage dan jeda | Bisa menyerang | Kemampuan | Kekurangan |
|---|---|---|---|---|---|
| RAMBO | 150% | Shotgun sampai 13 per tembakan (jeda 1,05 s, magasin 6, reload 2,4 s, jangkauan 19 m); pentungan 3,6 (jeda 0,65 s) | Semua musuh | Paling diincar musuh (prioritas 30) | Lemah di jarak jauh, reload lama |
| ROSA | 125% | Kapak 9 (jeda 1,5 s), jarak dekat | Musuh darat | Damage rekan x1,3, damage yang diterima tim dibagi 1,3 | Lambat, tidak bisa melawan musuh terbang |
| NINJA | 80% | Pedang 4,5 (jeda 0,65 s) | Musuh darat yang tidak menembak | Tim menghilang 5 detik, cooldown 120 s | Tidak bisa melawan penembak jarak jauh atau musuh terbang |
| NUN | 60% | Pisau 3,2 (jeda 0,8 s) | Musuh darat | Menyembuhkan pemain dan tim 1% per detik saat pemain diam | Rapuh, hanya jarak dekat |
| HAYHA | 80% | 50 Cow 18 (kepala x2,4), jeda 1,5 s, magasin 5, reload 7 s, jangkauan 150 m | Semua musuh | Bersembunyi di semak, sangat akurat | Reload lama, menghindar dari musuh dekat |
| GEMINI | 100% | Busur 2,6 (kepala x2,2), jeda 0,75 s, jangkauan 34 m | Semua musuh | Mengerjakan misi dan mengantar barang misi | Tidak ada perlindungan khusus |
| MAFIA | 100% | Pistol 1,17 (jeda 2 s, magasin 12, reload 1,96 s) | Semua musuh | Koin dan harga jual x1,5 | Damage kecil |
| BUTO | 250% | Pukulan 2,8 (jeda 2,75 s) | Musuh darat | Prioritas diincar 45 (di atas Rambo) | Gerak lambat (40%), tidak bisa melawan musuh terbang |
| DISAR | 120% | Tidak menyerang | Tidak ada | Perahu banjir, pagar anti tornado, shield badai, anti petir, parasut, bencana tinggal 10% | Tidak ikut bertarung |
| KUDA | 100% (tidak bisa mati) | Tidak menyerang | Tidak ada | Slot senjata 10, batas peluru x4 | Tidak ikut bertarung |
| ALAP | 80% | Cakar 2, jeda 1,5 s | Hanya binatang: Serigala, Harimau, Beruang, Elang, Buaya, Manusia Serigala | Tombol: pusaran angin 10 s radius 13 m, musuh terdorong keluar, yang menyentuh kehilangan 5% dari darah tersisa per detik. Cooldown 120 s | Hanya diserang musuh jarak jauh dan terbang |
| BUNGLO | 60% | Lidah 2,4 (jeda 1,5 s) | Musuh darat | Tombol: berubah jadi kamu 20 s (120% damage, kecepatan, darah), cooldown 120 s | Lambat (70%), paling akhir diincar saat biasa |
| NEON | 50%, hanya terluka serangan udara | Laser 0,6 (jeda 1,4 s, jangkauan 32 m) | Hanya musuh terbang | Lampu malam selalu menyala di atas pemain, hantu (Kuntilanak, Pocong, Bayangan Putih) dalam 18 m kehilangan 2% dari darah tersisa per detik | Siang hari tanpa lampu, tidak bisa menyerang musuh darat |
| TEMONGGO | 70% | Tidak ada damage; jaring 3 detik tiap 4 detik | Musuh darat | Tombol: jaring radius 20 m, semua musuh darat terjerat 10 s, cooldown 120 s | Musuh terbang dan hantu tidak terjerat |
| PURCO | 120% | Otomatis: duri 1,6 (jeda 2 s, jangkauan 20 m). Duri Badai: 0,6 tiap 0,3 s selama 6 s | Semua musuh | Tombol: Duri Badai radius 14 m selama 6 s, cooldown 120 s | Hanya satu rekan hewan, lambat (4,5), damage duri kecil |
| MBAH | 100% | Sihir kecil 1,2 (jeda 1,2 s, jarak 20 m) | Hanya hantu (Kuntilanak, Pocong, Bayangan Putih, Banaspati, Gendruwo) | Pasif: tiap bencana 35% dibatalkan; jika tetap terjadi, damage bencana ke tim berkurang 35% | Tidak bisa melawan musuh lain |
| MATENGGA | 150% | Damage 10 ke binatang (200% dari 5), 1 ke musuh lain (20%); jeda 3 s | Semua musuh darat | Pasif: damage binatang ke tim berkurang 30% | Lambat (70% kecepatan manusia), serangan jarang; diincar setara BUTO |
| PARASIT | 60% (sesuai musuh yang dirasuki saat merasuk) | Wujud kelinci tidak bisa menyerang. Setelah merasuk memakai serangan musuh itu | Tergantung wujud | Tombol: merasuki musuh terkuat (bukan bos, bukan terbang/hantu) dalam 30 m; 10 s darah dan damage 5x, lalu normal dan tetap membantu; cooldown 120 s | Hanya satu rekan hewan; diincar setelah NUN; gugur = kembali jadi kelinci tanpa serangan |

Menu awal di PC kini dua kolom tanpa scroll (tombol dua kali lebih besar). Petunjuk keyboard dan mouse dipindah ke tombol (i), slide Keyboard & Mouse.

Tampilan (tombol, peta, popup, HUD) otomatis menyesuaikan resolusi layar. Acuan PC: jendela sekitar 1912x957 (layar 1920x1080). Acuan HP (landscape): 800x320. Layar lain diskalakan proporsional.

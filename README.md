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
- **Bencana:** tornado, kebakaran hutan, banjir bandang, badai, dan badai salju abadi (3 menit; kecepatan gerak dan serangan semua turun 40%). Ada peringatan 10 detik sebelumnya dan notifikasi saat akan berhenti. Berlindunglah di dalam bangunan.
- **Musuh:** dibedakan menurut waktu. Bos muncul tiap 5 gelombang.
  - Siang: zombie, monster, elang, buaya, ular (panjang meliuk, bisa memanjat pohon lalu melompat menerkam), singa, harimau, beruang. Bos: Raksasa Batu, Berserk Zombie, Berserk Monster.
  - Malam: kuntilanak, pocong, bayangan putih, Banaspati (bola api terbang yang melempar api dan bisa membakar semak atau pohon di sekitar, kecil dan tidak menyebar), kelelawar (menukik menggigit), Tuyul (melempar batu; jika sangat dekat dan hidup, koin berkurang 2 per detik), serigala, manusia serigala. Bos: Gendruwo, Alfa Manusia Serigala, dan Great Banaspati (bola api raksasa yang bisa memicu kebakaran hutan).
  - Siang dan malam: alien, robot, Mecha Robot, drone, Laser Robot. Bos: Mecha Drone, UFO, Penyihir, Titan Mecha Robot.
  - Hantu = kuntilanak, pocong, bayangan putih, Banaspati, gendruwo. Makhluk malam = hantu + serigala + manusia serigala.
  - Hewan = kelinci, elang, buaya, ular (panjang meliuk, bisa memanjat pohon lalu melompat menerkam), singa, harimau, beruang, serigala, dan hewan jinak.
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
| NUUN | Perawat berpisau | Saat kamu diam (tidak bergerak/menyerang/terkena serangan) menyembuhkan kamu dan tim 1% per detik | Hanya jarak dekat, diincar setelah Rambo dan Mroso, darah 60% |
| RANGGO | Hewan pembawa | Tambahan 5 slot senjata (total 10), tidak bisa diserang | Tidak menyerang |
| HAYHA | Sniper berpakaian hitam, 50 Cow, bersembunyi di semak saat musuh mendekat | Sangat akurat di jarak jauh | Reload lama, tidak bisa jarak dekat, darah 80% |
| DISAR | Robot anti bencana | Perahu banjir, pagar anti tornado, shield badai, anti petir, parasut otomatis; damage bencana tinggal 10% | Tidak bisa melawan musuh, darah 120% |
| RAMBO | Tentara, Remington 870 dan pentungan | Ahli jarak dekat sampai menengah, darah 150% | Lemah di jarak jauh, paling diincar musuh |
| NINJA | Pendekar pedang berpakaian merah | Tim menghilang 5 detik (cooldown 120 detik, berkurang oleh Helm) | Tidak bisa melawan musuh jarak jauh, darah 80% |
| RUSHO | Pegulat berkapak besar | Damage tim +15% (ke hantu −15%), damage diterima tim −10% | Serangan lambat, diincar setelah Rambo, darah 125% |
| ROBOTO | Robot humanoid, darah 150% | Menyatu menjadi armor 15 detik saat nyawamu di bawah 20%: musuh melukai Roboto, kamu pulih 1 HP per detik dan damage +50% | Kecepatan 75%, tidak bisa lari, cooldown 100 detik |
| ROCKY | Batu di atas kepala | Saat nyawamu di bawah 20%, tim dalam 12 m berlindung 9 detik dan serangan musuh dipantulkan 50% | Tim tidak bisa menyerang atau disembuhkan di dalam, cooldown 90 detik |
| WILSON | Bola hitam putih, darah 50% | Damage naik 10% berlipat tiap kill (20 tumpukan), menghindar 35%, kritis 35% | Hanya jarak dekat, rapuh |

  Musuh dan bencana menyerang rekan juga. Rekan yang gugur kembali setelah 40 sampai 60 detik. Peluru rekan tidak habis. Shoes, Vest, Helm, dan Glasses milikmu ikut menguat rekan (kecepatan, daya tahan, reload, akurasi).
- **Musuh jarak menengah dan jauh:** Laser Robot dan Alien (siang-malam); Mecha Drone, UFO, dan Penyihir kini menjadi bos.
- **Slot senjata:** maksimal 5 senjata termasuk Pisau dan Busur (10 jika membawa RANGGO). Busur permanen dan tidak bisa dijual. Pisau boleh dijual. Peluru dibatasi per jenis (Pistol 250, Rifle 240, Sniper 40, Shotgun 60, MG 400), naik 4x lipat jika membawa RANGGO.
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
| N | Peta penuh (ketuk lagi untuk kembali) |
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

**Misi tambahan:** naik ke atap tower terdekat (tower tengah atau bangunan beratap); bunuh 3 musuh dengan senjata tertentu; jual senjata tertentu ke toko; kumpulkan 3 perlengkapan (jadi level 3). Untuk senjata dan perlengkapan, GEMINI bisa mencari dan menyerahkannya kepadamu (perlengkapan langsung terpasang); membunuh dan menjual dilakukan pemain. GEMINI diincar musuh setelah Rambo, Mroso, dan Nuun. Jarak antar bencana kini 2x lebih lama.

**Batas jarak rekan AI dari pemain (meter):**

| Rekan | Jarak maks |
|---|---|
| BUTO | 16 |
| RANGGO | 8 (selalu mengikuti) |
| HAYHA | 18 (hanya bersembunyi di semak dalam 20 m darinya dan dalam batas jaraknya; tanpa semak tidak bisa bersembunyi) |
| DISAR | 8 |
| RAMBO | 14 |
| NINJA | 18 |
| RUSHO | 12 |
| ALAP | Elang emas | Tombol kemampuan (bersama BUNGLO): pusaran angin 10 detik radius 13 m, musuh terdorong keluar dan yang mencoba masuk kehilangan 5% dari darahnya yang tersisa per detik. Cooldown 120 detik (berkurang Helm) | Darah 80%, hanya diserang musuh jarak jauh dan terbang |
| GEMINI | 26 (hanya mengerjakan misi yang targetnya dalam jarak ini dari pemain) |
| NUUN | 8 |
| ROBOTO | 12 |
| ROCKY | 3 (di atas kepalamu) |
| WILSON | 14 |

Rekan tidak mengejar musuh melewati batas ini; jika terlalu jauh mereka kembali ke dekat pemain. Tombol tembak dipindah ke bawah tombol senter dan lari.

**Musuh Monster** sekarang berbentuk humanoid bertanduk yang berdiri seperti manusia.

**Rekan AI tambahan:**

| Rekan | Darah | Kemampuan |
|---|---|---|
| BUNGLO | 60% | Bunglon, kecepatan 70% pemain, menyerang dengan lidah (damage pisau, jeda 1 detik), paling terakhir diincar musuh. Tombol bulat 🦎 di kiri granat ledak (muncul jika memilih BUNGLO, atau tekan B): berubah menjadi kamu 12 detik, memakai semua senjatamu dengan kecepatan, damage, jeda tembak, reload, dan darah 120%, memakai pelurumu (pindah senjata jika habis). Saat berubah dia paling diincar musuh (di atas Rambo), petir, dan tornado. Cooldown 120 detik. |
| MAFIA | 100% | Berjas hitam. Pendapatan koin (musuh dan misi) dan harga jual barang naik 50% selama hidup, bisa jual beli di mana saja. Hanya pistol: damage 60%, jeda 0,55 detik, reload 40% lebih lama. Jarak maks 16 m. |

Jarak maks dari pemain: BUNGLO 10 m, MAFIA 16 m.

**Rekan hewan** (RANGGO, ALAP, BUNGLO, TEMONGGO, PURCO, PARASIT) hanya boleh dipilih satu. ALAP dan BUNGLO memakai satu tombol kemampuan yang sama (kiri granat ledak, atau tombol B); RANGGO pasif tanpa tombol.

**Kekuatan musuh:** darah dan damage musuh 2x lipat dari sebelumnya; damage musuh naik 4% tiap gelombang (maksimal +100%). Damage bencana tidak ikut berubah.

**Slide Kontrol & Tampilan** pada tombol (i) kini berupa gambar mini layar bernomor dengan keterangan di bawahnya.

## Peta Dunia
Peta seluas 480 × 480 m. Bukit tinggi bertebing jurang di barat laut punya danau di puncaknya; air terjun mengalir ke danau di kaki bukit, lalu sungai panjang membawanya ke danau berpulau di tenggara. Jalur landai bukit ada di sisi seberang tebing. Vegetasi beragam (akasia, baobab, willow, cemara tinggi, bambu, maple, pakis, semak bunga, alang-alang, jamur) dan bangunan baru (zigurat, menara kayu, kincir angin, gereja, lumbung, benteng, lingkaran batu, obelisk, perkemahan, jembatan).

**Toko:** ada 4 bangunan toko, masing-masing di tengah satu dari 4 persegi sama besar pembagi peta (tidak di pinggir). Tombol toko hanya aktif di dalamnya.

**Benda di peta:** jumlah senjata, peluru, Medkit, granat, dan perlengkapan 3 kali lipat dan tersebar merata di seluruh peta. Benda yang tidak segera diambil menghilang (sekitar 70 sampai 150 detik) dan muncul tiba-tiba di tempat acak lain, seperti game FPS.

**Peta penuh:** ketuk bagian tengah radar (atau tekan N di keyboard). Game dijeda dan tampil peta utuh: air (danau dan sungai, biru transparan), air terjun, bukit, bangunan, toko (rumah kuning), tower (T putih = tower tengah, T jingga = gedung 10 lantai), benda, musuh, rekan, dan posisimu. Ketuk lagi untuk kembali bermain.

**Tombol lompat:** kini di kanan atas tombol isi ulang, ukuran 80% dari sebelumnya, berikon orang melompat.

## Daftar Agen AI (lengkap)

Ada 21 agen. Maksimal 3 dipilih per permainan, tiap agen sekali. Agen hewan (RANGGO, ALAP, BUNGLO, GANESHO, TEMONGGO, PURCO, PARASIT) hanya boleh satu, dan tombol kemampuannya dipakai bersama (kiri granat ledak, atau tombol B).

### Aturan umum

- **Darah:** 100% = 100 poin (nyawamu juga 100). Musuh dan bencana menyerang agen juga. Setelah terkena serangan, agen kebal 0,5 detik. Agen gugur kembali setelah 40 sampai 60 detik di dekatmu.
- **Kecepatan:** kecepatan jalanmu 4,5 m/s (100%). Sepatu (Shoes) level 1/2/3 menaikkan kecepatan agen x1,1 / x1,25 / x1,5.
- **Jeda serang dan cooldown:** Helm level 1/2/3 mengalikan jeda serang dan cooldown skill dengan 0,9 / 0,75 / 0,5.
- **Damage:** semua damage ke musuh (kamu dan rekan) dikali 1,15 jika RUSHO hidup, kecuali ke hantu dikali 0,85. Satuan damage sama dengan senjatamu (zombie Normal berdarah 9, harimau 10, beruang 28).
- **Prioritas diincar:** musuh memilih sasaran berdasarkan jarak dikurangi prioritas (dalam 48 m). Makin besar angkanya makin sering diincar. Kamu sendiri bernilai 3. Angka minus = paling terakhir diincar.
- **Jarak maksimal dari kamu:** tiap agen tidak mau menjauh melebihi batas ini (kolom Jarak Ikut). Jika terlalu jauh (55 m), agen langsung diteleport ke dekatmu.
- **Peluru:** semua agen berpeluru tidak habis.

### Ringkasan

| Agen | Darah | Gerak (m/s dan %) | Skill | Aktif | Lama skill | Cooldown | Jarak ikut |
|---|---|---|---|---|---|---|---|
| ALAP | 80% | 8 (178%), terbang | Pusaran angin | Manual | 10 s | 120 s | 10 m |
| BUNGLO | 60% | 3,15 (70%) | Berubah jadi kamu | Manual | 12 s | 120 s (berkurang Helm) | 10 m |
| BUTO | 350% | 2,08 (46%) | Tidak ada | - | - | - | 16 m |
| DISAR | 120% | 5,0 (111%) | Anti bencana (damage tinggal 30%, peluang 25% tinggal 20%) | Otomatis | Selama bencana | - | 8 m |
| GEMINI | 100% | 5,0 (111%) | Misi dan antar barang (hanya busur dan belati); tiap misi selesai: koin bonus +50% dan peluang 40% senjata mahal | Otomatis | - | - | 26 m |
| HAYHA | 80% | 4,6 (102%) | Sembunyi di semak | Otomatis | maks 10 s | - | 18 m |
| RANGGO | 100% (tidak bisa mati) | 6,8 (151%) | Slot senjata +5, peluru x4, rekan +20% gerak dan jeda serang −10% | Pasif | Selalu | - | 8 m |
| MAFIA | 100% | 5,0 (111%) | Koin dan harga jual +50%, jual beli di mana saja | Pasif | Selalu | - | 16 m |
| GANESHO | 150% | 3,15 (70%) | Getaran Tanah; damage hewan ke tim jadi 25% | Manual + pasif | 8 s (pukulan 2x lebih cepat) | 90 s | 12 m |
| MBAHMO | 100% | 4,4 (98%) | Batalkan bencana 25% | Otomatis | Tiap bencana | - | 14 m |
| NEON | 50% | Mengikuti kamu | Lampu malam, lukai hantu | Otomatis | Malam | - | 3 m (di atasmu) |
| NINJA | 80% | 7,4 (164%) | Tim menghilang, seluruh tim +20% gerak | Otomatis | 5 s | 120 s | 18 m |
| NUUN | 60% | 5,0 (111%) | Menyembuhkan 0,5% (bertarung) / 3% rekan, 1,5% kamu (diam) per detik | Otomatis | Selalu | - | 8 m |
| PARASIT | 5 (kelinci), 100% musuh asal, 500% saat boost | 5,5 (122%) | Merasuki musuh | Manual | 11 s (boost), lalu permanen | 100 s | 12 m |
| PURCO | 120% | 4,5 (100%) | Duri Badai | Manual | 6 s | 120 s | 9 m |
| RAMBO | 150% | 5,0 (111%) | Tidak ada | - | - | - | 14 m |
| ROBOTO | 150% | 4,6 (102%) | Armor Roboto: menyatu denganmu saat nyawamu di bawah 20% | Otomatis | 15 s | 100 s (sejak aktif; berkurang Helm) | 12 m |
| ROCKY | tidak bisa mati | melayang di atas kepalamu | Berlindung dalam batu, serangan dipantulkan 50% | Otomatis | 9 s | 90 s (berkurang Helm) | 3 m |
| RUSHO | 125% | 4,4 (98%) | Tim +15% (hantu −15%) | Pasif | Selalu | - | 12 m |
| TEMONGGO | 70% | 6,0 (133%) | Jaring massal | Manual (+ otomatis) | 10 s | 120 s | 10 m |
| WILSON | 50% | 6,6 (147%) | Tumpukan damage tiap kill, menghindar 35%, kritis 35% | Pasif | Selalu | - | 14 m |

### Detail per agen

#### ALAP (elang emas, hewan)
- **Darah:** 80%. **Gerak:** 8 m/s, terbang (1,6x saat mengejar). Diincar hanya oleh musuh jarak jauh dan terbang.
- **Serangan otomatis:** cakar, damage 2 sekali serang, jeda 1,5 s (1,33 per detik), jarak 2,6 m. Hanya melawan **hewan**: Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar, Manusia Serigala, dalam 14 m darimu.
- **Skill manual (tombol hewan / B):** Pusaran Angin, 10 detik, cooldown 120 s, radius 13 m. Musuh terdorong keluar (16 m/s). Musuh yang menyentuh pusaran kehilangan **5% dari darah tersisa per detik** (50 darah menjadi 47,5 dalam 1 detik). Kuat melawan musuh berdarah besar dan bos.
- **Kekurangan:** tidak melawan hantu, robot, dan manusia. Rapuh.

#### BUNGLO (bunglon hijau, hewan)
- **Darah:** 60%. **Gerak:** 3,15 m/s (70%). Paling terakhir diincar (prioritas -30).
- **Serangan otomatis:** lidah, damage 2,4 sekali serang (damage pisau), jeda 1,5 s (1,6 per detik), jarak 4,2 m. Musuh darat dalam 14 m.
- **Skill manual:** berubah menjadi kamu selama 12 detik, cooldown 120 s (berkurang oleh Helm: 108 / 90 / 60 s). Bunglon memilih otomatis senjata terbaik dari **semua senjata yang kamu punya** sesuai jarak musuh (jarak dekat memakai senjata dekat), dengan damage x1,2 dan jeda tembak dibagi 1,2 (DPS x1,44). Bunglon memakai pelurumu: tiap tembakan mengurangi cadangan peluru milikmu, dan senjata yang pelurunya habis tidak dipakai (dia pindah ke senjata lain, terakhir pisau). Contoh DPS wujud kamu: AK-47 sekitar 65, LMG M249 sekitar 55, HMG M2 sekitar 88, 50 Cow sekitar 30, AWP 13, pisau 7,7. Memakai semua senjatamu dengan damage, kecepatan, jeda tembak, reload, dan darah 120% (darah 120, gerak 5,4 m/s). Musuh terjauh 95 m. Saat berubah dia paling diincar (prioritas 60) dan bencana juga mengincarnya. Setelah kembali, darah dibagi dua.
- **Kekurangan:** lambat, sangat rapuh dalam wujud bunglon.

#### BUTO (raksasa hijau)
- **Darah:** 350%. **Gerak:** 2,08 m/s (46%). Prioritas diincar 45 (di atas Rambo).
- **Serangan:** pukulan, damage 2,8 sekali serang, jeda 2,75 s (1,0 per detik), jarak 2,7 m. Musuh darat dalam 32 m.
- **Kekurangan:** lambat, tidak bisa melawan musuh jarak jauh atau terbang. Berfungsi sebagai tameng.

#### DISAR (robot anti bencana)
- **Darah:** 120%. **Gerak:** 5,0 m/s. Tidak menyerang.
- **Skill otomatis:** perahu saat banjir, pagar anti tornado, shield badai (anti petir), parasut otomatis saat jatuh, mantol saat kebakaran hutan. **Damage semua bencana ke tim tinggal 30%**, dan tiap bencana punya peluang **25%** tinggal **20%** (tim termasuk kamu).
- **Kekurangan:** tidak ikut bertarung.

#### GEMINI (kembaranmu)
- **Darah:** 100%. **Gerak:** 5,0 m/s. Prioritas 8.
- **Serangan:** hanya memakai **busur** dan **belati**. Kecepatan serangan 120% dari pemain (jeda pemain dibagi 1,2). Busur: damage 2,6 (kepala x2,2, peluang kepala 18%), jeda 1,46 s (1,8 per detik), jangkauan 34 m, jarak optimal 8 sampai 34 m (mundur jika musuh lebih dekat dari 8 m). Belati: damage 2,4, jeda 0,375 s (6,4 per detik), jarak 3 m, dipakai otomatis jika musuh darat sudah menempel. Akurasi busur dasar 80%.
- **Skill otomatis:** mengerjakan misi (berdiam di genset, ambil jimat, tembak tong meledak, ambil dan antar barang senjata atau perlengkapan) dalam 26 m.
- **Bonus misi:** setiap misi selesai selagi GEMINI hidup, hadiah koin misi bertambah **50%**, dan ada peluang **40%** mendapat **satu senjata mahal** (level tertinggi Sniper, Shotgun, Assault Rifle, atau Machine Gun yang belum kamu punya), asalkan slot senjata belum penuh.
- **Misi tower:** jika kamu masuk ke dalam tower saat ada misi naik tower dan GEMINI hidup, dia ikut menyelesaikan misinya setelah 4 detik, tanpa kamu harus sampai ke atap.
- **Kekurangan:** busur lebih lambat dari sebelumnya, belati hanya berguna saat musuh menempel.

#### HAYHA (sniper hitam)
- **Darah:** 80%. **Gerak:** 4,6 m/s.
- **Serangan:** 50 Cow, damage 18 (kepala x2,4, peluang kepala 28%), jeda 1,5 s (12 per detik saat menembak), magasin 5, reload 10 s. Rata-rata dengan reload sekitar 5,1 per detik. Jangkauan sampai 100 m. Akurasi dasar 78%.
- **Skill otomatis:** bersembunyi di semak saat ada musuh dalam 45 m. Mencari semak dalam 20 m darinya. Saat bersembunyi tidak terlihat dan menembak dari sana. Menyingkir jika musuh lebih dekat dari 20 m.
- **Kekurangan:** reload sangat lama (10 detik), lemah jarak dekat, damage turun jika semak tidak ada.

#### RANGGO (hewan)
- **Darah:** 100%, tidak bisa mati dan tidak diincar. **Gerak:** 6,8 m/s.
- **Pasif:** slot senjata 10 (biasa 5), batas peluru x4. **Semua rekan AI lain bergerak 20% lebih cepat (hanya gerak) dan jeda antar serangannya 10% lebih singkat** (serangan sekitar 1,11x lebih sering) selama RANGGO ada. Tidak menyerang dan tidak punya tombol.
- **Saat kamu kalah:** RANGGO langsung kabur ke tempat paling aman di peta (titik terjauh dari semua musuh), tidak dikejar dan tidak diserang, baik saat biasa maupun saat kabur. Jika kamu memilih LANJUTKAN, kamu muncul di dekat RANGGO di tempat aman itu.
- **Kekurangan:** tidak bertarung.

#### MAFIA (berjas hitam)
- **Darah:** 100%. **Gerak:** 5,0 m/s.
- **Serangan:** pistol, damage 1,76 (kepala x2, peluang 12%), jeda 2 s (0,59 per detik), magasin 12, reload 1,96 s. Jarak optimal 7 sampai 16 m, jangkauan 34 m. Akurasi dasar 78%.
- **Pasif:** selama hidup, koin dari musuh dan misi serta harga jual barang naik 50%. **Bisa jual beli di mana saja** (tombol 🛒 atau T) tanpa pergi ke toko.
- **Kekurangan:** damage sangat kecil.

#### GANESHO (gajah, hewan)
- **Darah:** 150%. **Gerak:** 3,15 m/s (70%). Prioritas diincar 45 (setara BUTO). Sekarang **agen hewan**: memakai slot hewan (hanya satu hewan) dan tombol kemampuan bersama.
- **Serangan otomatis:** pukulan belalai/tubrukan, jeda 3 s, jarak 2,9 m. **Ke hewan** (Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar): damage 7,5 per serangan (2,5 per detik). **Ke musuh lain:** damage 2,4 per serangan (0,8 per detik). Musuh darat dan musuh terbang yang rendah (kurang dari 5 m di atasnya) dalam 26 m.
- **Skill manual (Getaran Tanah):** tombol bulat di kiri granat ledak. Radius 16 m dari GANESHO: **10 damage ke semua musuh darat** dan **5 (kejutan) ke musuh udara**. Setelah itu selama **8 detik** jeda pukulan menjadi **1,5 s** (2x lebih cepat: hewan 7,5 per 1,5 s = 5 per detik, lainnya 2,4 per 1,5 s = 1,6 per detik). **Cooldown 90 s** (berkurang oleh Helm).
- **Pasif:** damage dari **musuh hewan** ke seluruh tim hanya **25%** (berkurang 75%), baik saat biasa maupun saat skill aktif.
- **Pasif tornado:** saat ada tornado, semua rekan otomatis merapat ke kamu (termasuk GANESHO), dan kamu tidak bisa diterbangkan angin karena GANESHO terlalu berat, jadi tidak terlempar dan jatuh sampai mati. Tornado tetap melukai jika kamu berada tepat di pusatnya.
- **Kekurangan:** lambat, pukulan jarang di luar skill, tidak bisa memukul musuh terbang yang tinggi (5 m atau lebih), memakai slot hewan.

#### MBAHMO (orang tua berbaju batik)
- **Darah:** 100%. **Gerak:** 4,4 m/s.
- **Serangan otomatis:** air suci, damage 2 sekali serang, jeda 1,2 s (1,7 per detik), jarak optimal 6 sampai 14 m, jangkauan 20 m, menembus tembok. Bonus: bos hantu (Gendruwo) x1,5 = 3 (2,5 per detik); **Banaspati x3 = 6** (api padam oleh air suci, 5 per detik). Hanya **hantu**: Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati (bos, x2 x1,5 = 3 per tembakan), dan Gendruwo.
- **Pasif bencana:** tiap bencana (tornado, kebakaran hutan, banjir, badai, badai salju abadi) punya peluang 25% dibatalkan tepat saat peringatan habis. Jika tetap terjadi, damage bencana ke tim berkurang 35% (bertumpuk dengan DISAR: tersisa sekitar 20%, atau 13% pada peluang 25% DISAR).
- **Kekurangan:** tidak melawan musuh selain hantu.

#### NEON (robot lampu)
- **Darah:** 50%, hanya terluka serangan udara (tembakan Drone dan musuh terbang, cakaran Elang, sentuhan Bayangan Putih, tembakan Banaspati). **Gerak:** selalu melayang di atasmu, tidak bisa diincar musuh darat.
- **Pasif malam:** lampu menyala (tanpa cooldown) saat gelap. Hantu dalam 18 m (Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati) kehilangan **4% dari darah tersisa per detik**.
- **Serangan otomatis:** laser, jeda 1,4 s, jangkauan 32 m. Siang damage 1,4 (1 per detik), malam damage 2,8 (2 per detik). Hanya musuh terbang.
- **Kekurangan:** siang hari lampu mati, tidak bisa menyerang musuh darat.

#### NINJA (berpakaian merah)
- **Darah:** 80%. **Gerak:** 7,4 m/s (tercepat).
- **Serangan:** pedang, damage 4,5, jeda 0,65 s (6,9 per detik), jarak 1,9 m. Musuh darat yang tidak menembak (jarak jauh dilewati), dalam 26 m.
- **Skill otomatis:** tim menghilang 5 detik (musuh kehilangan sasaran), aktif saat ada musuh waspada dalam 22 m (jarak jauh) atau 9 m (jarak dekat). Seluruh tim (termasuk kamu) bergerak 20% lebih cepat selama menghilang. Cooldown 120 s.
- **Kekurangan:** tidak melawan penembak jauh atau musuh terbang. Rapuh.

#### NUUN (perawat)
- **Darah:** 60%. **Gerak:** 5,0 m/s. Prioritas diincar 12.
- **Serangan:** pisau, damage 3,2, jeda 0,8 s (4 per detik), jarak 1,9 m. Musuh darat dalam 14 m.
- **Pasif:** menyembuhkan kamu dan tim **0,5% per detik** terus-menerus, termasuk saat bertarung. Jika kamu diam (tidak bergerak, tidak menembak, tidak reload, tidak terkena serangan 2,5 detik) menjadi **3% per detik** untuk rekan dan **1,5% per detik** untuk kamu (dari darah maksimal masing-masing).
- **Kekurangan:** rapuh, hanya jarak dekat.

#### PARASIT (kelinci berjamur, hewan)
- **Wujud kelinci:** darah 5 (satu serangan mati), gerak 5,5 m/s. **Tidak diincar musuh** dan **tidak bisa menyerang**.
- **Skill manual:** merasuki musuh terkuat (darah tertinggi) yang bukan bos, bukan musuh terbang, dan bukan hantu, dalam 30 m darimu. Musuh itu hilang dari pihak musuh dan menjadi temanmu dengan jamur di kepala. Cooldown 100 s.
  - **11 detik pertama (boost):** darah **500%** dan damage **250%** dari musuh yang dirasuki. Kecepatan gerak dan jeda serang tetap. Prioritas diincar 40 (salah satu sasaran utama musuh).
  - **Setelah itu:** darah dan damage kembali **100%** musuh aslinya (sisa darah dihitung proporsional), lemah, prioritas diincar -30 (sasaran paling akhir).
  - **Damage:** jarak dekat = damage gigit musuh per serangan (jeda 1,1 s). Contoh zombie 8 (20 saat boost), harimau 16 (40). Jarak jauh = damage tembak musuh dengan jeda aslinya.
  - **Gerak:** kecepatan musuh itu, minimal 4,4 m/s.
  - **Boost lagi:** jika cooldown selesai saat dia masih merasuki musuh (belum mati), tekan tombol: jika ada musuh lain yang lebih kuat dalam 30 m, dia pindah merasuki yang lebih kuat. Jika tidak ada yang lebih kuat atau tidak ada yang bisa dirasuki, wujud saat ini kembali ke boost 11 detik (darah penuh 500%).
  - **Yang bisa dirasuki:** hanya musuh biasa. Raksasa dan Gendruwo hanya muncul sebagai bos, jadi tidak bisa. Yang terkuat: Beruang (28), Mecha Robot (24), Manusia Serigala (14), Singa (12), Harimau (10).
  - **Jika gugur:** 40 sampai 60 detik kemudian kembali menjadi kelinci.
- **Kekurangan:** hanya satu hewan, tidak bisa merasuki bos, tidak ada musuh dekat = skill gagal (cooldown tidak terpakai). Setelah boost darahnya kecil mengikuti musuh asalnya (zombie hanya 9).

#### PURCO (landak)
- **Darah:** 120%. **Gerak:** 4,5 m/s. Prioritas 5.
- **Serangan otomatis:** duri, damage 1,6 sekali serang, jeda 2 s (0,8 per detik), jangkauan 20 m, jarak optimal 5 sampai 14 m. Semua musuh, darat dan terbang, harus terlihat.
- **Skill manual:** Duri Badai 6 detik, cooldown 120 s. Semua musuh dalam radius 20 m darinya terkena damage per detik yang makin tinggi jika makin dekat: 5 per detik di dekatnya, turun merata sampai 2 per detik di jarak 20 m (total 30 sampai 12 per musuh dalam 6 s), serentak.
- **Kekurangan:** damage duri kecil, tidak sekuat serangan massal tanpa skill.

#### RAMBO (tentara)
- **Darah:** 150%. **Gerak:** 5,0 m/s. Prioritas diincar 30 (paling diincar setelah BUTO).
- **Serangan:** shotgun, 8 peluru x 1,65 (sekitar 10 per tembakan pada akurasi 70%, maksimal 13), jeda 1,05 s (sekitar 9,4 per detik), magasin 6, reload 2,4 s (rata-rata dengan reload sekitar 6,8 per detik). Efektif penuh di jarak sampai 11 m, turun sampai 20% di 23 m, jangkauan 19 m. Pentungan jarak dekat: damage 3,6, jeda 0,65 s (5,5 per detik), jarak 2,8 m.
- **Perilaku:** mundur jika musuh kurang dari 4 m, maju jika lebih dari 10 m.
- **Kekurangan:** lemah di jarak jauh, reload lama.

#### ROBOTO (robot humanoid)
- **Darah:** 150%. **Gerak:** 4,6 m/s.
- **Serangan:** jarak pendek, damage 5 tiap 3 detik, hanya musuh darat.
- **Skill otomatis (armor):** saat nyawamu di bawah 20%, Roboto menyatu denganmu selama 15 detik. Serangan musuh melukai darah Roboto, bukan darahmu. Rompi, Helm, dan Sepatu tetap berlaku. Kamu pulih 1 HP per detik (hanya kamu, Roboto tidak ikut pulih), damage seranganmu +50%, kecepatan 75% dan tidak bisa lari. Cooldown 100 detik dihitung sejak armor aktif (berkurang Helm).
- **Jika gugur di dalam armor:** armor lepas, Roboto kembali 40 sampai 60 detik kemudian, dan tidak bisa menjadi armor sampai cooldown selesai.
- **Kekurangan:** serangannya lemah, tameng habis oleh bos, kamu tetap rawan setelah armor berakhir.

#### ROCKY (batu)
- **Darah:** tidak bisa mati, tidak diincar musuh. Melayang tepat di atas kepalamu.
- **Skill otomatis:** saat nyawamu di bawah 20%, batu membesar dan kamu serta rekan dalam 12 m bersembunyi di dalamnya 9 detik. Semua serangan musuh tidak melukai dan dipantulkan 50% ke penyerangnya. Cooldown 90 detik (berkurang Helm).
- **Batasan di dalam batu:** tidak bisa bergerak atau menyerang (kamu dan tim), tidak ada penyembuhan (meditasi, NUUN, Roboto) selain Medkit untukmu. Damage bencana tetap 66,6%. Rekan di luar 12 m tidak terlindungi.
- **Kekurangan:** hanya berguna jika kamu punya Medkit atau penyembuh, pantulan kecil terhadap bos.

#### RUSHO (pegulat)
- **Darah:** 125%. **Gerak:** 4,4 m/s. Prioritas diincar 18.
- **Serangan:** kapak, damage 9, jeda 1,5 s (6 per detik), jarak 2,2 m. Musuh darat dalam 28 m.
- **Pasif:** semua damage ke musuh (kamu dan rekan) x1,15, tetapi ke hantu (Kuntilanak, Pocong, Tuyul, Bayangan Putih, Banaspati) x0,85. Damage yang diterima tim dikali 0,9 (berkurang 10%).
- **Kekurangan:** serangan lambat, tidak bisa menyerang musuh terbang.

#### TEMONGGO (laba-laba, hewan)
- **Darah:** 70%. **Gerak:** 6,0 m/s. Prioritas -10.
- **Otomatis:** menembak jaring ke satu musuh darat dalam 24 m tiap 4 s, musuh terjerat dan diam 3 detik. Tidak ada damage. Menjaga jarak minimal 7 m.
- **Skill manual:** jaring radius 20 m darimu, semua musuh darat terjerat **8 detik** (bos darat hanya **3 detik**), cooldown 120 s. Musuh terjerat tetap bisa dilukai oleh seranganmu.
- **Kekurangan:** tidak berdamage, musuh terbang dan hantu tidak terjerat.

#### WILSON (bola hitam putih)
- **Darah:** 50%. **Gerak:** 6,6 m/s (sedikit di bawah Ninja).
- **Serangan:** jarak dekat, damage awal 1,5 per detik. Tiap membunuh musuh (last hit milik Wilson sendiri) damage naik 10% berlipat, sampai 20 tumpukan (1,5 jadi sekitar 10,1; dengan kritis rata-rata 13,6 per detik).
- **Pasif:** menghindar 35% (tidak berlaku untuk serangan area dan bencana), kritis 35% (menyerang 2 kali sekaligus).
- **Jika gugur:** tumpukan berkurang 10, kembali 40 sampai 60 detik kemudian.
- **Kekurangan:** darah kecil, jarak dekat, mudah mati oleh serangan area dan bos.

### Efek lain yang perlu diketahui

- **Badai salju abadi (3 menit):** gerak dan kecepatan serang kamu, semua agen, dan semua musuh turun 40% (cooldown skill agen tidak ikut melambat). DISAR tidak memberi perlindungan karena badai ini tidak memiliki damage.
- **Tuyul:** ada di musuh malam dan boleh dijaring TEMONGGO. Prioritaskan membunuhnya agar koin tidak berkurang.
- **Ular memanjat pohon:** GANESHO dan ALAP dapat melukainya saat ia memanjat atau turun.

### Catatan perbandingan cepat

- **Penjaga tim:** BUTO, GANESHO, RAMBO (diincar duluan). Agen yang paling aman: BUNGLO biasa, PARASIT kelinci, TEMONGGO.
- **Tertinggi damage per detik:** NINJA 6,9, RUSHO 6,0, RAMBO 5,5 sampai 9,4, HAYHA 5,1 sampai 12, tetapi tiap agen punya syarat musuh (lihat Bisa menyerang).
- **Khusus hantu:** MBAHMO dan NEON. **Khusus hewan:** ALAP dan GANESHO. **Khusus musuh terbang:** NEON.

## Daftar Musuh (lengkap, dari yang paling mudah sampai bos terkuat)

### Aturan umum angka

- **Darah musuh** = nilai dasar × pengali tingkat kesulitan: **Mudah x1,4 · Normal x2 · Susah x3**. Semua angka darah di bawah memakai **Normal** (dasar dalam kurung). Satuan sama dengan damage senjatamu (Sniper 13,5 per tembakan, Pistol 1,95, Pisau 2,4).
- **Damage ke kamu dan agen** = damage dasar × pengali kesulitan (Mudah x0,6 · Normal x1 · Susah x1,5) × **pengali gelombang** × pelindung.
  - Pengali gelombang: **x2 di gelombang 1**, naik 0,04 tiap gelombang, mentok **x3 di gelombang 26 ke atas**. Jadi gigitan zombie (dasar 10) menjadi 20 di gelombang 1 dan 30 di gelombang 26+ (Normal).
  - Pelindung: Vest level 1/2/3 mengalikan damage badan x0,9 / x0,75 / x0,5. Helm sama untuk tembakan kepala.
  - Tidak terkena pengali gelombang: Terbakar api, Jatuh, Ledakan, dan damage bencana.
- **Kebal setelah terkena serangan:** kamu 1 detik, agen 0,5 detik. Artinya kamu **paling banyak menerima 1 serangan per detik**, dari musuh sebanyak apa pun. Yang menentukan bahayanya adalah **besar satu serangan**, bukan jumlah musuh.
- **Darah kamu 100 poin**, tanpa pemulihan alami (lihat Medkit +50, meditasi, NUUN).
- **Waktu gelombang:** gelombang baru muncul **tiap 2 menit (120 detik)**, tanpa perlu menghabiskan musuh dulu, jadi musuh yang tersisa menumpuk (maksimal 150 musuh hidup). Gelombang bos menunggu bos sebelumnya kalah dan menunggu siang atau malam sesuai bosnya. Peluru terisi 35% tiap gelombang baru.
- **Munculnya:** jumlah musuh per gelombang = min(3 + 2×gelombang, 14) × 4 × pengali jumlah (Mudah x0,75 · Normal x1 · Susah x1,3), jadi 20 musuh di gelombang 1 sampai 56 mulai gelombang 6 (Normal). Musuh biasa tersebar merata di seluruh peta (minimal 34 m dari kamu, bukan di dalam toko); musuh yang jauh dari deteksimu hanya berkeliaran sampai kamu mendekat. Bos tetap muncul dekat kamu. Mecha Robot maksimal 6 per gelombang. Bos muncul tiap gelombang kelipatan 5, urut dari yang terlemah ke terkuat sesuai tabel Bos. Musuh siang makin jarang saat gelap, musuh malam makin sering saat gelap (jumlahnya makin banyak saat Jumat malam / bulan purnama).
- **Mengamuk (khusus bos):** darah di bawah 35% lalu kecepatan x1,4 dan memanggil pasukan lebih cepat (tiap 9 detik, biasanya 14 detik). Bos memanggil 2 musuh biasa (siang: zombie, robot, monster; malam: serigala, pocong, manusia serigala).
- **Salju dan badai salju abadi:** salju biasa memperlambat musuh 10%. Badai salju abadi (3 menit) memperlambat gerak dan serang semua pihak 40%.
- **Skill musuh semuanya otomatis** (tidak ada yang manual). Lama skill dan cooldown tertera pada tiap musuh. Hadiah = koin / skor (koin dikali 1,5 jika MAFIA hidup).

### Tabel serangan: darah, damage, jarak, rata-rata per detik, dan sasaran

**Toko:** ada 4 bangunan toko, di tengah tiap seperempat peta (tombol toko hanya aktif di dalamnya). Musuh jarak dekat, hantu penyerang jarak dekat, Kelelawar, Elang, dan Tuyul tidak bisa masuk. Penembak jarak jauh (Drone, Robot, Alien, Laser Robot, Mecha Robot, Penyihir, Banaspati, UFO, dan lainnya) tetap bisa menembak ke dalam.

**Tembakan kepala:** serangan musuh terbang (Drone, Kelelawar, Elang, Banaspati, Great Banaspati, Bayangan Putih) punya peluang 25% mengenai kepalamu. Kena kepala berarti damage 140% dan dikurangi oleh Helm, bukan Vest. Serangan area (Mecha Drone, UFO, lingkaran api) selalu dihitung badan. Musuh darat hanya mengenai kepala jika pelurunya tepat di atas 1,45 m dari tanah.

Semua angka **Normal**. "Dasar" adalah damage sebelum pengali, "Gel.1" adalah dikali 2 (gelombang 1), naik sampai dikali 3 di gelombang 26 ke atas. **Rata-rata per detik** = damage per serangan dibagi jeda rata-rata, tanpa memperhitungkan Vest dan tanpa batas kebal (kamu hanya bisa terluka 1 kali per detik, agen 1 kali per 0,5 detik). Terkam dan serangan khusus ditulis terpisah.

**Siapa yang diserang:** semua musuh hanya menyerang **kamu dan rekan AI yang bisa diserang** (RANGGO tidak pernah diserang, NEON hanya oleh serangan udara). Sasaran dipilih lewat jarak dikurangi prioritas agen dalam 48 m. Musuh tidak menyerang hewan liar atau sesama musuh. Pengecualian: **Buaya** hanya menyerang kamu (bukan rekan AI) dan hanya dekat danau; **Tuyul** mencuri koin hanya darimu.

| Musuh | Darah | Serangan (dasar) | Gel.1 | Jarak serang | Rata-rata per detik (dasar) |
|---|---|---|---|---|---|
| Zombie | 9 | Gigit 8, jeda 1 s | 16 | 1,9 m | 8 |
| Kelelawar | 5 | Gigit menukik 12, jeda 3 s | 24 | menukik dari 30 m, mengenai di 1,7 m | 4 |
| Drone | 5 | Tembak 9, jeda 1,5 s | 18 | 22 m | 6 |
| Ular | 6 | Gigit 5 (jeda 1 s), terkam 15 (jeda 3,2 s), lompat dari pohon 17 | 10 / 30 / 34 | gigit 1,9 m, terkam 3 sampai 9 m, lompat sampai 13 m | 5 (gigit) |
| Robot | 9 | Tembak 10, jeda 1,5 s | 20 | 24 m | 6,7 |
| Serigala | 8 | Gigit 9, terkam 15 | 18 / 30 | gigit 1,9 m, terkam 3 sampai 9 m | 10 (gigit) |
| Alien | 10 | Laser 4, jeda 0,5 s | 8 | 34 m | 8 |
| Elang | 5 | Cakar menukik 15, jeda 4 s | 30 | menukik dari 45 m, mengenai di 1,7 m | 3,8 |
| Monster | 9 | Gigit 8, terkam 14 | 16 / 28 | gigit 1,9 m, terkam 3 sampai 9 m | 8,9 (gigit) |
| Tuyul | 6 | Lempar batu 5, jeda 1,8 sampai 2,8 s; curi koin 2 per detik | 10 | batu 24 m, curi koin 3 m | 2,2 (+2 koin) |
| Manusia Serigala | 14 | Gigit 13, terkam 19 | 26 / 38 | gigit 1,9 m, terkam 3 sampai 9 m | 14,4 (gigit) |
| Kuntilanak | 12 | Jeritan 15, jeda 3 s | 30 | 2,6 m | 5 |
| Pocong | 12 | Tubrukan 14, jeda 1,5 s | 28 | 2 m | 9,3 |
| Bayangan Putih | 10 | Sentuh 10, jeda 1,4 s | 20 | 1,8 m | 7,1 |
| Laser Robot | 10 | 2 laser 7, jeda sekitar 1,85 s | 14 x2 | 44 m | 7,6 |
| Banaspati | 8 | Bola api 6 (jeda 1 s), sentuh 12 (jeda 1,5 s) | 12 / 24 | bola api 3 sampai 24 m, sentuh 2,2 m | 6 (bola api) / 8 (sentuh) |
| Harimau | 10 | Gigit 16, terkam 22 | 32 / 44 | gigit 1,9 m, terkam 3 sampai 9 m | 17,8 (gigit) |
| Singa | 12 | Gigit 18, terkam 24 | 36 / 48 | gigit 1,9 m, terkam 3 sampai 9 m | 20 (gigit) |
| Buaya | 16 | Gigit 10, jeda 1,8 s | 20 | 2,9 m, hanya dekat danau, hanya kamu | 5,6 |
| Beruang | 28 | Hantam 22, jeda 1,3 s | 44 | 2,6 m | 16,9 |
| Mecha Robot | 24 | 3 tembakan 7, jeda sekitar 2,9 s | 14 x3 | 30 m | 7,2 |
| Raksasa Batu (bos) | 160 | Batu 28 (jeda 3,2 s), pukulan 25 (jeda 1,5 s) | 56 / 50 | batu 6 sampai 34 m, pukulan 5,5 m | 8,8 (batu) / 16,7 (pukul) |
| Titan Mecha Robot (bos) | 220 | 3 tembakan 7, jeda sekitar 2,9 s | 14 x3 | 30 m | 7,2 |
| Penyihir Agung (bos) | 160 | Bola sihir yang menjadi lingkaran api radius 8 m selama 6 s: 9 per detik, jeda 2,4 s antar bola | 18 per detik | 40 m, lingkaran api 8 m | 9 per detik di dalam lingkaran |
| Berserk Zombie (bos) | 200 | Hantam 22, jeda 0,9 s | 44 | 3,2 m | 24,4 |
| Mecha Drone (bos) | 180 | Laser ledak area radius 5 m: 15, jeda 3 s (kena kamu dan semua rekan AI di area) | 30 | 80 m | 5 |
| UFO Raksasa (bos) | 200 | Laser ledak area radius 7 m: 25, jeda 5 s (kena kamu dan semua rekan AI di area) | 50 | 95 m | 5 |
| Alfa Manusia Serigala (bos) | 180 | Gigit 13, terkam 19 | 26 / 38 | gigit 1,9 m, terkam 3 sampai 9 m | 14,4 (gigit) |
| Gendruwo (bos) | 220 | Bantingan sampai 34 (area, jeda 2 s), rekan dalam 9 m terkena 16 | sampai 68 | dari 7 m, area 9 m | sampai 17 |
| Great Banaspati (bos) | 240 | Bola api besar 10 (jeda 1 s), sentuh 30 (jeda 6 s) | 20 / 60 | bola api 3 sampai 42 m, sentuh 2,2 m | 10 (bola api) / 5 (sentuh) |
| Berserk Monster (bos) | 220 | Gigit 28 (jeda 0,9 s), terkam 34 (jeda 3,2 s) | 56 / 68 | gigit 3,4 m, terkam 3 sampai 9 m | 31 (gigit) |

### Ringkasan, urut dari termudah ke tersulit

| No | Musuh | Waktu | Mulai gel. | Darah Normal (dasar) | Gerak m/s | Serangan utama (dasar → Normal gel. 1) | Hadiah koin / skor |
|---|---|---|---|---|---|---|---|
| 1 | Zombie | Siang | 1 | 9 (4,5) | 1,9 | Gigit 8 → 16 | 5 / 10 |
| 2 | Kelelawar | Malam | 2 | 5 (2,5) | 7 | Gigit menukik 12 → 24 | 10 / 25 |
| 3 | Drone | Siang+malam | 2 | 5 (2,5) | 5,5 | Tembak 9 → 18 | 10 / 20 |
| 4 | Ular | Siang | 2 | 6 (3) | 4,4 | Gigit 5, terkam 15 → 10 / 30 | 12 / 25 |
| 5 | Robot | Siang+malam | 2 | 9 (4,5) | 2,8 | Tembak 10 → 20 | 8 / 15 |
| 6 | Serigala | Malam | 2 | 8 (4) | 6,2 | Gigit 9, terkam 15 → 18 / 30 | 10 / 22 |
| 7 | Alien | Siang+malam | 3 | 10 (5) | 2,7 | Laser 4 (jeda 0,5 s) → 8 | 12 / 22 |
| 8 | Elang | Siang | 3 | 5 (2,5) | 8 (17 saat menukik) | Cakar 15 → 30 | 10 / 25 |
| 9 | Monster | Siang | 3 | 9 (4,5) | 5,4 | Gigit 8, terkam 14 → 16 / 28 | 10 / 20 |
| 10 | Tuyul | Malam | 3 | 6 (3) | 4,6 | Batu 5 → 10, curi koin 2 per detik | 20 / 35 |
| 11 | Manusia Serigala | Malam | 2 | 14 (7) | 5,2 | Gigit 13, terkam 19 → 26 / 38 | 30 / 60 |
| 12 | Kuntilanak | Malam | 3 | 12 (6) | 2,3 | Jeritan 15 → 30 | 20 / 40 |
| 13 | Pocong | Malam | 3 | 12 (6) | 4,2 | Tubrukan 14 → 28 | 20 / 40 |
| 14 | Bayangan Putih | Malam | 3 | 10 (5) | 3,4 (14,9 saat melesat) | Sentuh 10 → 20 | 25 / 50 |
| 15 | Laser Robot | Siang+malam | 4 | 10 (5) | 2,6 | Laser 7 ×2 beruntun → 14 ×2 | 15 / 30 |
| 16 | Banaspati | Malam | 4 | 8 (4) | 3,6 | Bola api 6 → 12 (jeda 1 s), sentuh 12 → 24, api lokal | 25 / 50 |
| 17 | Harimau | Siang | 4 | 10 (5) | 6 | Gigit 16, terkam 22 → 32 / 44 | 18 / 35 |
| 18 | Singa | Siang | 4 | 12 (6) | 6,4 | Gigit 18, terkam 24 → 36 / 48 | 25 / 45 |
| 19 | Buaya (penunggu danau) | Selalu, di air | - | 16 (8) | 2,4 | Gigit 10 → 20 | 20 / 30 |
| 20 | Beruang | Siang | 5 | 28 (14) | 3,6 | Hantam 22 → 44 | 30 / 50 |
| 21 | Mecha Robot | Siang+malam | 4 (maks 2) | 24 (12) | 1,5 | 3 tembakan 7 → 14 ×3 | 25 / 40 |
| B1 | Titan Mecha Robot | Bos | 5 | 220 (110) | 1,5 | 3 tembakan 7 → 14 ×3 | 25 / 40 |
| B2 | Mecha Drone | Bos | 10 | 180 (90) | 4 (terbang) | Laser area radius 5 m, 15 → 30, jeda 3 s, jarak 80 m | 30 / 45 |
| B3 | Raksasa Batu | Bos siang | 15 | 160 (80) | 1,9 | Batu 28, pukul 25 → 56 / 50 | 90 / 120 |
| B4 | Alfa Manusia Serigala | Bos malam | 20 | 180 (90) | 5,2 | Terkam 19, gigit 13 → 38 / 26 | 30 / 60 |
| B5 | Penyihir Agung | Bos | 25 | 160 (80) | 2,4 | Lingkaran api radius 8 m, 9 per detik → 18 per detik | 20 / 40 |
| B6 | UFO Raksasa | Bos | 30 | 200 (100) | 3,2 (terbang) | Laser area radius 7 m, 25 → 50, jeda 5 s, jarak 95 m | 45 / 70 |
| B7 | Great Banaspati | Bos malam | 35 | 240 (120) | 3,2 (terbang) | Bola api besar 10 → 20 (jeda 1 s) + kebakaran hutan 15%, sentuh 30 → 60 (jeda 6 s) | 250 / 300 |
| B8 | Berserk Zombie | Bos siang | 40 | 200 (100) | 5 | Hantam 22 jarak 3,2 m → 44 | 150 / 200 |
| B9 | Gendruwo Penguasa Hutan | Bos malam | 45 | 220 (110) | 2,4 | Bantingan area hingga 34 → 68 | 100 / 150 |
| B10 | Berserk Monster | Bos siang | 50 | 220 (110) | 8,5 | Terkam 34, gigit 28 → 68 / 56 | 150 / 200 |

Catatan: pada bos, darah dasar dikali pengali kesulitan lalu dikali **(1 + 0,5 per putaran 10 bos)**, jadi bos ke-11 dan seterusnya 50% lebih tebal. "Skor" bertambah 1,5x untuk tembakan kepala.

### Detail per musuh (urut sama dengan tabel)

#### 1. Zombie (siang)
- **Darah:** 9. **Gerak:** 1,9 m/s (42% kecepatanmu), paling lambat.
- **Serangan:** gigit jarak 1,9 m, damage dasar 8, jeda 1 s. Berjalan memutari rintangan lewat navigasi.
- **Skill:** tidak ada. **Kekurangan:** lambat, tidak bisa naik atau melompat, mudah dikalahkan dari jauh.
- **Counter:** jaga jarak, tembak dari jauh. Dalam jumlah banyak menjadi tembok yang memperlambat gerak.

#### 2. Kelelawar (malam, baru)
- **Darah:** 5. **Gerak:** 7 m/s, terbang rendah (4,5 m), mengitari sasaran radius 9 m.
- **Skill otomatis (menukik):** jika sasaran dalam 30 m, menukik 13 m/s dan menggigit jika sampai 1,7 m: damage dasar 12. Setelah gigit atau meleset, jeda 3 detik. Tidak bisa dijaring TEMONGGO (terbang).
- **Kekurangan:** darah sangat kecil, kena dalam satu tembakan hampir semua senjata.
- **Counter:** tembak saat menukik lurus, ALAP (cakar) dan NEON (laser terbang), shotgun.

#### 3. Drone (siang dan malam, terbang)
- **Darah:** 5. **Gerak:** 5,5 m/s, mengorbit sasaran radius 13 m di ketinggian sekitar 5 m.
- **Serangan:** tembakan, damage dasar 9, kecepatan peluru 26 m/s, jeda tetap 1,5 s, jangkauan 22 m. Butuh garis pandang.
- **Kekurangan:** darah kecil. Peluru lambat dan bisa dihindari.
- **Counter:** tembakan senapan, NEON, ALAP, PURCO (duri kena yang terbang).

#### 4. Ular (siang, baru)
- **Darah:** 6. **Gerak:** 4,4 m/s. Tubuh panjang yang meliuk (18 ruas).
- **Serangan:** gigit jarak dekat damage dasar 5, jeda 1 s. **Terkam:** dari jarak 3 sampai 9 m melompat 0,5 detik berkecepatan 3x, damage dasar 15, jeda 3,2 s.
- **Skill otomatis (memanjat pohon):** tiap sekitar 9 sampai 15 detik, jika sasaran 9 sampai 26 m, ular memanjat pohon terdekat (dalam 11 m, tinggi pohon 3 m ke atas) sampai tinggi hingga 3,8 m. Dari atas, jika sasaran dalam 13 m, ular **melompat menerkam** selama 0,65 detik, damage dasar 17. Turun lagi jika sasaran menjauh (lebih dari 30 m) atau setelah 16 detik.
- **Kekurangan:** darah kecil, lambat saat memanjat, lompatan bisa dihindari dengan bergerak ke samping.
- **Counter:** tembak saat memanjat (diam), ALAP dan GANESHO (damage ke hewan), hindari berdiri dekat pohon.

#### 5. Robot (siang dan malam)
- **Darah:** 9. **Gerak:** 2,8 m/s (mundur dan menyamping saat menembak).
- **Serangan:** tembakan, damage dasar 10, peluru 34 m/s, jeda tetap 1,5 s, jangkauan 24 m.
- **Counter:** berlindung di balik bangunan; jarak jauh.

#### 6. Serigala (malam)
- **Darah:** 8. **Gerak:** 6,2 m/s. Muncul **berpasangan** (setiap serigala memanggil satu serigala tambahan).
- **Serangan:** gigit damage dasar 9. **Terkam** (jarak 3 sampai 9 m, 0,5 detik, kecepatan 3x, jeda 3,2 s): damage dasar 15.
- **Kekurangan:** darah kecil. **Counter:** shotgun, ALAP, GANESHO, BUTO sebagai tameng.

#### 7. Alien (siang dan malam)
- **Darah:** 10. **Gerak:** 2,7 m/s. Laser damage dasar 4, peluru 55 m/s, jeda tetap 0,5 s, jangkauan 34 m (paling sering menembak).
- **Counter:** tembak dari jarak lebih dari 34 m.

#### 8. Elang (siang, terbang)
- **Darah:** 5. **Gerak:** 8 m/s, mengitari radius 14 m di ketinggian 13 m.
- **Skill otomatis (menukik):** jika sasaran dalam 45 m, menukik 17 m/s, cakar damage dasar 15 (jeda 4 detik, juga bila meleset).
- **Counter:** tembak saat menukik. ALAP dan NEON bisa menyerangnya.

#### 9. Monster (siang)
- **Darah:** 9. **Gerak:** 5,4 m/s. Humanoid bertanduk. Gigit damage dasar 8; terkam damage dasar 14 (jeda 3,2 s).
- **Counter:** tembak sebelum jarak 9 m.

#### 10. Tuyul (malam, baru)
- **Darah:** 6. **Gerak:** 4,6 m/s. Anak kecil botak berkulit hijau, bukan hantu (bisa kena semua senjata).
- **Serangan jarak jauh:** melempar batu, damage dasar 5, peluru 17 m/s, jeda 1,8 sampai 2,8 s, jangkauan 24 m. Mendekat sampai 2,4 m.
- **Skill otomatis (mencuri koin):** jika berada dalam 3 m darimu dalam keadaan hidup, koinmu **berkurang 2 per detik** (muncul peringatan saat pertama kali). **Pencurian berhenti** jika kamu menyorotnya dengan senter (jarak 22 m, kerucut sorot), dan hanya terjadi **saat koinmu di atas 25**.
- **Kekurangan:** darah kecil, damage batu kecil.
- **Counter:** bunuh sebelum dekat (prioritas tinggi), granat, shotgun. TEMONGGO dapat menjerat.

#### 11. Manusia Serigala (malam)
- **Darah:** 14. **Gerak:** 5,2 m/s. Gigit 13, terkam 19 (damage dasar).
- **Counter:** MBAHMO dan GANESHO tidak khusus; gunakan senapan, tameng RAMBO/BUTO.

#### 12. Kuntilanak (malam, hantu)
- **Darah:** 12. **Gerak:** 2,3 m/s, melayang dan menembus tembok.
- **Skill otomatis (teleportasi):** tiap 3,5 sampai 6,5 detik, jika jarak lebih dari 9 m, berpindah ke titik 40 sampai 60% lebih dekat, disertai tawa.
- **Serangan:** jeritan jarak 2,6 m, damage dasar 15, jeda 3 s, menimbulkan rasa takut (layar bergetar).
- **Kekurangan:** rentan **senter** (damage 1,6 darah per detik jika kena, jarak 22 m), NEON, MBAHMO.

#### 13. Pocong (malam, hantu)
- **Darah:** 12. **Gerak:** 4,2 m/s dengan melompat (siklus 1,2 s, melompat 0,75 s). Tubrukan jarak 2 m damage dasar 14, jeda 1,5 s.
- **Kekurangan:** senter, NEON, MBAHMO. Berhenti sesaat tiap lompatan.

#### 14. Bayangan Putih (malam, hantu, terbang)
- **Darah:** 10. **Gerak:** 3,4 m/s, terbang. **Skill otomatis (melesat):** jika sasaran 5 sampai 20 m, melesat 0,75 detik berkecepatan 4,4x, jeda 5 sampai 8 detik. Sentuhan damage dasar 10 (jeda 1,4 s).
- **Kekurangan:** senter, NEON, MBAHMO.

#### 15. Laser Robot (siang dan malam)
- **Darah:** 10. **Gerak:** 2,6 m/s. Laser 7 damage dasar beruntun 2 tembakan (jeda 0,15 s antar tembakan, 1,7 s antar rentetan), peluru 75 m/s, jangkauan 44 m.
- **Counter:** berlindung; satu tembakan sniper tidak membunuhnya (10 darah, sniper 13,5, tembak kepala langsung mati).

#### 16. Banaspati (malam, hantu, terbang, api)
- **Darah:** 8. **Gerak:** 3,6 m/s, melayang 2,6 m di atas sasaran, menjaga jarak 5 sampai 12 m.
- **Skill otomatis:** melempar bola api (parabola), damage dasar 6, jeda 1 s, jarak 3 sampai 24 m. Bola api menyalakan api lokal kecil yang tidak menyebar (damage api tidak dikali pengali gelombang). Sentuhan jarak 2,2 m damage dasar 12, jeda 1,5 s.
- **Kekurangan:** MBAHMO dengan air suci damage x3, senter, NEON.

#### 17. Harimau (siang)
- **Darah:** 10. **Gerak:** 6 m/s. Gigit 16, terkam 22 (damage dasar).
- **Kekurangan:** kena ALAP dan GANESHO (damage hewan). **Counter:** shotgun, BUTO.

#### 18. Singa (siang, baru)
- **Darah:** 12. **Gerak:** 6,4 m/s. Gigit 18, terkam 24 (damage dasar), jeda terkam 3,2 s. Peluang terkam mulai jarak 9 m.
- **Counter:** sama seperti harimau. Lebih berbahaya karena lebih cepat dan lebih kuat.

#### 19. Buaya (selalu, di danau)
- **Darah:** 16. **Gerak:** 2,4 m/s. Gigit damage dasar 10, jeda 1,8 s. Hanya menyerang kamu, hanya saat kamu di dekat danau.
- **Counter:** hindari tepian danau, tembak dari jauh.

#### 20. Beruang (siang)
- **Darah:** 28. **Gerak:** 3,6 m/s. Hantaman damage dasar 22, jeda 1,3 s, jarak 2,6 m, layar bergetar. Lebih sering menjatuhkan item (55%).
- **Counter:** senjata damage besar, BUTO, GANESHO.

#### 21. Mecha Robot (siang dan malam, maksimal 2 per gelombang)
- **Darah:** 24. **Gerak:** 1,5 m/s. Rentetan 3 tembakan damage dasar 7 (peluru 30 m/s, jeda tiap tembakan 0,15 s, jeda rentetan 2,6 s), jangkauan 30 m.
- **Counter:** lambat, tembak dari jauh, tembak kepala.

### Bos (muncul tiap 5 gelombang, urutan dari terlemah ke terkuat; bos siang hanya muncul saat siang, bos malam hanya saat malam, bos siang dan malam kapan saja; jika waktunya belum sesuai pada mode jam otomatis, bos menunggu dan waktu dipercepat)

Semua bos: skala tubuh besar, memanggil 2 musuh biasa tiap 14 detik (9 detik saat mengamuk di bawah 35% darah), bar darah di layar.

#### B1. Titan Mecha Robot, gelombang 5 (siang dan malam)
- **Darah:** 220 (dasar 110). **Gerak:** 1,5 m/s, skala 1,6. Rentetan 3 tembakan damage dasar 7 (peluru lambat 30 m/s), jeda 2,6 s, jangkauan 30 m.
- **Kekurangan:** sangat lambat dan damage kecil; berbahaya hanya jika berdiri diam.

#### B2. Mecha Drone, gelombang 10 (siang dan malam)
- **Darah:** 180 (dasar 90). **Gerak:** 4 m/s, mengorbit radius 30 m, ketinggian 9 m. Laser (peluru 95 m/s) meledak sebagai **serangan area** radius 5 m: kamu dan semua rekan AI di area kena 15 damage dasar (tanpa pengurangan jarak), jeda 3 s, jangkauan 80 m.
- **Kekurangan:** jauh dan sulit dijangkau pendek; **Counter:** sniper, berlindung di bangunan.

#### B3. Raksasa Batu, gelombang 15 (siang)
- **Darah:** 160 (dasar 80). **Gerak:** 1,9 m/s (2,7 saat mengamuk), skala 1,35.
- **Skill 1 (otomatis, lempar batu):** jika sasaran 6 sampai 34 m dan terlihat, melempar batu parabola, damage dasar 28 (area 4,5 m), jeda 3,2 s.
- **Skill 2:** pukulan jarak 5,5 m, damage dasar 25, jeda 1,5 s.
- **Kekurangan:** sangat lambat, tidak melompat. **Counter:** terus bergerak, tembak dari jauh, TEMONGGO (jaring 3 detik pada bos).

#### B4. Alfa Manusia Serigala, gelombang 20 (malam)
- **Darah:** 180 (dasar 90). **Gerak:** 5,2 m/s, skala 2,1. Gigit 13, terkam 19 (damage dasar), jeda terkam 3,2 s.
- **Catatan:** bos paling lemah serangannya di kategori monster.

#### B5. Penyihir Agung, gelombang 25 (siang dan malam)
- **Darah:** 160 (dasar 80). **Gerak:** 2,4 m/s, skala 2,1. Bola sihir (peluru 24 m/s, jeda 2,4 s, jangkauan 40 m) yang meledak menjadi **lingkaran api** radius 8 m selama 6 detik: semua di dalamnya (kamu dan rekan AI) kena 9 damage dasar per detik. Lingkaran bisa menumpuk jika bola ditembakkan berulang.
- **Kekurangan:** bos terakhir justru paling lemah dalam damage dan darah.

#### B6. UFO Raksasa, gelombang 30 (siang dan malam)
- **Darah:** 200 (dasar 100). **Gerak:** 3,2 m/s, orbit radius 34 m, ketinggian 15 m. Laser (peluru 90 m/s) meledak sebagai **serangan area** radius 7 m: kamu dan semua rekan AI di area kena 25 damage dasar, jeda 5 s, jangkauan 95 m.
- **Counter:** sniper, berlindung di bangunan, hindari tempat terbuka.

#### B7. Great Banaspati, gelombang 35 (malam)
- **Darah:** 240 (dasar 120). **Gerak:** 3,2 m/s, terbang melayang sekitar 6 m di atas sasaran, menjaga jarak 10 sampai 20 m. Skala 3,2. Hantu terbang, kena senter, NEON, dan MBAHMO (damage x2 × bos 1,5 = x3).
- **Skill otomatis:** melempar **bola api besar** (kecepatan lambat, parabola), damage dasar 10, jeda 1 s, jarak 3 sampai 42 m. Saat mengenai, selalu membuat api lokal dan dengan peluang **15%** per bola memicu **kebakaran hutan** (jika belum ada bencana lain berlangsung; dikurangi dari 60% karena bola kini 1 per detik). Sentuhan jarak 2,2 m damage dasar 30, jeda 6 s.
- **Kekurangan:** bola api lambat dan terlihat. **Counter:** DISAR (damage api ke tim menjadi 10%), MBAHMO, menjauhi hutan, vest, senter.

#### B8. Berserk Zombie, gelombang 40 (siang)
- **Darah:** 200 (dasar 100). **Gerak:** 5 m/s (7 saat mengamuk), skala 1,9.
- **Serangan:** hantaman jarak 3,2 m, damage dasar 22, jeda 0,9 s. Tidak memiliki terkam.
- **Counter:** ALAP (pusaran angin menggerus 5% darah tersisa per detik), TEMONGGO, mundur sambil menembak.

#### B9. Gendruwo Penguasa Hutan, gelombang 45 (malam)
- **Darah:** 220 (dasar 110). **Gerak:** 2,4 m/s, skala 1,5. Dihitung hantu oleh MBAHMO.
- **Skill otomatis (bantingan):** jika sasaran dalam 7 m, membanting tanah tiap 2 detik: damage area sampai 34 dasar (turun menurut jarak, jangkauan 9 m), rekan AI dalam 9 m terkena 16. Layar bergetar kuat.
- **Counter:** jaga jarak lebih dari 9 m, MBAHMO (damage x1,5), senter tidak berpengaruh (bukan hantu ringan), TEMONGGO.

#### B10. Berserk Monster, gelombang 50 (siang)
- **Darah:** 220 (dasar 110). **Gerak:** 8,5 m/s (11,9 saat mengamuk), skala 1,8, tercepat di antara bos.
- **Serangan:** gigit damage dasar 28 (jarak 3,4 m), **terkam** damage dasar 34 (kecepatan 3x, jeda 3,2 s). Satu serangan terkam saja bisa menghabiskan 68 darah di Normal gelombang 20.
- **Counter:** vest level 3, BUTO dan GANESHO sebagai tameng, TEMONGGO, ALAP, mundur ke tempat sempit.

### Cara melawan tiap golongan (ringkas)

- **Hantu (Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati):** senter (nyalakan, arahkan), NEON, MBAHMO. Tembus tembok.
- **Hewan (Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar):** ALAP, GANESHO (damage 7,5), GANESHO juga mengurangi damage mereka menjadi 25%.
- **Penembak jauh (Robot, Alien, Laser Robot, Mecha Robot, Drone, Tuyul, bos mesin):** berlindung, mendekat saat jeda, sniper dan HAYHA.
- **Terbang:** NEON, ALAP, PURCO, shotgun.
- **Bos besar:** TEMONGGO (jaring 3 detik), ALAP (pusaran angin, 5% darah tersisa per detik), BUNGLO (meniru kamu), PARASIT tidak bisa merasuki bos.

## Panduan agen AI: kekuatan, combo, kelemahan, dan counter

Berdasarkan angka terbaru. Aturan pilihan: maksimal 3 agen per permainan; hewan (RANGGO, ALAP, BUNGLO, GANESHO, TEMONGGO, PURCO, PARASIT) hanya boleh satu. "Counter" di sini berarti dua hal: musuh atau situasi yang paling mengalahkan agen itu, dan cara menutup kelemahannya.

Catatan umum:
- Musuh memilih sasaran berdasarkan jarak dikurangi prioritas. Prioritas tertinggi: BUTO dan GANESHO (45), RAMBO (30), RUSHO (18), NUUN (12), PARASIT saat boost (40), GEMINI (8), PURCO (5), kamu (3), TEMONGGO (−10), BUNGLO dan PARASIT setelah boost (−30); kelinci PARASIT tidak diincar sama sekali.
- Kamu hanya bisa terluka satu kali per detik. Tameng yang menarik serangan melindungi kamu.
- Pengali damage musuh naik sampai x3 di gelombang 26, jadi agen berdarah kecil cepat gugur di gelombang tinggi.

### Daftar agen (urut abjad)

#### ALAP (elang emas, darah 80%)
- **Kekuatan:** terbang 8 m/s, pusaran angin 10 detik (radius 13 m, cooldown 120 s) memangkas 5% darah tersisa per detik. Besar melawan bos.
- **Combo:** RUSHO + RAMBO + ALAP (bos), ALAP + HAYHA + BUTO.
- **Kelemahan:** hanya menyerang hewan (2 dmg), rapuh, hanya kena musuh jarak jauh dan terbang.
- **Counter:** Drone, Elang, Banaspati, Kelelawar. Tutup dengan NEON dan tameng.

#### BUNGLO (bunglon, darah 60%)
- **Kekuatan:** berubah menjadi kamu 12 detik. Otomatis memilih senjata terbaik dari semua senjata yang kamu punya (damage x1,2, jeda tembak /1,2, memakai peluru milikmu dan pindah senjata jika habis), darah 120. Dengan senapan serbu atau senapan mesin, DPS-nya sekitar 55 sampai 88, jauh di atas agen mana pun (RAMBO 9). Cooldown 120 s berkurang oleh Helm (terendah 60 s). Paling jarang diincar (prioritas −30). Termasuk agen terkuat jika kamu punya banyak senjata, terutama bersama RANGGO (10 slot).
- **Combo:** BUNGLO + RUSHO + RAMBO. BUNGLO + BUTO (aman).
- **Kelemahan:** aktif 10% sampai 20% waktu (12 detik per 120 sampai 60 detik), lambat dan rapuh sebagai bunglon, bencana mengincarnya saat berubah, setelah kembali darahnya dibagi dua. Kekuatannya bergantung pada senjata yang kamu punya: dengan pisau dan busur saja hanya sekitar 8 sampai 15 DPS.
- **Counter:** bencana saat berubah, sniper musuh jarak jauh. Gunakan skill saat tidak ada bencana.

#### BUTO (raksasa, darah 350%)
- **Kekuatan:** tank terbaik, prioritas 45, memukul dekat 1 DPS. Membuat agen rapuh dan kamu tidak diserang.
- **Combo:** BUTO + RUSHO + HAYHA, BUTO + RAMBO + NUUN, BUTO + GEMINI.
- **Kelemahan:** gerak 2,08 m/s (lambat), damage sangat kecil.
- **Counter:** penembak jauh dan terbang, hantu menembus dia, bola api Banaspati. Tutup dengan NEON, HAYHA, atau NUUN.

#### DISAR (robot anti bencana, darah 120%)
- **Kekuatan:** damage semua bencana ke tim tinggal 30% (peluang 25% tinggal 20%), perahu banjir, pagar tornado, shield petir, parasut, mantol api. Kebal efek bencana.
- **Combo:** DISAR + MBAHMO + RAMBO. DISAR + HAYHA (aman di bencana).
- **Kelemahan:** tidak ikut bertarung, tidak membantu melawan musuh biasa, tidak berpengaruh pada badai salju abadi.
- **Counter:** gelombang tanpa bencana; bos berat seperti Berserk Monster. Tutup dengan tameng dan damage tinggi.

#### GANESHO (gajah, hewan, darah 150%)
- **Kekuatan:** damage dari musuh hewan ke tim hanya 25%. Pukulan 7,5 ke hewan dan 2,4 ke lainnya tiap 3 detik. Skill Getaran Tanah (90 s): 10 damage ke musuh darat dan 5 ke musuh udara dalam 16 m, lalu 8 detik memukul 2x lebih cepat. Saat tornado, semua rekan merapat ke kamu dan kamu tidak bisa diterbangkan. Tank (prioritas 45).
- **Combo:** GANESHO + RAMBO + RUSHO untuk gelombang siang yang penuh hewan. GANESHO + HAYHA + BUTO (aman, HAYHA menembak dari jauh). Memakai slot hewan, jadi tidak bisa bersama ALAP, TEMONGGO, RANGGO, PURCO, PARASIT, atau BUNGLO.
- **Kelemahan:** lambat, damage biasa kecil, tidak memukul musuh terbang tinggi, memakai slot hewan.
- **Counter:** musuh jarak jauh dan terbang tinggi, hantu, malam hari. Tutup dengan NEON, MBAHMO, atau HAYHA.

#### GEMINI (kembaran, darah 100%)
- **Kekuatan:** mengerjakan misi sendiri, antar barang, busur dan belati. Tiap misi selesai: koin misi +50% dan peluang 40% senjata mahal.
- **Combo:** MAFIA + GEMINI + RUSHO (ekonomi), GEMINI + BUTO (aman di dekat tameng).
- **Kelemahan:** DPS rendah (busur 1,8, belati 6,4), harus dalam 26 m untuk misi.
- **Counter:** semua musuh yang mengejar; Tuyul, serigala. Tutup dengan tameng dan jangan menjauh dari area misi.

#### HAYHA (sniper, darah 80%)
- **Kekuatan:** 50 Cow damage 18 per tembakan dari jarak sampai 100 m, bersembunyi di semak, sangat baik melawan bos dan musuh jauh.
- **Combo:** BUTO + RUSHO + HAYHA, RUSHO + HAYHA + TEMONGGO, NINJA + HAYHA.
- **Kelemahan:** reload 10 detik, lemah jarak dekat, jika tidak ada semak damage turun.
- **Counter:** musuh cepat dan terkam (Berserk Monster, Singa, Harimau), serta musuh terbang. Tutup dengan tameng dan TEMONGGO.

#### MAFIA (berjas hitam, darah 100%)
- **Kekuatan:** koin dari musuh dan misi serta harga jual +50% selama hidup, dan bisa jual beli di mana saja tanpa ke toko. Mempercepat membeli Vest, Helm, dan senjata.
- **Combo:** MAFIA + GEMINI + RUSHO. MAFIA + RANGGO (peluang tembak lebih banyak, slot besar).
- **Kelemahan:** pistol hanya 0,9 DPS, tidak melindungi.
- **Counter:** musuh yang menyerang dari mana saja; Tuyul mencuri koin dan menghapus keuntungan. Jaga dengan tameng dan bunuh Tuyul lebih awal.

#### MBAHMO (orang tua batik, darah 100%)
- **Kekuatan:** air suci ke hantu (damage 2, Banaspati x3, Great Banaspati x3), 25% bencana dibatalkan, damage bencana −35%.
- **Combo:** NEON + MBAHMO + RUSHO (malam melawan hantu), DISAR + MBAHMO + RAMBO.
- **Kelemahan:** tidak melawan musuh selain hantu.
- **Counter:** gelombang siang dan musuh non-hantu (zombie, harimau). Tutup dengan RAMBO dan RUSHO.

#### NEON (robot lampu, darah 50%)
- **Kekuatan:** lampu malam, hantu dalam 18 m kehilangan 4% darah tersisa per detik, laser 1 DPS siang dan 2 DPS malam ke musuh terbang.
- **Combo:** NEON + MBAHMO + RUSHO. NEON + RAMBO (RAMBO lemah vs terbang, NEON menutup).
- **Kelemahan:** siang hari lampu mati, tidak menyerang darat, hanya terluka serangan udara.
- **Counter:** siang hari dan musuh darat. Tutup dengan RAMBO atau RUSHO.

#### NINJA (pedang, darah 80%)
- **Kekuatan:** gerak 7,4 m/s (tercepat), pedang 6,9 DPS, tim menghilang 5 detik (cooldown 120 s) yang membuat musuh kehilangan sasaran, dan seluruh tim +20% gerak selama itu.
- **Combo:** RUSHO + RAMBO + NINJA. NINJA + HAYHA: tim menghilang saat HAYHA menembak.
- **Kelemahan:** tidak menyerang penembak jauh dan musuh terbang, rapuh.
- **Counter:** semua musuh jarak jauh dan terbang, serta bos mesin (Mecha Drone, UFO). Tutup dengan HAYHA, NEON, atau ALAP.

#### NUUN (perawat, darah 60%)
- **Kekuatan:** menyembuhkan 0,5% per detik terus; saat kamu diam, rekan 3% dan kamu 1,5% per detik.
- **Combo:** BUTO + RAMBO + NUUN, RUSHO + RAMBO + NUUN.
- **Kelemahan:** rapuh, hanya jarak dekat (pisau 4 DPS), efek besar hanya saat kamu diam.
- **Counter:** serangan area dan jarak jauh (Drone, UFO, bola api), bantingan Gendruwo. Lindungi dengan BUTO dan jangan biarkan menjadi sasaran.

#### PARASIT (kelinci berjamur)
- **Kekuatan:** merasuki musuh terkuat (bukan bos, bukan terbang, bukan hantu), 11 detik darah 500% dan damage 250% dari musuh asal (jadi sasaran utama musuh), lalu menjadi sekutu permanen berdarah dan berdamage 100% musuh asal (lemah, sasaran paling akhir). Kelinci sangat rapuh tapi tidak diincar musuh. Cooldown 100 detik.
- **Combo:** PARASIT + RUSHO + RAMBO (musuh sekutu memperkuat tim). PARASIT + BUTO.
- **Kelemahan:** kelinci tidak bisa menyerang, skill gagal jika tidak ada musuh dalam 30 m.
- **Counter:** gelombang bos dan musuh terbang. Pakai skill saat ada Beruang, Mecha Robot, atau Singa. Raksasa dan Gendruwo hanya muncul sebagai bos, jadi tidak bisa dirasuki. Jika cooldown selesai dan tidak ada musuh yang lebih kuat dari yang sedang dirasuki, dia masuk mode boost lagi.

#### PURCO (landak, darah 120%)
- **Kekuatan:** duri 20 m yang mengenai semua jenis musuh, Duri Badai 30 (dekat) sampai 12 (tepi) per musuh di radius 20 m (6 s, cooldown 120 s). Bagus melawan kerumunan musuh kecil.
- **Combo:** PURCO + RUSHO + RAMBO (Duri Badai menambah damage saat musuh bergerombol).
- **Kelemahan:** damage biasa 0,8 per detik, skill sekali per 2 menit.
- **Counter:** musuh berdarah besar (Beruang 28, bos), musuh yang tidak perlu didekati. Tutup dengan damage besar dari RAMBO atau HAYHA.

#### RAMBO (tentara, darah 150%)
- **Kekuatan:** shotgun sampai 9,4 DPS di jarak 11 m, pentungan 5,5 DPS, darah besar, diincar kedua setelah BUTO dan GANESHO. Peluru tidak habis.
- **Combo:** RUSHO + RAMBO + NINJA (damage tim tertinggi), RUSHO + RAMBO + RANGGO, BUTO + RAMBO + NUUN (paling tahan lama), RUSHO + RAMBO + ALAP (cocok untuk bos).
- **Kelemahan:** lemah di jarak jauh (efektif penuh sampai 11 m, turun sampai 20% di 23 m), reload 2,4 s, tidak bisa melawan musuh terbang tinggi.
- **Counter:** Drone, Elang, UFO, Mecha Drone (terbang), penembak jauh (Mecha Robot, Laser Robot, Alien). Tutup dengan HAYHA atau NEON dan pilih lokasi dengan banyak penghalang.

#### RANGGO (kuda, tidak bisa mati)
- **Kekuatan:** +20% gerak dan jeda serang −10% untuk semua rekan, slot senjata 10, peluru x4, tidak diserang. Saat kamu kalah, RANGGO kabur ke tempat paling aman dan kamu muncul di dekatnya jika memilih LANJUTKAN.
- **Combo:** RUSHO + RAMBO + RANGGO, RANGGO + HAYHA + NINJA.
- **Kelemahan:** tidak bertarung dan memakai satu slot hewan.
- **Counter:** tidak ada yang melawannya langsung. Kelemahan: kalau tidak banyak rekan petarung, bonusnya kecil.

#### ROBOTO (robot humanoid, darah 150%)
- **Kekuatan:** armor otomatis 15 detik saat nyawamu di bawah 20%: serangan musuh melukai Roboto (Rompi tetap berlaku), kamu pulih 1 HP per detik dan damage +50%.
- **Combo:** ROCKY (dua pertahanan berurutan), NUUN, medkit.
- **Kelemahan:** kecepatan 75% dan tidak bisa lari selama armor, serangan sendiri hanya 1,7 per detik, cooldown 100 detik.
- **Counter:** bos berdamage besar dan serangan beruntun yang menghabiskan tameng.

#### ROCKY (batu di atas kepala, tidak bisa mati)
- **Kekuatan:** 9 detik tim kebal di dalam batu dan memantulkan 50% serangan. Jendela aman untuk memakai Medkit.
- **Combo:** Medkit, ROBOTO, NUUN (setelah batu pecah).
- **Kelemahan:** tim tidak bisa menyerang atau bergerak di dalam, bencana tetap 66,6%, pantulan kecil pada bos.
- **Counter:** bencana (petir, topan, banjir) dan kerumunan yang menunggu di luar.

#### RUSHO (pegulat, darah 125%)
- **Kekuatan:** damage seluruh tim +15% (ke hantu −15%), damage diterima tim −10%, kapak 6 DPS.
- **Combo:** dengan hampir semua agen. Terbaik dengan RAMBO + NINJA, RAMBO + RANGGO, dan HAYHA + TEMONGGO.
- **Kelemahan:** serangan lambat, tidak bisa menyerang musuh terbang. Bila gugur, bonus hilang 30 detik.
- **Counter:** bos berserk dan terkam besar (Berserk Monster, Gendruwo) menghabiskan darahnya. Lindungi dengan BUTO sebagai tameng atau jaring TEMONGGO.

#### TEMONGGO (laba-laba, darah 70%)
- **Kekuatan:** jaring otomatis 3 detik per 4 detik, jaring massal 8 detik (bos 3 detik) radius 20 m, cooldown 120 s. Pengendali kerumunan terbaik.
- **Combo:** RUSHO + HAYHA + TEMONGGO, TEMONGGO + RAMBO + NINJA (musuh diam, tim menghabisi).
- **Kelemahan:** tidak berdamage, tidak menjerat musuh terbang dan hantu.
- **Counter:** gelombang terbang dan hantu (Drone, Elang, Kelelawar, Banaspati). Tutup dengan NEON atau MBAHMO.

#### WILSON (bola hitam putih, darah 50%)
- **Kekuatan:** damage naik sampai 10,8 per detik (14,5 dengan kritis) setelah 20 kill, menghindar 35%, gerak cepat.
- **Combo:** RUSHO (+15% damage tim, hantu −15%), RAMBO yang menjaga garis depan.
- **Kelemahan:** hanya jarak dekat, rapuh, tidak menghindari area dan bencana, tumpukan turun 10 saat gugur.
- **Counter:** penembak jauh dan musuh terbang, bos dengan serangan area.

### Ringkasan cepat

| Peran | Pilihan terbaik |
|---|---|
| Tank utama | BUTO, GANESHO, RAMBO |
| Penambah damage tim | RUSHO, RANGGO |
| Damage tertinggi | NINJA, RAMBO, HAYHA |
| Anti bos | ALAP, TEMONGGO, HAYHA |
| Anti hantu | MBAHMO, NEON |
| Anti terbang | NEON, ALAP |
| Anti bencana | DISAR, MBAHMO |
| Ekonomi | MAFIA, GEMINI |
| Penyembuh | NUUN |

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

Ada 18 agen. Maksimal 3 dipilih per permainan, tiap agen sekali. Agen hewan (KUDA, ALAP, BUNGLO, TEMONGGO, PURCO, PARASIT) hanya boleh satu, dan tombol kemampuannya dipakai bersama (kiri granat ledak, atau tombol B). MATENGGA hewan tetapi tidak memakai slot itu.

### Aturan umum

- **Darah:** 100% = 100 poin (nyawamu juga 100). Musuh dan bencana menyerang agen juga. Setelah terkena serangan, agen kebal 0,5 detik. Agen gugur kembali setelah 30 detik di dekatmu.
- **Kecepatan:** kecepatan jalanmu 4,5 m/s (100%). Sepatu (Shoes) level 1/2/3 menaikkan kecepatan agen x1,1 / x1,25 / x1,5.
- **Jeda serang dan cooldown:** Helm level 1/2/3 mengalikan jeda serang dan cooldown skill dengan 0,9 / 0,75 / 0,5. Pengecualian: cooldown BUNGLO tetap 120 detik.
- **Damage:** semua damage rekan dikali 1,3 jika ROSA hidup. Satuan damage sama dengan senjatamu (zombie Normal berdarah 6, harimau 10, beruang 28).
- **Prioritas diincar:** musuh memilih sasaran berdasarkan jarak dikurangi prioritas (dalam 48 m). Makin besar angkanya makin sering diincar. Kamu sendiri bernilai 3. Angka minus = paling terakhir diincar.
- **Jarak maksimal dari kamu:** tiap agen tidak mau menjauh melebihi batas ini (kolom Jarak Ikut). Jika terlalu jauh (55 m), agen langsung diteleport ke dekatmu.
- **Peluru:** semua agen berpeluru tidak habis.

### Ringkasan

| Agen | Darah | Gerak (m/s dan %) | Skill | Aktif | Lama skill | Cooldown | Jarak ikut |
|---|---|---|---|---|---|---|---|
| ALAP | 80% | 8 (178%), terbang | Pusaran angin | Manual | 10 s | 120 s | 10 m |
| BUNGLO | 60% | 3,15 (70%) | Berubah jadi kamu | Manual | 20 s | 120 s (tetap) | 10 m |
| BUTO | 250% | 2,08 (46%) | Tidak ada | - | - | - | 16 m |
| DISAR | 120% | 5,0 (111%) | Anti bencana | Otomatis | Selama bencana | - | 8 m |
| GEMINI | 100% | 5,0 (111%) | Misi dan antar barang | Otomatis | - | - | 26 m |
| HAYHA | 80% | 4,6 (102%) | Sembunyi di semak | Otomatis | maks 10 s | - | 18 m |
| KUDA | 100% (tidak bisa mati) | 6,8 (151%) | Slot senjata +5, peluru x4 | Pasif | Selalu | - | 8 m |
| MAFIA | 100% | 5,0 (111%) | Koin dan harga jual +50% | Pasif | Selalu | - | 16 m |
| MATENGGA | 150% | 3,15 (70%) | Kurangi damage binatang 30% | Pasif | Selalu | - | 12 m |
| MBAH | 100% | 4,4 (98%) | Batalkan bencana 35% | Otomatis | Tiap bencana | - | 14 m |
| NEON | 50% | Mengikuti kamu | Lampu malam, lukai hantu | Otomatis | Malam | - | 3 m (di atasmu) |
| NINJA | 80% | 7,4 (164%) | Tim menghilang | Otomatis | 5 s | 120 s | 18 m |
| NUN | 60% | 5,0 (111%) | Menyembuhkan | Otomatis | Saat kamu diam | - | 8 m |
| PARASIT | 60% (kelinci) | 5,5 (122%) | Merasuki musuh | Manual | 10 s (5x), lalu permanen | 120 s | 12 m |
| PURCO | 120% | 4,5 (100%) | Duri Badai | Manual | 6 s | 120 s | 9 m |
| RAMBO | 150% | 5,0 (111%) | Tidak ada | - | - | - | 14 m |
| ROSA | 125% | 4,4 (98%) | Tim +30% | Pasif | Selalu | - | 12 m |
| TEMONGGO | 70% | 6,0 (133%) | Jaring massal | Manual (+ otomatis) | 10 s | 120 s | 10 m |

### Detail per agen

#### ALAP (elang emas, hewan)
- **Darah:** 80%. **Gerak:** 8 m/s, terbang (1,6x saat mengejar). Diincar hanya oleh musuh jarak jauh dan terbang.
- **Serangan otomatis:** cakar, damage 2 sekali serang, jeda 1,5 s (1,33 per detik), jarak 2,6 m. Hanya melawan **binatang**: Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Manusia Serigala, dalam 14 m darimu.
- **Skill manual (tombol hewan / B):** Pusaran Angin, 10 detik, cooldown 120 s, radius 13 m. Musuh terdorong keluar (16 m/s). Musuh yang menyentuh pusaran kehilangan **5% dari darah tersisa per detik** (50 darah menjadi 47,5 dalam 1 detik). Kuat melawan musuh berdarah besar dan bos.
- **Kekurangan:** tidak melawan hantu, robot, dan manusia. Rapuh.

#### BUNGLO (bunglon hijau, hewan)
- **Darah:** 60%. **Gerak:** 3,15 m/s (70%). Paling terakhir diincar (prioritas -30).
- **Serangan otomatis:** lidah, damage 2,4 sekali serang (damage pisau), jeda 1,5 s (1,6 per detik), jarak 4,2 m. Musuh darat dalam 14 m.
- **Skill manual:** berubah menjadi kamu selama 20 detik, cooldown 120 s (tetap). Memakai semua senjatamu dengan damage, kecepatan, jeda tembak, reload, dan darah 120% (darah 120, gerak 5,4 m/s). Musuh terjauh 95 m. Saat berubah dia paling diincar (prioritas 60) dan bencana juga mengincarnya. Setelah kembali, darah dibagi dua.
- **Kekurangan:** lambat, sangat rapuh dalam wujud bunglon.

#### BUTO (raksasa hijau)
- **Darah:** 250%. **Gerak:** 2,08 m/s (46%). Prioritas diincar 45 (di atas Rambo).
- **Serangan:** pukulan, damage 2,8 sekali serang, jeda 2,75 s (1,0 per detik), jarak 2,7 m. Musuh darat dalam 32 m.
- **Kekurangan:** lambat, tidak bisa melawan musuh jarak jauh atau terbang. Berfungsi sebagai tameng.

#### DISAR (robot anti bencana)
- **Darah:** 120%. **Gerak:** 5,0 m/s. Tidak menyerang.
- **Skill otomatis:** perahu saat banjir, pagar anti tornado, shield badai (anti petir), parasut otomatis saat jatuh, mantol saat kebakaran hutan. **Damage semua bencana ke tim tinggal 10%** (tim termasuk kamu).
- **Kekurangan:** tidak ikut bertarung.

#### GEMINI (kembaranmu)
- **Darah:** 100%. **Gerak:** 5,0 m/s. Prioritas 8.
- **Serangan:** busur, damage 2,6 (kepala x2,2, peluang kepala 18%), jeda 0,75 s (3,5 per detik), jangkauan 34 m, jarak optimal 8 sampai 34 m (mundur jika musuh lebih dekat dari 8 m). Akurasi dasar 80%.
- **Skill otomatis:** mengerjakan misi (berdiam di genset, ambil jimat, tembak tong meledak, ambil dan antar barang senjata atau perlengkapan) dalam 26 m.
- **Kekurangan:** damage kecil, tidak ada perlindungan khusus.

#### HAYHA (sniper hitam)
- **Darah:** 80%. **Gerak:** 4,6 m/s.
- **Serangan:** 50 Cow, damage 18 (kepala x2,4, peluang kepala 28%), jeda 1,5 s (12 per detik saat menembak), magasin 5, reload 7 s. Rata-rata dengan reload sekitar 6,2 per detik. Jangkauan sampai 150 m. Akurasi dasar 78%.
- **Skill otomatis:** bersembunyi di semak saat ada musuh dalam 45 m. Mencari semak dalam 20 m darinya. Saat bersembunyi tidak terlihat dan menembak dari sana. Menyingkir jika musuh lebih dekat dari 20 m.
- **Kekurangan:** reload sangat lama, lemah jarak dekat, damage turun jika semak tidak ada.

#### KUDA (hewan)
- **Darah:** 100%, tidak bisa mati dan tidak diincar. **Gerak:** 6,8 m/s.
- **Pasif:** slot senjata 10 (biasa 5), batas peluru x4. Tidak menyerang dan tidak punya tombol.
- **Kekurangan:** tidak bertarung.

#### MAFIA (berjas hitam)
- **Darah:** 100%. **Gerak:** 5,0 m/s.
- **Serangan:** pistol, damage 1,17 (kepala x2, peluang 12%), jeda 2 s (0,59 per detik), magasin 12, reload 1,96 s. Jarak optimal 7 sampai 16 m, jangkauan 34 m. Akurasi dasar 78%.
- **Pasif:** selama hidup, koin dari musuh dan misi serta harga jual barang naik 50%.
- **Kekurangan:** damage sangat kecil.

#### MATENGGA (gajah)
- **Darah:** 150%. **Gerak:** 3,15 m/s (70%). Prioritas diincar 45 (setara BUTO).
- **Serangan:** belalai/tubrukan, jeda 3 s, jarak 2,9 m. **Ke binatang** (Serigala, Harimau, Beruang, Buaya, Ular, Singa): damage 10 (200% dari damage normal 5), 3,3 per detik. **Ke musuh lain:** damage 1 (20%), 0,33 per detik. Hanya musuh darat dalam 26 m.
- **Pasif:** damage dari binatang ke seluruh tim berkurang 30%.
- **Kekurangan:** lambat, serangan jarang, tidak bisa memukul Elang (terbang) atau musuh terbang lain.

#### MBAH (orang tua berbaju batik)
- **Darah:** 100%. **Gerak:** 4,4 m/s.
- **Serangan otomatis:** sihir, damage 1,2 sekali serang, jeda 1,2 s (1 per detik), jarak optimal 6 sampai 14 m, jangkauan 20 m, menembus tembok. Hanya **hantu**: Kuntilanak, Pocong, Bayangan Putih, Banaspati, dan Gendruwo.
- **Pasif bencana:** tiap bencana (tornado, kebakaran hutan, banjir, badai) punya peluang 35% dibatalkan tepat saat peringatan habis. Jika tetap terjadi, damage bencana ke tim berkurang 35% (bertumpuk dengan DISAR: tersisa 6,5%).
- **Kekurangan:** tidak melawan musuh selain hantu.

#### NEON (robot lampu)
- **Darah:** 50%, hanya terluka serangan udara (tembakan Drone dan musuh terbang, cakaran Elang, sentuhan Bayangan Putih, tembakan Banaspati). **Gerak:** selalu melayang di atasmu, tidak bisa diincar musuh darat.
- **Pasif malam:** lampu menyala (tanpa cooldown) saat gelap. Hantu dalam 18 m (Kuntilanak, Pocong, Bayangan Putih, Banaspati) kehilangan **2% dari darah tersisa per detik**.
- **Serangan otomatis:** laser, damage 0,6, jeda 1,4 s (0,43 per detik), jangkauan 32 m. Hanya musuh terbang.
- **Kekurangan:** siang hari lampu mati, tidak bisa menyerang musuh darat.

#### NINJA (berpakaian merah)
- **Darah:** 80%. **Gerak:** 7,4 m/s (tercepat).
- **Serangan:** pedang, damage 4,5, jeda 0,65 s (6,9 per detik), jarak 1,9 m. Musuh darat yang tidak menembak (jarak jauh dilewati), dalam 26 m.
- **Skill otomatis:** tim menghilang 5 detik (musuh kehilangan sasaran), aktif saat ada musuh waspada dalam 22 m (jarak jauh) atau 9 m (jarak dekat). Cooldown 120 s.
- **Kekurangan:** tidak melawan penembak jauh atau musuh terbang. Rapuh.

#### NUN (perawat)
- **Darah:** 60%. **Gerak:** 5,0 m/s. Prioritas diincar 12.
- **Serangan:** pisau, damage 3,2, jeda 0,8 s (4 per detik), jarak 1,9 m. Musuh darat dalam 14 m.
- **Pasif:** jika kamu diam (tidak bergerak, tidak menembak, tidak reload, tidak terkena serangan 2,5 detik), menyembuhkan kamu 1 nyawa per detik dan tim 1% darah maksimal per detik.
- **Kekurangan:** rapuh, hanya jarak dekat.

#### PARASIT (kelinci berjamur, hewan)
- **Darah kelinci:** 60%. **Gerak:** 5,5 m/s. Prioritas -30 (paling akhir diincar). Wujud kelinci **tidak bisa menyerang**.
- **Skill manual:** merasuki musuh terkuat (darah tertinggi) yang bukan bos, bukan musuh terbang, dan bukan hantu, dalam 30 m darimu. Musuh itu hilang dari pihak musuh dan menjadi temanmu dengan jamur di kepala. Cooldown 120 s.
  - **10 detik pertama:** darah dan damage 5x.
  - **Setelah itu:** kembali normal (darah dibagi 5, tetap sisa proporsional) dan tetap membela kamu sampai gugur.
  - **Darah wujud:** 100 x (darah musuh pada kesulitan itu / 6), batas 50 sampai 400. Contoh Normal: zombie 100, harimau 167, beruang dan Mecha Robot 400 (x5 = 2000 saat penguatan).
  - **Damage:** jarak dekat = damage gigit musuh x0,25 per serangan (jeda 1,1 s). Contoh zombie 2,5 (12,5 saat 5x), harimau 4 (20), beruang 5,5 (27,5). Jarak jauh = damage tembak musuh x0,25 dengan jeda aslinya.
  - **Gerak:** kecepatan musuh itu, minimal 4,4 m/s. Prioritas diincar 10 (setelah NUN).
  - **Jika gugur:** 30 detik kemudian kembali menjadi kelinci tanpa serangan.
- **Kekurangan:** hanya satu hewan, tidak bisa merasuki bos, tidak ada musuh dekat = skill gagal (cooldown tidak terpakai).

#### PURCO (landak)
- **Darah:** 120%. **Gerak:** 4,5 m/s. Prioritas 5.
- **Serangan otomatis:** duri, damage 1,6 sekali serang, jeda 2 s (0,8 per detik), jangkauan 20 m, jarak optimal 5 sampai 14 m. Semua musuh, darat dan terbang, harus terlihat.
- **Skill manual:** Duri Badai 6 detik, cooldown 120 s. Semua musuh dalam radius 14 m darinya terkena 0,6 tiap 0,3 s (2 per detik, total 12 per musuh), serentak.
- **Kekurangan:** damage duri kecil, tidak sekuat serangan massal tanpa skill.

#### RAMBO (tentara)
- **Darah:** 150%. **Gerak:** 5,0 m/s. Prioritas diincar 30 (paling diincar setelah BUTO).
- **Serangan:** shotgun, 8 peluru x 1,65 (sekitar 10 per tembakan pada akurasi 70%, maksimal 13), jeda 1,05 s (sekitar 9,4 per detik), magasin 6, reload 2,4 s (rata-rata dengan reload sekitar 6,8 per detik). Efektif penuh di jarak sampai 11 m, turun sampai 20% di 23 m, jangkauan 19 m. Pentungan jarak dekat: damage 3,6, jeda 0,65 s (5,5 per detik), jarak 2,8 m.
- **Perilaku:** mundur jika musuh kurang dari 4 m, maju jika lebih dari 10 m.
- **Kekurangan:** lemah di jarak jauh, reload lama.

#### ROSA (pegulat)
- **Darah:** 125%. **Gerak:** 4,4 m/s. Prioritas diincar 18.
- **Serangan:** kapak, damage 9, jeda 1,5 s (6 per detik), jarak 2,2 m. Musuh darat dalam 28 m.
- **Pasif:** semua damage rekan x1,3 dan damage yang diterima tim dibagi 1,3 (berkurang sekitar 23%).
- **Kekurangan:** serangan lambat, tidak bisa menyerang musuh terbang.

#### TEMONGGO (laba-laba, hewan)
- **Darah:** 70%. **Gerak:** 6,0 m/s. Prioritas -10.
- **Otomatis:** menembak jaring ke satu musuh darat dalam 24 m tiap 4 s, musuh terjerat dan diam 3 detik. Tidak ada damage. Menjaga jarak minimal 7 m.
- **Skill manual:** jaring radius 20 m darimu, semua musuh darat terjerat **10 detik** (bos darat juga), cooldown 120 s. Musuh terjerat tetap bisa dilukai oleh seranganmu.
- **Kekurangan:** tidak berdamage, musuh terbang dan hantu tidak terjerat.

### Catatan perbandingan cepat

- **Penjaga tim:** BUTO, MATENGGA, RAMBO (diincar duluan). Agen yang paling aman: BUNGLO biasa, PARASIT kelinci, TEMONGGO.
- **Tertinggi damage per detik:** NINJA 6,9, ROSA 6,0, RAMBO 5,5 sampai 9,4, HAYHA 6,2 sampai 12, tetapi tiap agen punya syarat musuh (lihat Bisa menyerang).
- **Khusus hantu:** MBAH dan NEON. **Khusus binatang:** ALAP dan MATENGGA. **Khusus musuh terbang:** NEON.

Menu awal di PC kini dua kolom tanpa scroll (tombol dua kali lebih besar). Petunjuk keyboard dan mouse dipindah ke tombol (i), slide Keyboard & Mouse.

Tampilan (tombol, peta, popup, HUD) otomatis menyesuaikan resolusi layar. Acuan PC: jendela sekitar 1912x957 (layar 1920x1080). Acuan HP (landscape): 800x320. Layar lain diskalakan proporsional.

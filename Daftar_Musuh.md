## Daftar Musuh (lengkap, dari yang paling mudah sampai bos terkuat)

## Sistem Babak dan Gelombang (terbaru)

Permainan terdiri dari 5 babak, tiap babak 10 gelombang. **Popup tema muncul sebelum gelombang 1, 11, 21, 31, dan 41** (game dijeda sampai kamu menekan MULAI).

| Babak | Gelombang | Siang / malam | Musuh |
|---|---|---|---|
| 1. Wabah Zombie | 1 sampai 10 | 80% / 20% | 12 varian: zombie biasa, cepat (3), kuat (5), pelempar (6), pelindung (8), Zombie Tulang (4), Kelinci Zombie (1), Rusa Zombie (3), Burung Zombie (6), Zombie Rusa Tulang (9), Robot Gigant Tank (10), Zombie Gajah (10) |
| 2. Hutan Mutasi | 11 sampai 20 | 65% / 35% | 12 varian: monster biasa, cepat, Monster Gajah, penyergap, racun, dan 7 hewan mutasi (siang: harimau, singa, beruang, ular, elang; malam gel. 17-18: serigala, kelelawar) |
| 3. Invasi Mesin | 21 sampai 30 | 60% / 40% | 12 varian: robot, robot cepat, Alien Gemuk, Robot Penghancur, drone, drone berat, Drone Pemburu, laser robot, Robot Anjing, alien, Robot Tank, mecha robot |
| 4. Kebangkitan Gaib | 31 sampai 40 | 35% / 65% | 12 varian: Kuntilanak, Bayangan Putih, Pocong, Tuyul, Banaspati, Gundul Pringis, Kuntilanak Merah, Wewe Gombel, Pocong Hitam, Kuyang, Hantu Kabut, Banaspati Biru |
| 5. Kiamat dan Penguasa Dunia | 41 sampai 50 | 50% / 50% | 12 varian campuran: zombie, zombie pelempar, Kuntilanak Hitam, Robot Gigant Tank, monster, Monster Gajah, robot, Alien Gemuk, mecha robot, Kuntilanak, Pocong, Banaspati |

**Varian musuh** (angka relatif terhadap musuh dasar):

| Varian | Darah | Damage | Kecepatan |
|---|---|---|---|
| Zombie cepat | x0,67 | x0,83 | x2,2 |
| Zombie kuat | x2,5 | x2 | x0,82 |
| Zombie pelindung | x2,2 | x1,33 | x0,88 |
| Zombie pelempar | x1,2 | melempar batu 5 dari 24 m | sama |
| Zombie Tulang | x0,93 | melempar tulang 6 dari 22 m, jeda 2 s | sama |
| Rusa Zombie | x1,1 | gigit 7, terkam 13 | x2,7 dari zombie |
| Kelinci Zombie | x0,44 | gigit 4, terkam 10 | x3,2 dari zombie |
| Burung Zombie | x0,55 | mematuk 8, menukik dari udara | terbang |
| Monster cepat | x0,65 | x0,9 | x1,3 |
| Monster kuat | x2,2 | x1,7 | x0,6 |
| Monster penyergap | x0,85 | x1,35 | x0,95 |
| Monster racun | x0,9 | melempar racun 6 dari 26 m | x0,5 |
| Robot berat | x2,3 | x1,5 | x0,55 |
| Zombie Gajah | x3,2 | x2 | x0,7, ukuran x1,5, berbelalai dan bergading |
| Zombie Rusa Tulang | x2,4 | x1,6 | ukuran x1,25, putih tulang |
| Monster Gajah | x2,2 | x1,7 | x0,6, ukuran x1,35, berbelalai dan bergading |
| Alien Gemuk | x2,2 | x1,2 | x0,55, tubuh lebar |
| Robot Gigant Tank | x1,6 | x1,3 | x0,9, ukuran x1,5 |
| Robot Tank / Robot Penghancur / Drone Pemburu / Robot Anjing | x1 sampai x2,9 | x1 sampai x1,7 | warna dan ukuran berbeda |
| Gundul Pringis / Kuntilanak Merah / Kuntilanak Hitam / Wewe Gombel / Pocong Hitam / Kuyang / Hantu Kabut / Banaspati Biru | x0,9 sampai x2,6 | x1 sampai x1,8 | ukuran dan warna berbeda |

Sistem musuh "elite" acak sudah dihapus. Musuh yang lebih kuat sekarang adalah jenis tersendiri dengan nama dan warna berbeda (lihat tabel di atas dan Daftar_Gelombang.md).

### Aturan umum angka

- **Darah musuh** = nilai dasar × pengali tingkat kesulitan: **Mudah x1,4 · Normal x2 · Susah x3**. Semua angka darah di bawah memakai **Normal** (dasar dalam kurung). Satuan sama dengan damage senjatamu (Sniper 13,5 per tembakan, Pistol 1,95, Pisau 2,4).
- **Damage ke kamu dan agen** = damage dasar × pengali kesulitan (Mudah x0,7 · Normal x1 · Susah x1,3) × pelindung. **Pengali damage gelombang lama (x2 sampai x3) sudah dihapus**: damage tidak lagi naik hanya karena nomor gelombang. Angka "Gel.1" dan "x2" pada tabel di bawah sudah tidak berlaku; pakai damage dasar.
  - Gantinya, **kekuatan musuh biasa naik tiap gelombang**: darah x(1 + (gel. - 1) / 49), dari x1,0 sampai x2,0; damage x(1 + 0,4 x (gel. - 1) / 49), dari x1,0 sampai x1,4. Hewan mutasi dan bos tidak memakai pengali ini.
  - Pelindung: Vest level 1/2/3 mengalikan damage badan x0,9 / x0,75 / x0,5. Helm sama untuk tembakan kepala.
- **Kebal setelah terkena serangan:** kamu 1 detik, agen 0,5 detik. Artinya kamu **paling banyak menerima 1 serangan per detik**, dari musuh sebanyak apa pun. Yang menentukan bahayanya adalah **besar satu serangan**, bukan jumlah musuh.
- **Darah kamu 100 poin**, tanpa pemulihan alami (lihat Medkit +50, meditasi, MEDIKA).
- **Waktu gelombang:** gelombang baru muncul **tiap 2 menit (120 detik)**, tanpa perlu menghabiskan musuh dulu, jadi musuh yang tersisa menumpuk (maksimal 150 musuh hidup). Saat bos hidup, waktu gelombang berhenti. Saat darah bos tinggal 10%, gelombang berikutnya langsung masuk (hanya satu, contoh bos gelombang 5 masuk gelombang 6), lalu berhenti lagi sampai bos mati. Setelah bos mati, 2 menit kemudian gelombang berikutnya masuk (contoh gelombang 7). Bos masih menunggu siang atau malam sesuai bosnya. Peluru terisi 35% tiap gelombang baru.
- **Munculnya:** jumlah musuh tiap gelombang mengikuti rancangan 50 gelombang (gel. 1: 8 × 2 = 16 musuh, gel. 10: 48, gel. 30: 80, gel. 50: 100, dikali pengali jumlah Mudah x0,75 · Normal x1 · Susah x1,3). Komposisi tiap gelombang ditentukan tema babak (lihat bagian Babak). Musuh biasa tersebar merata di seluruh peta (minimal 34 m dari kamu, bukan di dalam toko); musuh yang jauh dari deteksimu hanya berkeliaran sampai kamu mendekat. Maksimal 150 musuh hidup (100 di HP) hidup bersamaan. Mecha Robot maksimal 6 per gelombang. Waktu dominan tiap gelombang (siang atau malam) dicapai dengan mempercepat waktu.
- **Mengamuk (khusus bos):** darah di bawah 30% lalu kecepatan x1,4 dan memanggil pasukan lebih cepat. Pasukan panggilan tiap bos berbeda (lihat bagian Bos).
- **Salju dan badai salju abadi:** salju biasa memperlambat musuh 10%. Badai salju abadi (3 menit) memperlambat gerak dan serang semua pihak 40%.
- **Skill musuh semuanya otomatis** (tidak ada yang manual). Lama skill dan cooldown tertera pada tiap musuh. Hadiah = koin / skor (koin dikali 1,5 jika VITO hidup).

### Tabel serangan: darah, damage, jarak, rata-rata per detik, dan sasaran

**Toko:** ada 4 bangunan toko, di tengah tiap seperempat peta (tombol toko hanya aktif di dalamnya). Musuh jarak dekat, hantu penyerang jarak dekat, Kelelawar, Elang, dan Tuyul tidak bisa masuk. Penembak jarak jauh (Drone, Robot, Alien, Laser Robot, Mecha Robot, Penyihir, Banaspati, UFO, dan lainnya) tetap bisa menembak ke dalam.

**Tembakan kepala:** serangan musuh terbang (Drone, Kelelawar, Elang, Banaspati, Great Banaspati, Bayangan Putih) punya peluang 25% mengenai kepalamu. Kena kepala berarti damage 140% dan dikurangi oleh Helm, bukan Vest. Serangan area (Mecha Drone, UFO, lingkaran api) selalu dihitung badan. Musuh darat hanya mengenai kepala jika pelurunya tepat di atas 1,45 m dari tanah.

Semua angka **Normal**. "Dasar" adalah damage sebelum pengali kesulitan (Mudah x0,7 · Normal x1 · Susah x1,3). Pengali damage gelombang lama sudah dihapus.

**Tidak lagi muncul sebagai musuh gelombang** (sesuai rancangan baru, hewan adalah bagian lingkungan): Kelelawar, Ular, Serigala, Elang, Harimau, Singa, Beruang, Manusia Serigala, Penyihir Agung, dan Mecha Drone. Hewan liar (kecuali Manusia Serigala) kini hanya muncul sebagai **hewan mutasi** di Babak 2 (gelombang 11 sampai 20): darah 150%, damage 100%, jeda serang 50%. Serigala dan kelelawar hanya keluar malam, hewan lain hanya siang. Daftar lengkap per gelombang ada di Daftar_Gelombang.md. Buaya tetap menjadi penunggu danau (damage dasar 10, hanya dekat air). Darah musuh biasa di tabel di atas belum dikali pengali darah per babak (x1,0 sampai x2,0).

**Siapa yang diserang:** semua musuh hanya menyerang **kamu dan rekan AI yang bisa diserang** (MUSTANG tidak pernah diserang, LUMIO hanya oleh serangan udara). Sasaran dipilih lewat jarak dikurangi prioritas agen dalam 48 m. Musuh tidak menyerang hewan liar atau sesama musuh. Pengecualian: **Buaya** hanya menyerang kamu (bukan rekan AI) dan hanya dekat danau; **Tuyul** mencuri koin hanya darimu.

| Musuh | Muncul di gelombang | Darah Normal (dasar) | Serangan (dasar) | Jarak serang | Rata-rata per detik |
|---|---|---|---|---|---|
| Zombie biasa | 1 sampai 50 | 9 (4,5) | Gigit 6, jeda 1 s | 1,9 m | 6 |
| Zombie cepat | 3 sampai 50 | 6 | Gigit 5 | 1,9 m | 5 |
| Zombie kuat | 5 sampai 50 | 22,5 | Pukul 12 | 1,9 m | 12 |
| Zombie pelempar | 6 sampai 50 | 10,6 (5,3) | Lempar batu 5, jeda 2,2 s | 24 m | 2,3 |
| Zombie pelindung | 8 sampai 50 | 19,8 | Pukul 8 | 1,9 m | 8 |
| Zombie Tulang | 4 sampai 50 | 8,4 (4,2) | Lempar tulang 6, jeda 2 s | 22 m | 3 |
| Rusa Zombie | 3 sampai 50 | 10 (5) | Gigit 7, terkam 13 | gigit 1,9 m, terkam 3 sampai 9 m | 7 |
| Kelinci Zombie | 1 sampai 50 | 4 (2) | Gigit 4, terkam 10 | sama | 4 |
| Burung Zombie | 6 sampai 50 | 5 (2,5), terbang | Mematuk 8, jeda 3 s | menukik | 2,7 |
| Monster biasa | 11 sampai 50 | 9 (4,5) | Gigit 9, terkam 15 | gigit 1,9 m, terkam 3 sampai 9 m | 9 |
| Monster cepat | 12 sampai 50 | 5,9 | Gigit 8, terkam 14 | sama | 8 |
| Monster Gajah | 13 sampai 50 | 19,8 | Gigit 15, terkam 23 | sama | 15 |
| Monster penyergap | 14 sampai 50 | 7,7 | Gigit 12, terkam 19 | sama | 12 |
| Monster racun | 17 sampai 50 | 8 (4) | Lempar racun 6, jeda 2,4 s | 26 m | 2,5 |
| Robot biasa | 21 sampai 50 | 9 (4,5) | Tembak 8, jeda 1,5 s | 24 m | 5,3 |
| Drone | 22 sampai 50 | 5 (2,5), terbang | Tembak 6, jeda 1,5 s | 22 m | 4 |
| Alien Gemuk | 23 sampai 50 | 22 | Laser 4,8, jeda 0,5 s | 34 m | 9,6 |
| Laser Robot | 24 sampai 50 | 10 (5) | 2 laser 7, jeda sekitar 1,85 s | 44 m | 7,6 |
| Alien | 26 sampai 50 | 10 (5) | Laser 4, jeda 0,5 s | 34 m | 8 |
| Mecha Robot | 27 sampai 50 (maks 6 per gelombang) | 24 (12) | 3 tembakan 8, jeda sekitar 2,9 s | 30 m | 8,3 |
| Drone Pemburu | 28 sampai 50 | 14,5, terbang | Tembak 10 | 22 m | 6,8 |
| Kuntilanak | 31 sampai 50 | 12 (6) | Jeritan 12, jeda 3 s | 2,6 m | 4 |
| Bayangan Putih | 31 sampai 50 | 10 (5) | Sentuh 10, jeda 1,4 s | 1,8 m | 7,1 |
| Pocong | 32 sampai 50 | 12 (6) | Tubrukan 12, jeda 1,5 s | 2 m | 8 |
| Tuyul | 33 sampai 50 | 6 (3) | Lempar batu 5, jeda 1,8 sampai 2,8 s; curi koin 2 per detik | batu 24 m, curi koin 3 m | 2,2 (+2 koin) |
| Banaspati | 34 sampai 50 | 8 (4), terbang | Bola api 8 (jeda 1 s), sentuh 8 (jeda 1,5 s) | bola api 3 sampai 24 m, sentuh 2,2 m | 8 |
| Gundul Pringis / Kuntilanak Merah / Wewe Gombel / Pocong Hitam / Kuyang / Hantu Kabut / Banaspati Biru | 36 sampai 40 | sekitar x1,7 sampai x2 dari biasa | x1,25 sampai x1,4 dari biasa | sama | - |
| Robot Gigant Tank | 10 sampai 50 | 28,8 | Meriam 18 (ledakan 3 m), jeda 2,8 s | 30 m | 6,5 |
| Kuntilanak Hitam | 46 sampai 50 | 31,2 | Jeritan 21,6, jeda 3 s | 2,6 m | 7,2 |
| Raksasa Batu (bos, gel. 15) | - | 400 (200) | Batu 18 (jeda 3,2 s), pukulan 20 (jeda 1,5 s) | batu 6 sampai 34 m, pukulan 5,5 m | 5,6 (batu) / 13,3 (pukul) |
| Titan Mecha Robot (bos, gel. 25) | - | 650 (325) | 3 tembakan 9 (8 x 1,125) | 30 m | 9,3 |
| UFO Raksasa (bos, gel. 30) | - | 800 (400) | Laser ledak area radius 7 m: 20, jeda 5 s | 95 m | 4 |
| Great Banaspati (bos, gel. 35) | - | 900 (450) | Bola api besar 12 (jeda 1 s), sentuh 22 (jeda 6 s) | bola api 3 sampai 42 m, sentuh 2,2 m | 12 (bola api) / 3,7 (sentuh) |
| Gendruwo (bos, gel. 40) | - | 1100 (550) | Bantingan area 25 (jeda 2 s), rekan dalam 9 m terkena 16 | area 9 m | 12,5 |
| Penjaga Neraka (bos, gel. 45) | - | 1200 (600) | Bantingan area 9 m (maks 34), bola api 3 sekaligus 20 (area 5,5 m, tiap 3,6 s), lautan api 3 zona radius 12 m 14 per detik (tiap 9 s), ledakan neraka radius 14 m (maks 34, tiap 13 s) | sampai 55 m | tinggi |
| Berserk Monster (bos, gel. 20) | - | 500 (250) | Gigit 20, terkam 24 | gigit 3,4 m, terkam 3 sampai 9 m | 22 |
| Zombie Utama (bos, gel. 5) | - | 180 (90) | Pukul 14 | 2,8 m | 14 |
| Zombie Panglima (bos, gel. 10) | - | 300 (150) | Lempar batu 10, pukul 16 | batu 30 m, pukul 5,5 m | 3,3 (batu) / 10,7 (pukul) |
| Raja Kiamat (bos, gel. 50) | - | 2500 (1250) | Pukul 22, bantingan area 25 | area 9 m | 12,5 |

### Ringkasan

Ringkasan per babak ada di bagian **Sistem Babak dan Gelombang** di atas, dan angka lengkap tiap musuh ada di tabel serangan. Hadiah koin / skor: Zombie 5 / 10, Monster 10 / 20, Robot 8 / 15, Drone 10 / 20, Laser Robot 15 / 30, Alien 12 / 22, Mecha Robot 25 / 40, Kuntilanak dan Pocong 20 / 40, Bayangan Putih 25 / 50, Tuyul 20 / 35, Banaspati 25 / 50; bos 100 sampai 300 koin.

Catatan: darah bos = angka rancangan pada Normal (dasar dikali pengali kesulitan); setelah gelombang 50 bos mengulang dengan darah +50% tiap putaran 50 gelombang. "Skor" bertambah 1,5x untuk tembakan kepala.

### Detail per musuh

Bagian ini adalah catatan perilaku. Untuk angka damage dan darah yang berlaku, pakai tabel serangan di atas. Musuh hewan dan Manusia Serigala di bawah tidak lagi muncul di gelombang.

#### 1. Zombie (siang)
- **Darah:** 9. **Gerak:** 1,9 m/s (42% kecepatanmu), paling lambat.
- **Serangan:** gigit jarak 1,9 m, damage dasar 6, jeda 1 s. Berjalan memutari rintangan lewat navigasi.
- **Skill:** tidak ada. **Kekurangan:** lambat, tidak bisa naik atau melompat, mudah dikalahkan dari jauh.
- **Counter:** jaga jarak, tembak dari jauh. Dalam jumlah banyak menjadi tembok yang memperlambat gerak.

#### 2. Kelelawar (malam, baru)
- **Darah:** 5. **Gerak:** 7 m/s, terbang rendah (4,5 m), mengitari sasaran radius 9 m.
- **Skill otomatis (menukik):** jika sasaran dalam 30 m, menukik 13 m/s dan menggigit jika sampai 1,7 m: damage dasar 12. Setelah gigit atau meleset, jeda 3 detik. Tidak bisa dijaring WEBRA (terbang).
- **Kekurangan:** darah sangat kecil, kena dalam satu tembakan hampir semua senjata.
- **Counter:** tembak saat menukik lurus, AURIX (cakar) dan LUMIO (laser terbang), shotgun.

#### 3. Drone (siang dan malam, terbang)
- **Darah:** 5. **Gerak:** 5,5 m/s, mengorbit sasaran radius 13 m di ketinggian sekitar 5 m.
- **Serangan:** tembakan, damage dasar 6, kecepatan peluru 26 m/s, jeda tetap 1,5 s, jangkauan 22 m. Butuh garis pandang.
- **Kekurangan:** darah kecil. Peluru lambat dan bisa dihindari.
- **Counter:** tembakan senapan, LUMIO, AURIX, SPIKO (duri kena yang terbang).

#### 4. Ular (siang, baru)
- **Darah:** 6. **Gerak:** 4,4 m/s. Tubuh panjang yang meliuk (18 ruas).
- **Serangan:** gigit jarak dekat damage dasar 5, jeda 1 s. **Terkam:** dari jarak 3 sampai 9 m melompat 0,5 detik berkecepatan 3x, damage dasar 15, jeda 3,2 s.
- **Skill otomatis (memanjat pohon):** tiap sekitar 9 sampai 15 detik, jika sasaran 9 sampai 26 m, ular memanjat pohon terdekat (dalam 11 m, tinggi pohon 3 m ke atas) sampai tinggi hingga 3,8 m. Dari atas, jika sasaran dalam 13 m, ular **melompat menerkam** selama 0,65 detik, damage dasar 17. Turun lagi jika sasaran menjauh (lebih dari 30 m) atau setelah 16 detik.
- **Kekurangan:** darah kecil, lambat saat memanjat, lompatan bisa dihindari dengan bergerak ke samping.
- **Counter:** tembak saat memanjat (diam), AURIX dan GAJARA (damage ke hewan), hindari berdiri dekat pohon.

#### 5. Robot (siang dan malam)
- **Darah:** 9. **Gerak:** 2,8 m/s (mundur dan menyamping saat menembak).
- **Serangan:** tembakan, damage dasar 8, peluru 34 m/s, jeda tetap 1,5 s, jangkauan 24 m.
- **Counter:** berlindung di balik bangunan; jarak jauh.

#### 6. Serigala (malam)
- **Darah:** 8. **Gerak:** 6,2 m/s. Muncul **berpasangan** (setiap serigala memanggil satu serigala tambahan).
- **Serangan:** gigit damage dasar 9. **Terkam** (jarak 3 sampai 9 m, 0,5 detik, kecepatan 3x, jeda 3,2 s): damage dasar 15.
- **Kekurangan:** darah kecil. **Counter:** shotgun, AURIX, GAJARA, BRUTUS sebagai tameng.

#### 7. Alien (siang dan malam)
- **Darah:** 10. **Gerak:** 2,7 m/s. Laser damage dasar 4, peluru 55 m/s, jeda tetap 0,5 s, jangkauan 34 m (paling sering menembak).
- **Counter:** tembak dari jarak lebih dari 34 m.

#### 8. Elang (siang, terbang)
- **Darah:** 5. **Gerak:** 8 m/s, mengitari radius 14 m di ketinggian 13 m.
- **Skill otomatis (menukik):** jika sasaran dalam 45 m, menukik 17 m/s, cakar damage dasar 15 (jeda 4 detik, juga bila meleset).
- **Counter:** tembak saat menukik. AURIX dan LUMIO bisa menyerangnya.

#### 9. Monster (siang)
- **Darah:** 9. **Gerak:** 5,4 m/s. Humanoid bertanduk. Gigit damage dasar 8; terkam damage dasar 14 (jeda 3,2 s).
- **Counter:** tembak sebelum jarak 9 m.

#### 10. Tuyul (malam, baru)
- **Darah:** 6. **Gerak:** 4,6 m/s. Anak kecil botak berkulit hijau, bukan hantu (bisa kena semua senjata).
- **Serangan jarak jauh:** melempar batu, damage dasar 5, peluru 17 m/s, jeda 1,8 sampai 2,8 s, jangkauan 24 m. Mendekat sampai 2,4 m.
- **Skill otomatis (mencuri koin):** jika berada dalam 3 m darimu dalam keadaan hidup, koinmu **berkurang 2 per detik** (muncul peringatan saat pertama kali). **Pencurian berhenti** jika kamu menyorotnya dengan senter (jarak 22 m, kerucut sorot), dan hanya terjadi **saat koinmu di atas 25**.
- **Kekurangan:** darah kecil, damage batu kecil.
- **Counter:** bunuh sebelum dekat (prioritas tinggi), granat, shotgun. WEBRA dapat menjerat.

#### 11. Manusia Serigala (malam)
- **Darah:** 14. **Gerak:** 5,2 m/s. Gigit 13, terkam 19 (damage dasar).
- **Counter:** MBAHAKA dan GAJARA tidak khusus; gunakan senapan, tameng BRAVO/BRUTUS.

#### 12. Kuntilanak (malam, hantu)
- **Darah:** 12. **Gerak:** 2,3 m/s, melayang dan menembus tembok.
- **Skill otomatis (teleportasi):** tiap 3,5 sampai 6,5 detik, jika jarak lebih dari 9 m, berpindah ke titik 40 sampai 60% lebih dekat, disertai tawa.
- **Serangan:** jeritan jarak 2,6 m, damage dasar 15, jeda 3 s, menimbulkan rasa takut (layar bergetar).
- **Kekurangan:** rentan **senter** (damage 1,6 darah per detik jika kena, jarak 22 m), LUMIO, MBAHAKA.

#### 13. Pocong (malam, hantu)
- **Darah:** 12. **Gerak:** 4,2 m/s dengan melompat (siklus 1,2 s, melompat 0,75 s). Tubrukan jarak 2 m damage dasar 14, jeda 1,5 s.
- **Kekurangan:** senter, LUMIO, MBAHAKA. Berhenti sesaat tiap lompatan.

#### 14. Bayangan Putih (malam, hantu, terbang)
- **Darah:** 10. **Gerak:** 3,4 m/s, terbang. **Skill otomatis (melesat):** jika sasaran 5 sampai 20 m, melesat 0,75 detik berkecepatan 4,4x, jeda 5 sampai 8 detik. Sentuhan damage dasar 10 (jeda 1,4 s).
- **Kekurangan:** senter, LUMIO, MBAHAKA.

#### 15. Laser Robot (siang dan malam)
- **Darah:** 10. **Gerak:** 2,6 m/s. Laser 7 damage dasar beruntun 2 tembakan (jeda 0,15 s antar tembakan, 1,7 s antar rentetan), peluru 75 m/s, jangkauan 44 m.
- **Counter:** berlindung; satu tembakan sniper tidak membunuhnya (10 darah, sniper 13,5, tembak kepala langsung mati).

#### 16. Banaspati (malam, hantu, terbang, api)
- **Darah:** 8. **Gerak:** 3,6 m/s, melayang 2,6 m di atas sasaran, menjaga jarak 5 sampai 12 m.
- **Skill otomatis:** melempar bola api (parabola), damage dasar 6, jeda 1 s, jarak 3 sampai 24 m. Bola api menyalakan api lokal kecil yang tidak menyebar (damage api tidak dikali pengali gelombang). Sentuhan jarak 2,2 m damage dasar 12, jeda 1,5 s.
- **Kekurangan:** MBAHAKA dengan air suci damage x3, senter, LUMIO.

#### 17. Harimau (siang)
- **Darah:** 10. **Gerak:** 6 m/s. Gigit 16, terkam 22 (damage dasar).
- **Kekurangan:** kena AURIX dan GAJARA (damage hewan). **Counter:** shotgun, BRUTUS.

#### 18. Singa (siang, baru)
- **Darah:** 12. **Gerak:** 6,4 m/s. Gigit 18, terkam 24 (damage dasar), jeda terkam 3,2 s. Peluang terkam mulai jarak 9 m.
- **Counter:** sama seperti harimau. Lebih berbahaya karena lebih cepat dan lebih kuat.

#### 19. Buaya (selalu, di danau)
- **Darah:** 16. **Gerak:** 2,4 m/s. Gigit damage dasar 10, jeda 1,8 s. Hanya menyerang kamu, hanya saat kamu di dekat danau.
- **Counter:** hindari tepian danau, tembak dari jauh.

#### 20. Beruang (siang)
- **Darah:** 28. **Gerak:** 3,6 m/s. Hantaman damage dasar 22, jeda 1,3 s, jarak 2,6 m, layar bergetar. Lebih sering menjatuhkan item (55%).
- **Counter:** senjata damage besar, BRUTUS, GAJARA.

#### 21. Mecha Robot (siang dan malam, maksimal 2 per gelombang)
- **Darah:** 24. **Gerak:** 1,5 m/s. Rentetan 3 tembakan damage dasar 7 (peluru 30 m/s, jeda tiap tembakan 0,15 s, jeda rentetan 2,6 s), jangkauan 30 m.
- **Counter:** lambat, tembak dari jauh, tembak kepala.

### Bos (gelombang 5, 10, 15, ... 50)

Darah bos (Normal) sama dengan angka di rancangan; bos tidak memakai pengali darah gelombang. Mengamuk di bawah 30% darah (kecepatan x1,4, memanggil lebih cepat). Setelah gelombang 50, bos mengulang dengan darah +50% tiap putaran 50 gelombang.

- **B1 Zombie Utama (gel. 5, siang):** zombie raksasa pembuka; memanggil 2 zombie tiap 15 s.
- **B2 Zombie Panglima (gel. 10, siang):** melempar batu dari jauh dan memukul dari dekat; memanggil 3 zombie (biasa atau pelempar) tiap 14 s.
- **B3 Raksasa Batu (gel. 15, siang):** melempar batu, memukul; memanggil 2 monster tiap 15 s.
- **B4 Berserk Monster (gel. 20, siang):** kecepatan 4,5 (naik saat mengamuk), menerkam (24) dan menggigit (20); tanpa pasukan.
- **B5 Titan Mecha Robot (gel. 25, siang):** 3 tembakan beruntun 9; memanggil 2 robot atau drone tiap 14 s; mengamuk di bawah 30% darah.
- **B6 UFO Raksasa (gel. 30, malam):** laser area radius 7 m; memanggil 2 Drone Pemburu tiap 14 s.
- **B7 Great Banaspati (gel. 35, malam):** bola api dan area api; memanggil 2 Banaspati tiap 14 s.
- **B8 Gendruwo Penguasa Hutan (gel. 40, malam):** bantingan area radius 9 m; memanggil 2 hantu tiap 14 s.
- **B9 Penjaga Neraka (gel. 45, siang):** raksasa neraka bertanduk, gerak 2,4 m/s. Serangan: (1) bantingan area radius 9 m; (2) lautan api, tiap 9 detik membuat 3 zona api radius 12 m di sekitarmu selama 9 detik, 14 damage per detik; (3) bola api, 3 sekaligus tiap 3,6 detik, 20 damage dengan ledakan radius 5,5 m; (4) ledakan neraka tiap 13 detik, radius 14 m (damage sampai 34 jika dekat) dan meninggalkan api 7 detik, 18 damage per detik. Memanggil 3 musuh (Banaspati, Kuntilanak Hitam, Banaspati Biru) tiap 13 detik. Saat darah di bawah 30% semua serangan 30% lebih cepat.
- **B10 Raja Kiamat (gel. 50, siang dan malam):** 3 fase. Fase 1 (100% sampai 65%): pasukan zombie. Fase 2 (65% sampai 30%): lebih cepat, memanggil monster dan robot. Fase 3 (di bawah 30%): mengamuk, memanggil campuran musuh kuat (Robot Gigant Tank, Monster Buas, Drone Pemburu, Wewe Gombel, Alien Gemuk, Banaspati Biru).

**Aturan darah 10%:**
- Bos gelombang 5, 15, 25, 35, 45: saat darah tinggal 10%, gelombang berikutnya langsung masuk (hanya satu). Waktu gelombang berhenti sampai bos mati, lalu 2 menit kemudian gelombang berikutnya masuk.
- Bos gelombang 10, 20, 30, 40, 50: saat darah tinggal 10%, bos 5 gelombang sebelumnya ikut muncul dengan darah 20% (contoh: bos gelombang 10 hampir mati, muncul Zombie Utama berdarah 20%). Tidak ada gelombang baru; setelah semua bos mati, 2 menit kemudian gelombang berikutnya masuk.

### Cara melawan tiap golongan (ringkas)

- **Hantu (Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati):** senter (nyalakan, arahkan), LUMIO, MBAHAKA. Tembus tembok.
- **Hewan (Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar):** AURIX, GAJARA (damage 7,5), GAJARA juga mengurangi damage mereka menjadi 25%.
- **Penembak jauh (Robot, Alien, Laser Robot, Mecha Robot, Drone, Tuyul, bos mesin):** berlindung, mendekat saat jeda, sniper dan HA-YHA.
- **Terbang:** LUMIO, AURIX, SPIKO, shotgun.
- **Bos besar:** WEBRA (jaring 3 detik), AURIX (pusaran angin, 5% darah tersisa per detik), BUNGLO (meniru kamu), MYKRO tidak bisa merasuki bos.

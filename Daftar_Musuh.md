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

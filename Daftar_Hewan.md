# Daftar Hewan: Jinak, Liar, dan Mutasi

Hewan dipisah dari daftar musuh. Hewan jinak dan hewan liar adalah bagian ekosistem peta (tidak termasuk musuh gelombang). Hewan mutasi adalah musuh gelombang tersendiri, berbeda dari hewan ekosistem (rencananya akan diganti dengan musuh baru). Hewan yang berubah menjadi zombie (Rusa Zombie, Kelinci Zombie, Burung Zombie) dihitung musuh dan ada di Daftar_Musuh.md. Angka untuk kesulitan **Normal**. Waktu tiap gelombang ada di Daftar_Gelombang.md.

## Hewan jinak (tidak pernah menyerang)

Menembak hewan jinak mengurangi skor 20 dan memunculkan peringatan.

| Hewan | Jumlah di peta | Perilaku | Versi zombie | Bisa dirasuki MYKRO |
|---|---|---|---|---|
| Rusa | 18 | Berkeliaran di hutan, lari saat kamu mendekat (8 m) | Rusa Zombie (gel. 3) | Ya (bentuk rusa) |
| Kelinci | 26 | Melompat-lompat, lari saat kamu mendekat (4,5 m) | Kelinci Zombie (gel. 1) | Ya (bentuk kelinci) |
| Bebek | 20 | Berenang di danau | - | Tidak |
| Burung | 30 | Terbang berputar di siang hari | Burung Zombie (gel. 6) | Tidak |
| Gagak | 8 | Terbang berputar mengikuti kamu di malam hari | - | Tidak |

## Hewan liar (ekosistem)

Hewan liar hidup di peta sebagai bagian ekosistem dan tampil di radar dan peta penuh sebagai titik hijau (kuning saat sedang menyerang).

**Perilaku:**

- Berkeliaran pelan dan **tidak menyerang** selama tidak diganggu.
- **Menyerang jika diserang:** ditembak, ditikam, atau terkena ledakan. Serigala, singa, dan kelelawar membawa kawanannya (dalam 25 m) ikut menyerang.
- **20% hewan agresif:** begitu lahir sudah ditentukan, dan menyerang duluan jika kamu mendekat dalam sekitar 26 m (30 m untuk yang terbang, 7 m jika kamu bersembunyi di semak).
- **Tenang kembali:** hewan yang menyerang berhenti mengejar jika kamu lebih dari 44 m darinya, dan setelah 10 detik tanpa mengejar ia menjadi pasif lagi (tidak lagi agresif).
- **Bukan musuh gelombang:** tidak dihitung dalam gelombang, tidak ditarget rekan AI selama pasif, dan memberi koin serta skor bila dibunuh.

**Siang dan malam:**

| Waktu | Hewan (jumlah di peta) |
|---|---|
| Siang (hari terang) | Harimau 3, Singa 2, Beruang 3, Ular 4, Elang 3 |
| Malam (gelap), nokturnal | Serigala 5, Kelelawar 5 |

Saat peralihan waktu, hewan yang salah waktu menghilang jika berada lebih dari 45 m dari kamu, lalu hewan waktu baru muncul di tempat jauh dari kamu (lebih dari 45 m). Hewan yang mati diganti pelan-pelan (sekitar satu ekor tiap 20 sampai 35 detik). Saat game dimulai ulang, populasi dibuat baru.

| Hewan | Waktu | Jumlah | Darah Normal | Kecepatan | Serangan |
|---|---|---|---|---|---|
| Buaya | Selalu, di danau | 16 | 16 | 2,4 | Gigit 10 dari dekat (penunggu danau, menyerang yang mendekat) |
| Harimau | Siang | 3 | 10 | 6 | Terkam 16 |
| Singa | Siang | 2 | 12 | 6,4 | Terkam 18 |
| Beruang | Siang | 3 | 28 | 3,6 | Cakar 22, jeda 1,3 s |
| Ular | Siang | 4 | 6 | 4,4 | Gigit 5, terkam dari pohon 15 |
| Elang | Siang | 3 | 5 | 8 | Menukik 15, jeda 4 s |
| Serigala | Malam | 5 | 8 | 6,2 | Terkam 9 |
| Kelelawar | Malam | 5 | 5 | 7 | Menukik gigit 12, jeda 3 s |

Buaya tetap penunggu danau dan tidak mengikuti aturan pasif di atas. Manusia Serigala tidak muncul sebagai hewan ekosistem (hanya sebagai penampakan malam).

## Hewan mutasi (musuh gelombang, Babak 2: Hutan Mutasi, gelombang 11 sampai 20)

**Aturan waktu:** serigala dan kelelawar (biasa maupun mutasi), serta manusia serigala, hanya keluar di gelombang malam (gelombang 17 dan 18). Harimau, singa, beruang, ular, dan elang hanya di gelombang siang.

Hewan liar yang bermutasi: tubuh 15% lebih besar dan berwarna kehijauan (hewan terbang hanya lebih besar).
- **Darah 150%** dari hewan acuan (tidak dikali pengali babak).
- **Damage 100%** dari hewan acuan.
- **Jeda serang 50%**: menyerang dua kali lebih cepat dari hewan biasa.

| Hewan mutasi | Muncul di gelombang | Darah Normal | Damage | Jeda serang |
|---|---|---|---|---|
| Serigala Mutasi | 17, 18 | 12 | Terkam 9 | Terkam tiap 1,6 s (biasa 3,2 s), gigit tiap 0,45 s |
| Harimau Mutasi | 13, 14, 15, 19, 20 | 15 | Terkam 16 | Terkam tiap 1,6 s, gigit tiap 0,45 s |
| Singa Mutasi | 15, 16, 19, 20 | 18 | Terkam 18 | Terkam tiap 1,6 s, gigit tiap 0,45 s |
| Beruang Mutasi | 19, 20 | 42 | Cakar 22 | 0,65 s (biasa 1,3 s) |
| Ular Mutasi | 11, 15, 19, 20 | 9 | Gigit 5, terkam 15 | Gigit tiap 0,5 s (biasa 1 s) |
| Elang Mutasi | 12, 16, 20 | 7,5 | Menukik 15 | 2 s (biasa 4 s) |
| Kelelawar Mutasi | 17, 18 | 7,5 | Menukik 12 | 1,5 s (biasa 3 s) |

Hadiah koin sama dengan hewan aslinya. Hewan mutasi bisa dirasuki MYKRO seperti musuh lain.

## MYKRO (kelinci berjamur)

MYKRO bisa merasuki **musuh** (termasuk hewan mutasi dan zombie hewan), **buaya**, **rusa**, dan **kelinci**. Yang dipilih adalah yang paling kuat (darah terbesar) dalam jarak 30 m. Bebek, burung, dan gagak belum bisa dirasuki.

## Catatan perilaku hewan liar

Bagian ini hanya catatan perilaku. Hewan liar hidup di peta sebagai ekosistem (pasif, kecuali diserang atau 20% agresif). Versi mutasinya adalah musuh gelombang Babak 2. Buaya adalah penunggu danau, dan Manusia Serigala hanya penampakan malam. Angka damage dan darah memakai tabel di atas.

### Kelelawar (malam)
- **Darah:** 5. **Gerak:** 7 m/s, terbang rendah (4,5 m), mengitari sasaran radius 9 m.
- **Skill otomatis (menukik):** jika sasaran dalam 30 m, menukik 13 m/s dan menggigit jika sampai 1,7 m: damage dasar 12. Setelah gigit atau meleset, jeda 3 detik. Tidak bisa dijaring WEBRA (terbang).
- **Kekurangan:** darah sangat kecil, kena dalam satu tembakan hampir semua senjata.
- **Counter:** tembak saat menukik lurus, AURIX (cakar) dan LUMIO (laser terbang), shotgun.

### Ular (siang)
- **Darah:** 6. **Gerak:** 4,4 m/s. Tubuh panjang yang meliuk (18 ruas).
- **Serangan:** gigit jarak dekat damage dasar 5, jeda 1 s. **Terkam:** dari jarak 3 sampai 9 m melompat 0,5 detik berkecepatan 3x, damage dasar 15, jeda 3,2 s.
- **Skill otomatis (memanjat pohon):** tiap sekitar 9 sampai 15 detik, jika sasaran 9 sampai 26 m, ular memanjat pohon terdekat (dalam 11 m, tinggi pohon 3 m ke atas) sampai tinggi hingga 3,8 m. Dari atas, jika sasaran dalam 13 m, ular **melompat menerkam** selama 0,65 detik, damage dasar 17. Turun lagi jika sasaran menjauh (lebih dari 30 m) atau setelah 16 detik.
- **Kekurangan:** darah kecil, lambat saat memanjat, lompatan bisa dihindari dengan bergerak ke samping.
- **Counter:** tembak saat memanjat (diam), AURIX dan GAJARA (damage ke hewan), hindari berdiri dekat pohon.

### Serigala (malam)
- **Darah:** 8. **Gerak:** 6,2 m/s. Muncul **berpasangan** (setiap serigala memanggil satu serigala tambahan).
- **Serangan:** gigit damage dasar 9. **Terkam** (jarak 3 sampai 9 m, 0,5 detik, kecepatan 3x, jeda 3,2 s): damage dasar 15.
- **Kekurangan:** darah kecil. **Counter:** shotgun, AURIX, GAJARA, BRUTUS sebagai tameng.

### Elang (siang, terbang)
- **Darah:** 5. **Gerak:** 8 m/s, mengitari radius 14 m di ketinggian 13 m.
- **Skill otomatis (menukik):** jika sasaran dalam 45 m, menukik 17 m/s, cakar damage dasar 15 (jeda 4 detik, juga bila meleset).
- **Counter:** tembak saat menukik. AURIX dan LUMIO bisa menyerangnya.

### Manusia Serigala (malam)
- **Darah:** 14. **Gerak:** 5,2 m/s. Gigit 13, terkam 19 (damage dasar).
- **Counter:** MBAHAKA dan GAJARA tidak khusus; gunakan senapan, tameng BRAVO/BRUTUS.

### Harimau (siang)
- **Darah:** 10. **Gerak:** 6 m/s. Gigit 16, terkam 22 (damage dasar).
- **Kekurangan:** kena AURIX dan GAJARA (damage hewan). **Counter:** shotgun, BRUTUS.

### Singa (siang)
- **Darah:** 12. **Gerak:** 6,4 m/s. Gigit 18, terkam 24 (damage dasar), jeda terkam 3,2 s. Peluang terkam mulai jarak 9 m.
- **Counter:** sama seperti harimau. Lebih berbahaya karena lebih cepat dan lebih kuat.

### Buaya (selalu, di danau)
- **Darah:** 16. **Gerak:** 2,4 m/s. Gigit damage dasar 10, jeda 1,8 s. Hanya menyerang kamu, hanya saat kamu di dekat danau.
- **Counter:** hindari tepian danau, tembak dari jauh.

### Beruang (siang)
- **Darah:** 28. **Gerak:** 3,6 m/s. Hantaman damage dasar 22, jeda 1,3 s, jarak 2,6 m, layar bergetar. Lebih sering menjatuhkan item (55%).
- **Counter:** senjata damage besar, BRUTUS, GAJARA.


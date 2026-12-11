## Analisis keseimbangan (versi terbaru)

Semua angka dihitung dari kode game. Acuan: kamu 100 darah, Normal.

### A. Agen AI

Damage rata-rata per detik (DPS) yang bisa dicapai tiap agen pada kondisi ideal:

| Agen | DPS ke sasaran sah | Syarat / batasan | Penilaian |
|---|---|---|---|
| NINJA | 6,9 | Hanya musuh darat yang tidak menembak | Kuat |
| RAMBO | 5,5 sampai 9,4 | Shotgun jarak sampai 11 m, tank 150% | Kuat (dipertahankan) |
| RUSHO | 6,0 sendiri, tim x1,15, tim terima damage x0,9 | Kapak jarak 2,2 m | **Terkuat** (pasif tim) |
| HAYHA | sekitar 5,1 (18 per tembakan) | Jangkauan 100 m, reload 10 s | Seimbang |
| GANESHO | 2,5 ke binatang, 0,8 ke lainnya; skill 10/5 area dan serangan 2x cepat 8 s | Tank 150%, tim terima damage binatang x0,25, memakai slot hewan | Spesialis binatang, cukup berguna sebagai tank |
| GEMINI | 1,8 busur, 6,4 belati | Bonus misi | Lemah dalam tempur, kuat dalam misi |
| NUUN | 4 (pisau) | Jarak dekat, rapuh | Lemah dalam tempur, kuat sebagai penyembuh |
| BUTO | 1,0 | 350% darah | Tank murni |
| MBAHMO | 1,7 (x3 ke Banaspati, x3 ke Great Banaspati) | Hanya hantu | Kuat vs bencana dan hantu |
| PURCO | 0,8, skill 2,3 per musuh selama 6 s (total 14) | Semua musuh dalam 18 m | Lemah |
| MAFIA | 0,9 | +50% koin dan harga jual | Ekonomi kuat, tempur lemah |
| ALAP | 2,7 ke binatang, skill 5% darah sisa per detik | Hanya binatang, skill 120 s | Kuat vs bos |
| NEON | 1,07 | Hanya musuh terbang, malam | Lemah (kecuali anti hantu) |
| BUNGLO | 8 sampai 88 tergantung senjata yang kamu punya (x1,44, peluru tidak habis) | 13 s tiap 60 sampai 120 s (Helm) | **Sangat kuat** jika punya senapan serbu atau mesin |
| PARASIT | 25% damage musuh yang dirasuki (x4 dalam 8 s pertama) | Satu kali per 100 s, tidak bisa bos | Seimbang |
| ROBOTO | 1,7 (serangan sendiri); armor 15 s: damage kamu +50%, tameng sekitar 150 (300 dengan Rompi 3) | Darah nyawa di bawah 20%, cooldown 100 s | Kuat, belum over power |
| ROCKY | 0 (pantulan 50% dari serangan musuh) | 9 s per 90 s, tim tidak bisa menyerang, bencana 66,6% | Seimbang sampai kuat |
| WILSON | 2,7 sampai 18,2 (stack 20, kritis 35%) | Hanya jarak dekat, darah 50%, tumpukan -10 saat gugur | Kuat, batas atas; rapuh |
| TEMONGGO | 0 | Jaring 8 s (bos 3 s) per 120 s | Kuat sebagai pengendali, lemah sendiri |
| RANGGO | tidak menyerang | +10% gerak dan +10% serang untuk semua rekan, slot dan peluru x4 | Seimbang setelah dikurangi |
| DISAR | 0 | Damage bencana tinggal 30% (peluang 25% tinggal 20%) | Sangat kuat situasional |

**Yang cenderung terlalu kuat**
0. **BUNGLO:** memilih otomatis senjata terbaik yang kamu punya, damage x1,2 dan jeda /1,2, peluru tidak habis. Dengan HMG M2 sekitar 88 DPS selama 13 detik (sekitar 1.140 damage), cukup untuk membunuh bos 220 darah dalam 3 detik. Dengan Helm level 3 cooldown tinggal 60 detik, aktif 33% waktu. Jauh melampaui agen lain, dan makin parah bila membawa RANGGO (10 slot). Analisis awal saya yang menyebutnya "seimbang" keliru karena mengira hanya meniru senjata yang sedang dipegang.
1. **RUSHO:** satu agen menaikkan damage seluruh tim 30% sekaligus mengurangi damage diterima 23%, ditambah tubuh 125%. Efeknya melebihi agen mana pun karena bertumpuk dengan semua rekan lain. *Counter:* ia tetap hanya 125% darah dan paling sering diincar kedua (prioritas 18); jika gugur, bonus hilang selama 30 detik. Pertimbangkan: damage tim +20% atau pengurang damage hanya 15%.
2. **DISAR + MBAHMO** bila dipakai bersamaan: damage bencana tinggal 13% dan 35% bencana dibatalkan, jadi bencana praktis tidak berbahaya. *Counter:* tidak ada di sisi musuh (hanya pilihan pemain). Pertimbangkan batas bawah 20% agar bencana tetap terasa.
3. **RAMBO:** tank 150% dengan damage dekat paling tinggi (hingga 9,4). Masih wajar, tetapi dengan RUSHO dan RANGGO menjadi terlalu kuat.

**Yang cenderung terlalu lemah**
1. **PURCO:** DPS tertinggi hanya 1,2 per musuh, total skill 7 per musuh per 120 detik. Hampir tidak terasa pada musuh darah 12 ke atas. Usul: skill menjadi 0,6 per 0,3 s (total 12) atau radius 18 m.
2. **NEON:** hanya menyerang musuh terbang dengan 0,43 DPS. Nilainya terutama saat malam, karena lampu melukai hantu 2% darah sisa per detik. Usul: laser 1,0.
3. **MAFIA:** tempur 0,9 DPS, tetapi pendapatan koin +50% sangat berharga; pilihan strategis, bukan lemah mutlak.
4. **GEMINI:** DPS rendah (1,8). Kekuatannya di bonus misi: +50% koin misi dan peluang 40% senjata mahal. Layak dipakai jika misi sering muncul.
5. **BUTO:** hanya tank, DPS 1,0. Wajar untuk perannya.

**Counter yang tersedia bagi pemain terhadap agen kuat:** tidak ada musuh yang menyerang pilihan agen secara khusus, tetapi musuh memilih sasaran lewat prioritas (jarak dikurangi prioritas), sehingga BUTO (45), GANESHO (45), RAMBO (30), RUSHO (18) selalu menjadi tameng utama. Tim yang terdiri dari penjaga tanpa penyembuh (NUUN) akan kehabisan darah setelah beberapa gelombang.

### B. Musuh

Pengali damage gelombang (x2 sampai x3 pada gelombang 26+) dan **kebal 1 detik** pemain adalah dua hal yang paling menentukan kesulitan.

**Yang cenderung terlalu kuat (over power)**
1. **Pengali damage gelombang x3 setelah gelombang 26** (sudah dibatasi dari x4) dengan darah pemain tetap 100: satu terkaman Berserk Monster (dasar 34) menjadi 102 dan menewaskan pemain tanpa vest dalam satu serangan; dengan Vest level 3 tetap 68 (dua serangan). Gendruwo (banting 34), Raksasa Batu (batu 28), Singa (terkam 24) juga sangat mematikan di gelombang tinggi. *Counter:* Vest level 3 (-50%), BUTO, GANESHO, RAMBO sebagai penerima serangan, TEMONGGO (jaring 8 detik, bos 3 detik), NINJA (menghilang 5 detik), Medkit, tidak bertarung dekat.
2. **Berserk Monster (bos gelombang 50):** gerak 8,5 m/s (lebih cepat dari kamu 4,5), terkam 34. Tidak bisa dilarikan. *Counter:* tembok dan tameng agen, jaring TEMONGGO, pusaran angin ALAP, pertempuran di tempat sempit. Ini bos tersulit untuk pemain baru.
3. **Great Banaspati:** bola api besar 10 tiap 1 detik, sentuh 30, terbang, bisa memicu kebakaran hutan (15% peluang per bola). *Counter:* DISAR (anti kebakaran, damage api ke tim 10%), MBAHMO (air suci x3), senter dan NEON, serta menjauh dari hutan. Tidak terkena pengali gelombang untuk damage api, jadi bahaya terutama dari bolanya.
4. **Singa, Harimau, Manusia Serigala (terkam):** terkam 3x kecepatan dari jarak 9 m, tidak dapat dihindari sepenuhnya. *Counter:* shotgun, tembak sebelum dekat, tameng agen.
5. **Tuyul:** tidak menyerang kuat, tetapi mencuri 2 koin per detik. Dalam waktu 10 detik rugi 20 koin, bagi pemain yang berhemat bisa fatal. *Counter:* bunuh lebih dulu (darah 6), prioritaskan di radar.
6. **Ular (memanjat dan melompat):** menyerang dari ketinggian dan bisa mengejutkan. *Counter:* waspadai pohon, tembak saat memanjat (bergerak lambat).

**Yang cenderung terlalu lemah**
1. **Zombie (6 darah, 1,9 m/s):** hanya berbahaya bila banyak. Wajar sebagai musuh pembuka.
2. **Penyihir Agung (bos gelombang 25):** darah paling rendah (160 Normal), damage 10 per 2,4 detik, peluru lambat. Menjadi bos terakhir yang paling mudah.
3. **Titan Mecha Robot (bos gelombang 5):** gerak 1,5 m/s dan damage 7 x3, sangat mudah dihindari.
4. **Alfa Manusia Serigala (bos gelombang 20):** damage dasar hanya 13 sampai 19, paling lemah di antara bos monster.
5. **Drone dan Alien:** damage kecil, darah kecil. Wajar.
6. **Kelelawar:** darah 5, damage 7; berbahaya hanya jika banyak, kena senjata apa pun.

**Urutan bos sudah diperbaiki:** bos kini muncul dari terlemah ke terkuat: Titan Mecha Robot (gel. 5), Mecha Drone (10), Raksasa Batu (15), Alfa Manusia Serigala (20), Penyihir Agung (25), UFO Raksasa (30), Great Banaspati (35), Berserk Zombie (40), Gendruwo (45), Berserk Monster (50).

### C. Perubahan yang sudah diterapkan dan usul tersisa

Sudah diterapkan: DISAR damage bencana tinggal 20%; pengali damage gelombang dibatasi x3; Tuyul berhenti mencuri jika disorot senter atau koin 25 ke bawah; urutan bos mudah ke sulit; RUSHO tim +15% (dari 30%, pengurang damage sekitar 13%); PURCO skill total 14 per musuh dan radius 18 m (dari 7 dan 14 m); PARASIT cooldown 100 s (dari 120 s); GANESHO ke musuh non-binatang damage 0,8 (dari 1, sempat 0,5); NEON laser 1,5 dan melukai hantu 4% darah tersisa per detik (dari 2%), kini juga berlaku pada Great Banaspati; BUTO darah 350% (dari 250%); RANGGO +10% gerak dan +10% serang (dari 25% / 25% awalnya).

Usul yang belum diterapkan:



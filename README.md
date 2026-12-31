# Sniper Arena

Game tembak 3D bergelombang (wave survival) dalam **satu file HTML**. Dimainkan langsung di browser, di HP (layar sentuh) maupun laptop (keyboard, mouse, atau kontroler). Dibuat dengan [three.js](https://threejs.org/) r128.

**Bertahanlah selama mungkin** dari gelombang musuh, bos, hantu, bencana alam, dan cuaca ekstrem, sambil mencari senjata dan perlengkapan di peta.

## Cara main

1. Buka `index.html` di browser (Chrome disarankan). Butuh internet karena three.js dimuat dari CDN.
2. Pilih **tingkat kesulitan** (Mudah / Normal / Susah) dan **mode**: **SOLO** atau **REKAN AI** (pilih sampai 3 rekan dengan tombol tambah, lalu tekan **MULAI**).
3. Di awal akan muncul pilihan **Peran Apa Yang Kamu Pilih?**: **Sebagai Karakter Utama** (permainan biasa) atau **Sebagai Agen Pendamping** (lihat bagian di bawah).
4. Bertahan hidup. Kamu mulai hanya dengan **Pisau** dan **Busur** (panah tak terbatas). Cari senjata lain di peta atau beli di toko dengan koin.

## Gerakan Serangan Agen
Agen jarak dekat maju ke musuh, mengayun senjatanya sesuai jenisnya (kapak membacok dari atas, pedang menebas menyamping, pisau menusuk, tinju memukul), lalu kembali ke posisinya. Badan maju sampai senjata benar-benar menjangkau musuh. Agen hewan menyerang dengan tubuh: MYRIL dan MYKRO (saat merasuki) menerkam, GAJARA menghentak, AURIX menukik, BUNGLO menjulurkan lidah, LUNA dan CAPING melesat ke musuh lalu kembali.

## Peran: Agen Pendamping

**Karakter utama (MC) yang dikendalikan AI selalu cerdas di semua tingkat kesulitan:** menghindari tembok dan bangunan, masuk/keluar bangunan lewat pintu dan tangga, mengambil senjata, amunisi, perlengkapan, dan medkit dalam jarak jauh, menyelesaikan misi, serta menyerang musuh dan bos dengan memperhitungkan garis tembak. Setiap bencana ditanggapi berbeda:
- **Topan**: berlari menyamping menjauhi pusat topan.
- **Badai petir** dan **badai salju abadi**: berlindung di dalam bangunan terdekat dan bertahan di sana.
- **Banjir**: naik ke bukit, atau ke lantai atas bangunan. Bangunan yang punya lantai atas ditandai rambu hijau di samping pintunya, dan selama peringatan serta saat banjir radar menandainya dengan panah hijau (yang terdekat berkedip).
- **Kebakaran hutan**: berlari menjauhi api.

Kemampuan tambahan MC AI: menghindari peluru dan lingkaran skill musuh dengan menggeser badan ke samping, menjaga jarak dari musuh jarak dekat yang lambat, berlindung di bangunan bila HP rendah dan diserang musuh jarak jauh, menaiki menara dan tangga untuk mengambil item di atas, dan memburu musuh/bos yang jauh bila tidak ada tugas. Kerusakan bencana pada MC kini mengikuti situasi nyata: topan melemah menurut jarak, banjir hanya melukai bila MC terendam air, badai dan salju abadi melukai bila MC di luar bangunan.

Kebiasaan MC AI saat suasana aman: tidak langsung memungut semua barang; setelah mengambil satu barang ia memberi jeda sekitar 20 sampai 50 detik (kecuali sangat perlu, misalnya tidak punya medkit saat darah rendah atau peluru hampir habis) dan hanya mengambil yang dibutuhkan. Ia ke toko untuk membeli dan juga menjual kelebihan (senjata yang jauh lebih lemah, medkit atau granat berlebih, peluru untuk senjata yang tidak dibawa). Di sela itu ia berkegiatan santai: jalan-jalan tanpa tujuan, naik ke bukit untuk melihat pemandangan, menembak burung, hewan, dan buaya, atau naik truk berkeliling. Semua kegiatan santai berhenti begitu ada musuh, bencana, atau darahnya turun.

Pada peran ini kamu memegang satu agen (garis merah di menu; rekan AI lain terisi otomatis, biru). Karakter utama (MC) digerakkan AI dan menjalani Gelombang 1 sampai 50 seperti biasa.

- Musuh, gelombang, misi, dan bencana berpusat pada posisi MC; musuh mengincar MC dengan prioritas yang sama seperti pada permainan biasa.
- MC mengerjakan misi, memungut senjata, peluru, granat dan perlengkapan yang lebih baik, berbelanja di toko, menghindari bencana, dan melawan bos dengan menjaga jarak serta melempar granat.
- Koin dan skor dari bos dan misi dibagi dua (MC dan kamu). Kill musuh biasa memberi hadiah kepada yang membunuh. Misi membunuh dengan senjata tertentu dan menjual senjata tidak muncul pada peran ini.
- Senjata, peluru dan granat di tanah hanya diambil MC. Medkit bisa diambil keduanya. Perlengkapan dipakai bersama (siapa pun yang mengambil menaikkan levelnya).
- Jika MC tumbang: **LANJUTKAN** (boleh mengganti agen dengan koin) atau **MULAI DARI AWAL** (kembali ke gelombang 1).
- Agen pendukung (MUSTANG, SENTRA, PEBBLE, LUMIO, AUTO) melekat pada karakter utama, bukan pada TWIN. Efek MUSTANG dan LUMIO berlaku di sekitar MC; SENTRA melindungi MC dari bencana; PEBBLE dan AUTO otomatis melindungi MC saat nyawanya di bawah 20%.
- Permainan pada peran ini bisa disimpan dan dimuat.

### Serangan khusus agen yang kamu mainkan

BRUTUS, MEDIKA, KAGE, AXEL, dan VITO memakai serangan khusus yang sama saat kamu memainkannya: tiap jeda selesai, serangan pertama dengan tombol serang biasa otomatis menjadi serangan khusus (bidik musuh dalam jangkauan). Jedanya: BRUTUS lempar batu 15 dtk (damage 4, 18 m), MEDIKA suntikan 25 dtk (3,2, 16 m), KAGE shuriken 30 dtk (6, 18 m), AXEL kapak 40 dtk (6, 14 m), VITO tusuk belati 60 dtk (8, jarak 3 m). Sisa waktu jeda tampil di keterangan senjata.

## Fitur

- **Dunia:** pohon, semak, danau, genangan, dan bangunan yang bisa dimasuki (2–3 lantai, tangga, pintu, jendela, pagar bergerbang, serta menara 10 lantai). Bangunan berlantai atas tersebar merata, jadi lantai atas atau bukit rata-rata berjarak 15 m, paling jauh sekitar 45 m.
- **Model senjata 3D:** 23 senjata (sniper, pistol, shotgun, rifle, senjata mesin, jarak dekat, granat, busur) bergaya mainan gemuk, dibuat langsung oleh kode game (tanpa file tambahan).
- **Cuaca dan waktu:** siang-malam, hujan, badai petir, salju, kabut, dan tiga fenomena langit: Bulan Darah, Gerhana Bulan Total, dan Gerhana Matahari Total (lihat bagian Fenomena Langit). **Tiap gelombang = 1 hari 24 jam (2 menit)**: gel. 1 sampai 30 mulai 06.00, gel. 31 sampai 50 mulai 18.00; gelombang 0 adalah hari persiapan tanpa musuh. Pada gelombang bos jam mengikuti darah bos, dan ada gelombang penenang setelah bos gel. 10, 20, 30, 40. Cuaca khusus: gel. 17 hujan, gel. 18 dan 37 gerhana matahari, gel. 33 dan 47 Bulan Darah, gel. 42 gerhana bulan, gel. 28 dan 30 mendung, gel. 31 sampai 40 hujan-kabut siang, babak 5 langit merah. Waktu dan cuaca terkunci selama permainan.
- **Bencana:** tornado, kebakaran hutan, banjir bandang, badai, dan badai salju abadi (paling banyak sekali per gelombang, berlangsung 20 sampai 35 detik; pada badai salju kecepatan gerak dan serangan semua turun 50% dan di luar bangunan kamu kehilangan 3 nyawa per detik). Badai salju makin lama makin tebal: tanah lapang bisa tertutup sampai sekitar 0,5 meter, kaki terbenam, langkah melambat, dan benda rendah tertimbun. Ada peringatan 10 detik sebelumnya dan notifikasi saat akan berhenti. Berlindunglah di dalam bangunan.
- **Damage jatuh (semua makhluk: karakter utama, agen, hewan, musuh, bos):** damage total jatuh = 100 × (1,03^tinggi − 1) × (darah dasar ÷ 100). Setiap meter menambah damage 3% secara majemuk; damage tunggal tiap meter = 3 × 1,03^(tinggi−1) × (darah dasar ÷ 100). Hasilnya dibulatkan ke bilangan bulat (paling kecil 1). Contoh jatuh 20 m: darah dasar 100 total 81, darah dasar 1.000 total 806. Karakter utama berdarah dasar 100, agen dan musuh memakai darah maksimalnya, hewan 40. Berlaku untuk jatuh karena sebab apa pun: dari gedung, atap, tebing, tower, atau terlempar tornado (saat terlempar tornado damagenya dibatasi: kamu paling banyak 35, rekan AI 40%, musuh biasa 85% darah maksimal). Jatuh sampai 2 m diabaikan (lompatan dan turun tangga), jatuh ke air dalam tidak melukai, hantu dan makhluk terbang tidak terkena. Pengecualian: selama SENTRA hidup di tim, pasifnya melindungi karakter utama dari damage jatuh dengan parasut (berlaku untuk karakter utama saja, rekan dan musuh tetap terkena).
- **Dampak bencana:** semua bencana juga melukai musuh, bos, hewan liar, buaya, dan hewan lain (bukan hanya kamu dan rekan). Tornado menyedot, menerbangkan, dan melempar semua yang terkena putarannya, termasuk musuh terbang dan hantu (bos hanya terluka 12 per 0,5 detik, tidak terdorong atau terbawa). Yang berada di dalam bangunan aman, dan pusaran mengitari bangunan tempat kamu berlindung, kebakaran dan banjir melukai yang terkena, badai petir dan badai salju melukai pelan yang berada di luar bangunan. Rekan AI juga terkena badai petir dan badai salju di luar bangunan.
- **Banjir bandang:** diawali hujan sangat deras (lebih lebat dari hujan biasa) mulai dari peringatan 10 detik; hujan deras ini bukan bencana, hanya tanda alam sebelum banjir, dan berlanjut selama banjir.
- **Musuh:** 5 babak, tiap babak 10 gelombang dengan tema sendiri. Ada 54 jenis musuh biasa dan 10 bos (satu bos tiap 5 gelombang). Semuanya bergaya chibi gemuk: kepala bundar besar, mata besar, badan dan kaki pendek.
  - **Level musuh:** tiap babak punya 7 tingkat level. Dua level terendah muncul dulu, lalu musuh satu level di atasnya masuk kira-kira tiap 2 gelombang. Makin tinggi level, darah dan damage makin besar. Menjelang akhir babak sebagian musuh naik lagi 1 sampai 2 level. Level tampil saat musuh dikalahkan dan di nama bos, dan sama untuk semua pemain online.
  - Babak 1 Wabah Zombie (Lv.3 sampai 9): kelinci, tikus, buncit (meninggalkan gas racun saat mati), separuh, laki-laki, perempuan, rusa, palu, buaya, kuat, gajah. Bos: Zombie Cerberus, Zombie Oars.
  - Babak 2 Hutan Mutasi (Lv.4 sampai 10): kecoak, kelabang, hyena, ular, laki-laki bercapit, perempuan berlengan empat, orangutan, beruang, bunglon, bekicot. Bos: Monster Katak Mutasi (gel. 15, Lv.9), Minotaur (gel. 20, Lv.10).
  - Babak 3 Invasi Mesin (Lv.5 sampai 11): drone, robot laba-laba, alien batu, robot roda satu, Arcturian, robot anjing, drone UFO, reptilian, robot manusia, alien grey. Bos: Robot Android (gel. 25, Lv.10), UFO Raksasa (gel. 30, Lv.11).
  - Babak 4 Kebangkitan Gaib (Lv.6 sampai 12): tuyul, gundul pringis, kuyang, jangkrung, kakek clurit, nenek palu, babi ngepet, kuntilanak, pocong, leak. Bos: Banaspati (gel. 35, Lv.11), Gendruwo (gel. 40, Lv.12).
  - Babak 5 Kiamat (Lv.8 sampai 15): zombie tengkorak, zombie tangan tiga, zombie bersayap, cacing mutasi, manusia kelelawar, manusia serigala mutasi, Nordic, pesawat tempur, robot roda dua, banaspati biru, kuntilanak merah, Prajurit Belanda, Naga Hitam (musuh biasa Lv.12, mulai gel. 48, paling banyak 3 ekor per gelombang). Bos: Iblis Merah (gel. 45, Lv.13), Malaikat Putih (gel. 50, Lv.15). Semua jenis musuh Babak 1 sampai 4 juga berkeliaran di peta (pasif, 25% menyerang duluan).
  - Daftar lengkap tiap babak ada di menu Informasi (tombol i) dan di bagian Daftar Musuh di bawah.
- **Tambah rekan AI:** di mode Tim AI, setelah bos gelombang 10, 20, 30, 40, dan 50 kalah, batas tim naik 1 dan muncul pilihan menambah 1 rekan gratis (maksimal 3 sampai 8).
- **Rekan hewan kedua:** setelah bos gelombang 30 kalah, tim boleh berisi 2 rekan hewan. Skill hewan kedua punya tombol sendiri di kiri tombol skill hewan pertama (keyboard: B untuk pertama, K untuk kedua).
- **Tamat:** setelah Malaikat Putih (bos gelombang 50) tumbang, muncul ucapan selamat mewah selama 3 detik, lalu popup dengan dua pilihan: **MULAI DARI AWAL** atau **PERTARUNGAN TANPA AKHIR**. Jika memilih pertarungan tanpa akhir, muncul pilihan rekan AI (tim bertambah 1 rekan seperti bos gelombang 10, 20, 30, 40, atau ganti formasi dengan biaya) sebelum pertarungan dimulai.
- **Hewan jinak (model baru dan habitat):** 13 jenis dengan model sendi bertulang: ikan (danau dan sungai), katak (tepi danau), kadal (tanah kering terbuka), bekicot (dekat semak), kelinci, bebek, tikus (di samping bangunan), kura-kura (tepi danau), burung dara, gagak, trenggiling (dekat pohon), sapi (kawanan 3 ekor di padang rumput), dan rusa. Tiap hewan punya level: level dasar jenisnya (Lv.1 ikan, katak, kadal, bekicot; Lv.2 kelinci, bebek, tikus, kura-kura; Lv.3 burung dara, gagak, trenggiling; Lv.4 sapi, rusa) ditambah bonus acak 0 (70%), +1 (22%), atau +2 (8%). Darah menurut level: Lv.1 0,8; Lv.2 1,5; Lv.3 2,5; Lv.4 4; Lv.5 6,5; Lv.6 10. Level juga menambah kecepatan lari (5% per level) dan ukuran tubuh. Hewan yang ditembak kini kehilangan darah (tidak langsung mati) dan menampilkan nama serta level. Di mode online hewan dan levelnya sama di semua pemain; tembakan klien dikirim ke host.
- **Hewan buas (model baru dan level):** semua hewan buas memakai model baru. Level dasar: kelelawar dan elang Lv.3, ular sanca dan hyena Lv.4, buaya, serigala, harimau, singa Lv.5, beruang Lv.6; tiap bonus level menambah darah x1,3, damage x1,15, kecepatan x1,03 dan ukuran +4%. Level tampil di pesan saat hewan menyerang. Orang Utan (Lv.5, hewan siang, darah 21 pada Normal) berkeliaran di hutan bersama beruang dan harimau. Hiu (Lv.6, penjaga danau terbesar, darah 1,7x buaya, gigitan 16) berenang di danau terbesar seperti buaya, dan ikut terlihat oleh semua pemain online.
- **Hewan (ekosistem):** hewan jinak tidak menyerang. Hewan liar hidup di peta dan tampil di radar sebagai lingkaran kuning (siang: harimau, singa, beruang, orang utan, ular, elang; malam: serigala, hyena, kelelawar). Mereka tidak menyerang kecuali diserang, tetapi 25% bersifat agresif dan menyerang duluan. Di luar jam aktifnya satwa **tidak menghilang**: harimau, singa, beruang, dan orang utan tidur di bawah pohon, ular melingkar di semak, elang dan merpati bertengger, serigala dan hyena bersembunyi di semak lebat, kelelawar bergantung terbalik di dahan. Bila kamu terlalu dekat mereka terbangun. Saat hujan lebat, badai, banjir, atau kebakaran, satwa mencari tempat berlindung sendiri. Buaya menjaga danau, hiu menjaga laut.
- **Hantu dan matahari:** hantu yang berkeliaran di peta (bukan hantu gelombang) terbakar bila terkena sinar matahari langsung. Hantu gelombang tidak mati, tetapi melemah selama tersinari: langkah, kecepatan serang, dan damage turun sekitar 25%. Atap, tajuk pohon, dan bayangan bangunan melindungi mereka.
- Hewan mutasi di Babak 2 adalah musuh gelombang tersendiri.
- **Sungai:** mengalir dari kolam air terjun ke danau berpulau di tenggara, lalu diteruskan lewat dua danau di selatan sampai bermuara di laut. Lebarnya berubah-ubah, punya kolam dalam, bagian dangkal, gosong kerikil di sisi dalam tikungan, batu besar berlumut, batu setengah terendam, alang-alang, pakis, akar pohon, kayu hanyut, dan teratai. Pertemuan sungai dan danau melebar pelan tanpa garis pemisah. Di dua tempat jalan truk menyeberang lewat jembatan kayu melengkung. Ada 6 bebek dan 2 buaya yang tinggal di sungai.
- **Laut (pojok kiri bawah peta):** teluk luas dengan pasir putih, pohon kelapa, kerangka paus, fosil amonit, bintang laut, kerang, dan karang. Dasarnya makin dalam ke pojok, sampai sekitar 5,5 m. Kamu bisa berenang, tetapi **4 hiu penjaga** mengejar siapa pun yang masuk ke air dalam (gigit 22). Ada peringatan di layar saat kamu mulai terlalu jauh dari pantai.
- **Berenang dan tenggelam:** tengah danau dalamnya sekitar 2 m, laut sampai 5,5 m. Tahan tombol lompat untuk berenang ke permukaan; bila dilepas, kamu turun ke dasar. Saat kepala di bawah air, pemandangan berubah menjadi bawah air dan penunjuk napas muncul. Setelah sekitar 3 detik nyawa berkurang 7 per detik sampai kepalamu keluar dari air. Aturan ini berlaku di sungai, danau, dan laut, juga untuk rekan AI, musuh, dan hewan buas darat.
- **Penanda lingkaran merah saat memainkan agen:** muncul hanya pada sasaran yang memang bisa diserang agen itu. Contoh: AXEL, BRUTUS, KAGE, MEDIKA, MR-WO, AUTO tidak menandai musuh terbang; CAPING hanya menandai musuh terbang; MYRIL hanya menandai musuh berdarah darat; hantu bisa ditandai oleh agen yang bisa menyerangnya, termasuk yang berada di balik tembok.
- **Simbol peta (radar dan peta penuh):** kamu segitiga putih, rekan AI segitiga kuning. Hewan jinak lingkaran abu-abu, hewan buas lingkaran kuning, musuh lingkaran oranye, bos lingkaran merah. Senjata kotak penuh (sniper biru, pistol kuning, shotgun merah, machine gun hijau, rifle pink, jarak dekat abu-abu) dan peluru kotak kecil tepian saja dengan warna yang sama. Medkit tanda + merah, granat (ledak dan asap) tanda + kuning, perlengkapan tanda + oranye. Bencana lingkaran merah terang tepian saja, misi lingkaran ungu berkedip. Laut, pantai, jalan truk, jembatan, dan perbukitan digambar sama persis di radar dan di peta penuh. Danau dan sungai area biru muda transparan, hutan area hijau terang transparan, bangunan kotak coklat muda transparan seukuran denahnya (makin tinggi makin pekat), tower kotak yang sama dengan huruf T coklat gelap, toko ikon rumah merah. Bangunan yang bisa dinaiki ke lantai atas bertepi hijau.
- **Efek suara:** hewan jinak, hewan buas, musuh, bos, tembakan musuh, rekan AI, serangan yang mengenai pemain, dan bencana punya suara berbeda yang pendek dan pelan (tanpa dengung terus-menerus, dibatasi 5 suara sekaligus dan ada jeda per jenis). Tombol "Efek suara" di bawah tombol Suara menyalakan atau mematikannya (tersimpan).
- **Menu dan simpan:** tombol jeda membuka Menu: Lanjutkan, Permainan baru, Simpan permainan (3 slot), Buka permainan, Pengaturan (Suara, Efek suara, Getar, Kualitas grafis), dan Informasi. Tombol ✕ di kanan atas menutup menu dan kembali ke game. "Buka permainan" juga ada di menu awal. Simpanan berisi gelombang, skor, koin, senjata, peluru, perlengkapan, tim, posisi, dan peta (peta dibuat dari benih, jadi sama persis saat dibuka; jika berbeda halaman dimuat ulang otomatis). Musuh dan barang di tanah dibuat ulang saat dibuka. Disimpan di penyimpanan browser perangkat ini. Simpanan dari versi sebelum A.0.05 tetap bisa dibuka, tetapi petanya sudah berubah, jadi posisi pemain bisa digeser ke tempat kosong terdekat.
- **Rekan AI lebih cerdas:** di semua tingkat kesulitan, rekan AI memilih sasaran yang tepat (musuh yang mudah dihabisi dan yang sesuai jangkauan senjatanya lebih dulu), menghindari lingkaran api, api hutan, dan topan, berlindung di balik bangunan atau benda saat menembak dari jauh, mundur saat darahnya rendah, dan penembak berdarah kecil mundur sebentar setelah menyerang. Yang berdarah besar maju menarik serangan musuh, KAGE menyerang lalu lari, dan AURIX mengincar musuh utama lebih dulu. Penembak menjaga jarak di belakang tank, KAGE memakai skill saat musuh berkumpul, dan rekan berdarah rendah berlari ke MEDIKA. Rekan juga mencari, mengambil, dan memakai Medkit saat darahnya di bawah 50%. Saat terlalu jauh, rekan berlari kembali ke arahmu lewat pohon dan semak, tidak lagi menghilang lalu muncul di dekatmu.
- **Suara senjata:** tiap senjata api punya letusan sendiri. Sniper keras dengan gema panjang (AWP paling berat, Kar98k tajam, M24 tipis), 50 Cow dan HMG M2 paling dalam, Desert Eagle berat, Glock dan USP kecil, shotgun lebar dan berat (Remington dan SPAS-12 ada bunyi pompa), rifle dibedakan nada (AK dalam, M4A1 sedang, FAMAS tinggi), MP5 pendek dan ringan.
- **Truk:** ada 1 truk (ikon mobil di peta) di dekat titik awal, di pinggir jalan batu yang melingkari tengah peta dengan beberapa belokan. Jalan itu bebas dari pohon dan bangunan, menyeberangi sungai lewat jembatan kayu, dan punya cabang yang mendaki ke puncak kanan atas. Dekati truk: tombol lompat jadi ⬆ naik, di dalam jadi ⬇ turun; di dalam truk senjata tidak bisa dipakai, serang lewat tabrakan. Pemain dan rekan AI (maks 4, bukan hewan) bisa naik. Kecepatan 120% kecepatan lari. Pemain tidak bisa memakai senjata di truk; hanya rekan jarak menengah-jauh (HA-YHA, SENA, RUMI, JAGRA, TWIN) yang menembak dengan akurasi -60%. Darah truk 80, hanya musuh jarak jauh yang melukai truk. Di POV Mata truk memakai bingkai besi di tepian layar (tanpa kaca yang menutupi) plus spion atas kecil yang menampilkan area belakang, dan menabrak tong merah meledakkannya (truk terkena damage tabrakan + ledakan). Truk juga bisa ditembak dari luar (dari jauh sekalipun) untuk meledakkannya dekat bos. Menabrak musuh atau hewan memberi damage 0 sampai 12 sesuai kecepatan dan truk ikut terluka sebesar itu; menabrak pohon atau bangunan hanya melukai truk. Saat darah truk 0, hitung mundur 5, 4, 3, 2, 1, 0 untuk turun dan menjauh sebelum meledak (damage 50 ke siapa pun dalam radius 10 m: pemain, rekan AI, hewan, musuh, dan bos, jadi bisa dipakai sebagai bom melawan bos); truk lalu muncul lagi 120 detik kemudian.
- **Misi sampingan:** generator, jimat, tong meledak, buru hantu, dan buru mesin. Lokasinya ditandai di peta radar.
- **Perlengkapan (4 jenis, level 1–3, tiap pungutan menaikkan 1 level):**
  - Shoes: kecepatan +10% / +25% / +50%.
  - Vest: damage musuh ke badan dan bencana -10% / -25% / -50%.
  - Helm: damage musuh ke kepala -10% / -25% / -50%, waktu reload -10% / -25% / -50%.
  - Glasses: bidikan dan goyangan -10% / -25% / -50%; level 2 sedikit auto aim, level 3 auto aim. Setelah tembakan pertama mengenai musuh, arah tembakan ikut mengikuti musuh itu (selama 2,5 detik sejak kena terakhir); makin tinggi level Glasses, makin tepat dan makin kuat mengikuti.
  - Ikon dan levelnya tampil di kanan bawah, di bawah tombol isi ulang. Medkit memulihkan 50% nyawa.
- **Rekan AI (maks 3, tiap tipe sekali):**

| Tipe | Peran | Kelebihan | Kelemahan |
|---|---|---|---|
| BRUTUS | Raksasa hijau bercelana pendek | Darah 350%, gerak, serangan, dan damage hanya 40%. Paling diincar setelah BUNGLO yang berubah (di atas Bravo) | Tidak bisa melawan musuh jarak jauh |
| AURIX | Elang emas | Tombol kemampuan (bersama BUNGLO): pusaran angin 10 detik radius 13 m, musuh terdorong keluar dan yang mencoba masuk kehilangan 5% dari darahnya yang tersisa per detik. Cooldown 120 detik (berkurang Helm) | Darah 80%, hanya diserang musuh jarak jauh dan terbang. |
| TWIN | Kembaran pemain | Memanah (reload 3x lebih lama), mengerjakan misi: genset, jimat, tong | Bisa diserang, kena damage bencana, darah 100% |
| MEDIKA | Perawat berpisau | Saat kamu diam (tidak bergerak/menyerang/terkena serangan) menyembuhkan kamu dan tim 1% per detik | Hanya jarak dekat, diincar setelah Bravo dan Axel, darah 60% |
| MUSTANG | Hewan pembawa | Slot senjata 10, peluru x4, rekan lain +20% gerak dan jeda serang −10%, tidak bisa mati dan tidak diserang | Tidak menyerang |
| HA-YHA | Sniper berpakaian hitam, 50 Cow, bersembunyi di semak saat musuh mendekat | Sangat akurat di jarak jauh | Reload lama, tidak bisa jarak dekat, darah 80% |
| SENTRA | Robot anti bencana | Perahu banjir, pagar anti tornado, shield badai, anti petir, parasut otomatis; damage bencana berkurang 60% | Tidak bisa melawan musuh, darah 120% |
| BRAVO | Tentara, Remington 870 dan pentungan | Ahli jarak dekat sampai menengah, darah 150% | Lemah di jarak jauh, paling diincar musuh |
| KAGE | Pendekar pedang berpakaian merah | Tim menghilang 5 detik (cooldown 120 detik, berkurang oleh Helm) | Pedang juga menyerang musuh bersenjata jarak jauh, tetapi harus mendekat dulu dan berisiko terkena tembakan lebih dulu; darah 80% |
| AXEL | Pegulat berkapak besar | Damage tim +15% (ke hantu −15%), damage diterima tim −10% | Serangan lambat, diincar setelah Bravo, darah 125% |
| AUTO | Robot humanoid, darah 150% | Menyatu menjadi armor 15 detik saat nyawamu di bawah 20%: musuh melukai Auto, kamu pulih 1 HP per detik dan damage +50% | Kecepatan 75%, tidak bisa lari, cooldown 100 detik |
| PEBBLE | Awan abu-abu di atas kepala | Saat nyawamu di bawah 20%, tim dalam 12 m berlindung 15 detik; serangan musuh dipantulkan 100% di detik 1, turun ke 0% di detik 10, lalu hanya melindungi | Tim tidak bisa menyerang atau disembuhkan di dalam, cooldown 90 detik |
| BOUNCE | Bola hitam putih yang melontarkan tubuhnya ke musuh lalu menggelinding balik, darah 50% | Damage naik 10% berlipat tiap kill (20 tumpukan), menghindar 35%, kritis 35% | Jarak menengah (sampai 13 m), rapuh |

  Musuh dan bencana menyerang rekan juga. Rekan yang gugur kembali setelah 40 sampai 60 detik. Peluru rekan tidak habis. Shoes, Vest, Helm, dan Glasses milikmu ikut menguat rekan (kecepatan, daya tahan, reload, akurasi).
- **Musuh jarak menengah dan jauh** ada di tiap babak, misalnya zombie kuat (lempar batu), perempuan mutasi, drone, Nordic, dan Prajurit Belanda (jangkauan 66 m).
- **Alam per babak:** warna tanah, daun, langit, dan kabut berubah tiap babak, dengan benda khas (reruntuhan, jamur raksasa, kristal energi, makam dan obor, rusuk raksasa dan duri lava) serta partikel melayang. Pohon dan semak kini berfaset seperti gaya model.
- **Slot senjata:** maksimal 5 senjata termasuk Pisau dan Busur (10 jika membawa MUSTANG). Busur permanen dan tidak bisa dijual. Pisau boleh dijual. Peluru dibatasi per jenis (Pistol 250, Rifle 240, Sniper 40, Shotgun 60, MG 400), naik 4x lipat jika membawa MUSTANG.
- **Toko:** membuka toko otomatis menjeda game. Semua senjata, peluru, granat dan Medkit dijual dari termurah ke termahal. Setiap barang punya tombol Beli dan Jual. Jual hanya aktif untuk barang yang kamu punya, dengan harga 50% dari harga beli.
- **Granat:** dua tombol bulat kecil di kiri tombol isi ulang, dengan angka sisa granat. Granat ledak memberi damage area. Granat asap membuat musuh bingung dan tidak bisa melihat selama berada di dalam asap. Granat tersebar acak di peta. Tombol abu-abu jika kosong.
- **Saat kalah:** pilih LANJUTKAN (tetap di tempat, nyawa penuh, tapi semua senjata api, peluru, dan perlengkapan hilang) atau MULAI DARI AWAL. Dengan LANJUTKAN semua rekan AI hidup lagi dan muncul pilihan rekan: tiap rekan baru berbiaya 50 koin x nomor gelombang (gelombang 1 = 50, gelombang 50 = 2.500), tanpa ganti gratis.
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
| Esc atau P | Jeda (hanya Lanjutkan dan Mulai awal, mulai awal meminta konfirmasi) |

Kualitas **Grafis** (Rendah, Sedang, Tinggi) dipilih di menu awal atau di Pengaturan:

| | Rendah | Sedang | Tinggi |
|---|---|---|---|
| Untuk | perangkat yang tersendat | HP pada umumnya (bawaan HP) | PC dan HP kuat (bawaan PC) |
| Pantulan di air dan jalan basah | langit saja | langit saja | langit, bangunan, pohon, karakter |
| Bayangan | tidak ada (hanya bercak di bawah pohon) | bangunan dan karakter, jarak dekat | bangunan, pohon, dan karakter, jarak jauh |
| Celah dan kolong menggelap | tidak | tidak | ya |
| Rumput di sekitar pemain | tidak ada | separuh | penuh |
| Tekstur timbul (nat, retakan) | tidak | ya | ya, paling rinci |
| Efek sinematik (pendar, warna film) | tidak | PC saja | ya |
| Daun berguguran dari pohon | tidak | ya | ya |
| Resolusi, partikel, pohon jauh | paling hemat | sedang | penuh |

Efek sinematik juga punya tombol sendiri di Pengaturan. Memilih kualitas grafis mengembalikan tombol itu ke bawaan tingkat yang dipilih.

 **Jarak gambar:** semua jangkauan serang senjata (pemain, rekan, dan musuh) dikurangi 20% (kecuali pisau dan senjata jarak dekat), jadi senjata terjauh 50 Cow turun dari 300 m menjadi 240 m. Game menggambar sampai 250 m (jangkauan terjauh + 10 m) hanya di arah depan pemain; ke samping jaraknya menyempit dan di belakang hanya 50 m (90 m di dalam truk). Di luar area itu tanah, bangunan, pohon, musuh, hewan, dan barang tidak digambar (hanya penanda di peta). Tanah dipecah menjadi petak, dan pohon, semak, serta bangunan hanya digambar di arah pandang. Di HP, game otomatis dibatasi 30 FPS dan resolusi render diturunkan sesuai grafis (Tinggi 100%, Sedang 85%, Rendah 70%; HUD tetap tajam). Tingkat grafis juga mengatur bayangan dan jumlah partikel: Tinggi (bayangan sampai 48 m, partikel darah, percikan, dan asap 100%, hujan dan salju penuh), Sedang (bayangan sampai 28 m, partikel 60%, hujan dan salju 60%, noda darah di tanah maksimal 55), Rendah (tanpa bayangan matahari, partikel 30%, hujan dan salju 30%, noda darah maksimal 25). Saat jeda atau menu, render turun ke sekitar 9 FPS. Musuh jauh (>75 m) diperbarui lebih jarang. Tombol **Hemat baterai** (di HP: resolusi x0,9 dan bayangan mati) dan **Suara** ada di sisi layar di bawah tombol Getar. Bayangan hanya digambar di sekitar pemain, dan asap kebakaran hutan hanya terasa dekat api.

| Roda mouse | Maju / mundur |
| Klik kiri tahan + geser | Membidik |
| Klik kanan | Tembak |

### Kontroler (gamepad)
Stik kiri jalan (LB lempar granat ledak, atau asap jika ledak habis), stik kanan membidik, **RT** tembak, **LT** scope, **A** lompat, **B** meditasi (tahan), **L3** lari (tahan), **X** isi ulang, **Y** atau D-pad kanan ganti senjata, D-pad kiri senjata sebelumnya, D-pad atas Medkit, D-pad bawah senter, **LB** granat, **RB** mode tembak, **R3** ganti POV, **Back** toko, **Start** jeda. Menu bisa dinavigasi dengan D-pad dan A.

> Kontroler hanya terdeteksi jika game dibuka langsung di browser (bukan di dalam pratinjau yang melarang akses gamepad).

## Tips bertahan

- Masuk ke dalam bangunan saat tornado, banjir, atau badai. Naik ke lantai 2 saat banjir.
- Jatuh dari ketinggian lebih dari 2 m melukai kamu. Turun tangga dan menuruni bukit landai, berjalan atau berlari, tidak melukai.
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


**Semak:** hanya muat 1 orang (pemain atau 1 rekan AI). Jika HA-YHA sudah bersembunyi di semak, pemain tidak bisa masuk semak itu. SENTRA memakaikan mantol pelindung saat kebakaran hutan; damage kebakaran tetap ada tetapi berkurang 60%, sama seperti bencana lain.

**Tombol informasi (i):** tombol bulat kecil di kanan atas peta. Isinya 25 slide bergambar (geser dengan ◀ ▶): kontrol, senjata, peluru & item, perlengkapan, tim AI, musuh, bos, simbol peta, misi, bencana, dan lainnya. Gambar senjata, musuh, dan rekan AI dirender dari model 3D game. Saat panel terbuka, game berhenti. Di menu pilih rekan hanya tampil nama; penjelasan lengkap ada di tombol (i).

**Misi tambahan:** naik ke atap tower terdekat (tower tengah atau bangunan beratap); bunuh 3 musuh dengan senjata tertentu; jual senjata tertentu ke toko; kumpulkan 3 perlengkapan (jadi level 3). Untuk senjata dan perlengkapan, TWIN bisa mencari dan menyerahkannya kepadamu (perlengkapan langsung terpasang); membunuh dan menjual dilakukan pemain. TWIN diincar musuh setelah Bravo, Axel, dan Medika. Jarak antar bencana kini 2x lebih lama.

**Batas jarak rekan AI dari pemain (meter):**

| Rekan | Jarak maks |
|---|---|
| BRUTUS | 16 |
| MUSTANG | 8 (selalu mengikuti) |
| HA-YHA | 18 (hanya bersembunyi di semak dalam 20 m darinya dan dalam batas jaraknya; tanpa semak tidak bisa bersembunyi) |
| SENTRA | 8 |
| BRAVO | 14 |
| KAGE | 18 |
| AXEL | 12 |
| AURIX | Elang emas | Tombol kemampuan (bersama BUNGLO): pusaran angin 10 detik radius 13 m, musuh terdorong keluar dan yang mencoba masuk kehilangan 5% dari darahnya yang tersisa per detik. Cooldown 120 detik (berkurang Helm) | Darah 80%, hanya diserang musuh jarak jauh dan terbang |
| TWIN | 26 (hanya mengerjakan misi yang targetnya dalam jarak ini dari pemain) |
| MEDIKA | 8 |
| AUTO | 12 |
| PEBBLE | 3 (di atas kepalamu) |
| BOUNCE | 14 |

Rekan tidak mengejar musuh melewati batas ini; jika terlalu jauh mereka kembali ke dekat pemain. Tombol tembak dipindah ke bawah tombol senter dan lari.

**Musuh Monster** sekarang berbentuk humanoid bertanduk yang berdiri seperti manusia.

**Rekan AI tambahan:**

| Rekan | Darah | Kemampuan |
|---|---|---|
| BUNGLO | 60% | Bunglon, kecepatan 70% pemain, menyerang dengan lidah (damage pisau, jeda 1,5 detik), paling terakhir diincar musuh. Tombol bulat 🦎 di kiri granat ledak (muncul jika memilih BUNGLO, atau tekan B): berubah menjadi kamu 12 detik, memakai semua senjatamu dengan kecepatan, damage, jeda tembak, reload, dan darah 120%, memakai pelurumu (pindah senjata jika habis). Saat berubah dia paling diincar musuh (di atas Bravo), petir, dan tornado. Cooldown 120 detik. |
| VITO | 100% | Berjas hitam. Pendapatan koin (musuh dan misi) dan harga jual barang naik 50% selama hidup, bisa jual beli di mana saja. Pistol Colt M1911 (damage 4, tembak tiap 4 detik) dan belati saat musuh terlalu dekat (damage 8, cooldown 60 detik). Jarak maks 16 m. |

| MYRIL 🐾 | 80% | Kera ekor sangat panjang berbulu merah maroon, bergerak melompat seperti anjing. Cakar damage 8, jeda 6 detik. **Skill (cooldown 60 detik, tombol hewan B/K):** meloncat ke punggung musuh darat atau hewan buas yang darahnya paling banyak yang punya darah (zombie, mutan, alien, monster; tidak bisa ke hantu, robot, atau drone) dan menghisap darah 4 damage per detik sampai habis. Ke bos juga bisa, tetapi menempel maksimal 20 detik lalu lepas sendiri. 50% darah yang terhisap dibagi rata untuk MYRIL dan semua anggota tim (karakter utama dan seluruh agen AI, termasuk agen yang kamu mainkan). Musuh yang digigit tidak bisa menyerang MYRIL (musuh lain bisa). MYRIL lepas jika menerima total 20 damage (akumulasi luka, bukan selisih darah); luka itu ikut mengenai musuh yang digigit. |
| MR-WO | 40% | Pria gemuk berjas dan celana pendek hitam, berpeci hitam bentuk tabung, bertumpu pada tongkat. Tank jarak pendek: damage 2 per detik, prioritas diincar musuh setara AXEL. Tiap kali gugur lalu kembali, darah dan damage naik 20% dari sebelumnya (bertumpuk). |

Jarak maks dari pemain: BUNGLO 10 m, VITO 16 m, MYRIL 12 m, MR-WO 10 m.

**Rekan hewan** (MUSTANG, AURIX, BUNGLO, WEBRA, SPIKO, MYKRO) hanya boleh dipilih satu. AURIX dan BUNGLO memakai satu tombol kemampuan yang sama (kiri granat ledak, atau tombol B); MUSTANG pasif tanpa tombol.

**Kekuatan musuh:** darah dan damage musuh 2x lipat dari sebelumnya; damage musuh naik 4% tiap gelombang (maksimal +100%). Damage bencana tidak ikut berubah.

**Slide Kontrol & Tampilan** pada tombol (i) kini berupa gambar mini layar bernomor, memakai gambar tombol yang sebenarnya, dengan keterangan di bawahnya.

## Kelebihan 10 MC
<!--MC-->
Senjata, barang, dan ukuran sasaran semua MC sama (tinggi badannya di layar boleh berbeda). Yang berbeda adalah kelebihannya, dan tidak ada dua MC yang sama. Kekuatannya diimbangi: yang kuat di satu sisi mendapat kelemahan atau syarat. Kelebihan berlaku offline dan online. Pada peran Agen Pendamping, MC yang dimainkan AI memakai versi ringkasnya. Di tengah permainan offline, MC bisa diganti sekali tiap gelombang.

| MC | Kelebihan | Rincian |
|---|---|---|
| **RAIN**, Penjelajah Kasual | Ransel Penjelajah | Medkit memulihkan 75% nyawa (MC lain 50%) dan bisa dibawa sampai 12. Koin dari musuh dan misi +20%. Batas bawaan peluru +50%. Saat hujan bergerak 10% lebih cepat. |
| **HANZO**, Ninja Bayangan | Langkah Senyap | Damage senjata jarak dekat +60%. Musuh baru menyadarinya dari jarak 30% lebih dekat. Luka jatuh berkurang 60%. Bergerak 8% lebih cepat. |
| **BRAWN**, Prajurit Kekar | Badan Baja | Darah 150%. Damage semua senjata +10%. Kelemahan: bergerak 15% lebih lambat, isi ulang 25% lebih lama, dan medkit hanya memulihkan 35% nyawa. |
| **CIPHER**, Siber Taktis | Bidikan Digital | Tembakan kepala +40% damage. Damage ke robot, drone, dan mesin lain +25%. Luka dari mesin berkurang 25%. Sebaran tembakan 15% lebih rapat. |
| **ORION**, Siborg Biru Perak | Perisai Energi | Perisai menahan 35 luka, lalu terisi lagi setelah 5 detik tidak terkena serangan. Tahan 3 kali lebih lama di dalam air. |
| **FROST**, Makhluk Berbulu Putih | Bulu Tebal | Luka yang diterima berkurang 15%. Saat hujan salju: damage +10% dan luka berkurang 10% lagi. Badai salju dan salju tebal tidak memperlambat atau melukainya. |
| **LYRA**, Penjelajah Cekatan | Kaki Angin | Bergerak 12% lebih cepat. Tenaga lari habis 50% lebih lambat. Punya peluang 15% menghindar dari serangan musuh. Lompatan lebih tinggi. |
| **VESPER**, Penyihir Bayangan | Penyerap Jiwa | Tiap musuh yang ia kalahkan memulihkan 2,5% nyawa. Damage malam hari +15%. Damage ke hantu +15%. |
| **JADE**, Prajurit Taktis | Latihan Tempur | Isi ulang 30% lebih cepat. Sebaran tembakan 35% lebih rapat dan damage tidak berkurang karena jarak. Granat +40% damage. Luka dari ledakan dan bantingan berkurang 40%. |
| **NOVA**, Urban Futuristik | Adrenalin | Setiap mengalahkan musuh: 6 detik menembak dan mengisi ulang 30% lebih cepat serta bergerak 15% lebih cepat. Hitungannya diperbarui tiap musuh kalah. |
<!--/MC-->

## Peta Dunia
Peta seluas 480 × 480 m. Bukit tinggi di barat laut punya danau di puncaknya; lerengnya landai dan bisa didaki dari hampir semua arah, dan hanya sisi air terjunnya yang berupa tebing. Air terjun itu mengalir ke danau di kaki bukit, lalu sungai panjang membawanya ke danau berpulau di tenggara dan terus ke laut di barat daya (pojok kiri bawah peta). Seperempat peta di kanan atas naik perlahan sampai puncak setinggi 32 m, titik tertinggi peta. Di sana ada gardu pandang kayu dengan pagar, bangku, teropong, dan bendera, menghadap barisan pegunungan bersalju, lembah berkabut, dan danau kecil di kejauhan.

**Di luar batas peta** hanya ada pemandangan; area main tetap 480 × 480 m dan tidak ada musuh, rekan, atau benda yang bekerja di luarnya. Tiap sisi berbeda: utara hutan cemara di perbukitan yang menyambung ke pegunungan, barat hutan campuran rapat, timur padang rumput berpohon jarang dengan batu alam, dan selatan pantai berpohon kelapa lalu laut lepas dengan pulau berkabut dan kapal layar. Makin jauh makin kabur, jadi tepi dan pojok peta tidak terlihat terpotong.

 Semua bukit punya lereng landai. Bagian curamnya hanya sedikit, yaitu di sisi yang berbatasan dengan sungai, danau, atau laut. Bangunan didirikan di tanah datar di luar kaki bukit, jadi tidak ada yang terbenam di lereng. Vegetasi beragam (akasia, baobab, willow, cemara tinggi, bambu, maple, pakis, semak bunga, alang-alang, jamur) dan bangunan baru (zigurat, menara kayu, kincir angin, gereja, lumbung, benteng, lingkaran batu, obelisk, perkemahan, jembatan). Bangunan toko hanya didirikan di tanah datar supaya tidak tenggelam di lereng.

**Toko:** ada 4 bangunan toko, masing-masing di tengah satu dari 4 persegi sama besar pembagi peta (tidak di pinggir). Tombol toko hanya aktif di dalamnya.

**Benda di peta:** jumlah senjata, peluru, Medkit, granat, dan perlengkapan 3 kali lipat dan tersebar merata di seluruh peta. Benda yang tidak segera diambil menghilang (sekitar 70 sampai 150 detik) dan muncul tiba-tiba di tempat acak lain, seperti game FPS. Tiap permainan dimulai, semua benda disebar ulang di tempat acak yang berbeda. Jumlah senjata, peluru, granat, dan perlengkapan mengikuti kesulitan: Mudah 1,5 kali, Normal 1 kali (jumlah dasar), Susah 0,5 kali (Medkit tidak berubah). Tong, semak, rumput, dan tanaman kecil lain juga ditata ulang di lokasi acak setiap permainan baru, disebar merata ke seluruh peta. Di Susah pun semua jenis senjata tetap tersedia (tiap senjata selalu muncul setidaknya satu di peta), dan penyebaran senjata dibuat merata antarjenis.

**Peta penuh:** ketuk bagian tengah radar (atau tekan N di keyboard). Game dijeda dan tampil peta utuh: air (laut, danau, dan sungai), pantai, jalan truk dan jembatan, air terjun, bukit, puncak, bangunan, toko (rumah merah), tower (T putih = tower tengah, T jingga = gedung 10 lantai), benda, musuh, rekan, dan posisimu. Seluruh peta selalu terlihat utuh, dengan keterangan warna di sampingnya (layar mendatar) atau di bawahnya (layar tegak). Ketuk lagi untuk kembali bermain.

**Tombol lompat:** kini di kanan atas tombol isi ulang, ukuran 80% dari sebelumnya, berikon orang melompat.

## Fenomena Langit

Tiga fenomena mengubah langit, cahaya, dan musuh yang keluar. Hanya satu yang bisa terjadi pada satu waktu, dan selama fenomena berlangsung tidak ada bencana baru.

| Fenomena | Waktu | Yang terlihat | Pengaruh | Peluang alami |
|---|---|---|---|---|
| **Bulan Darah** | terbit 18.30, aktif 20.00 sampai 04.00, berakhir 05.30 | bulan membesar dan memerah, langit dan cahaya ikut merah | hantu tambahan muncul; semua hantu 12% lebih cepat dan lebih awas | 20% tiap malam biasa |
| **Gerhana Bulan Total** | mulai 19.30, total 22.30 sampai 01.30, berakhir 04.30 | bayangan bumi yang gelap menutup bulan putih sedikit demi sedikit sampai tertutup sempurna; bintang makin banyak dan bima sakti terlihat | Manusia Serigala Merah (darah dan serangannya sama dengan Manusia Serigala Mutasi, disesuaikan dengan tingkat gelombang) keluar hanya saat totalitas, sebagian dari pegunungan kanan atas; manusia serigala 12% lebih cepat | 10% tiap malam biasa |
| **Gerhana Matahari Total** | mulai 09.00, total 11.00 sampai 14.00, berakhir 16.00 | bulan menutup matahari, lalu korona dan cincin berlian terlihat; siang menjadi gelap dengan cakrawala jingga | hantu dan hewan malam bisa keluar di siang hari saat totalitas | 5% tiap siang biasa |

- **Dua cara muncul.** Wajib, di gelombang yang musuhnya membutuhkan fenomena itu. Alami, lewat satu undian tiap siang dan tiap malam di gelombang lain. Gelombang bos dan gelombang wajib tidak ikut undian.
- **Gelombang wajib:** 18 (gerhana matahari, Hyena Mutasi), 33 (Bulan Darah, Kuyang dan Gundul Pringis), 37 (gerhana matahari, Kuntilanak dan Pocong), 42 (gerhana bulan, Manusia Serigala Merah), 47 (Bulan Darah, Kuntilanak Merah dan Banaspati Biru). Musuh itu ditahan dulu, keluar sedikit demi sedikit saat fenomenanya sampai di fase puncak, dan berhenti keluar saat fase itu selesai. Yang sudah keluar tetap harus dilawan.
- **Pemberitahuan** muncul sekali: pukul 12.00 untuk malamnya, dan pukul 00.00 untuk siangnya. Semua kejadian bisa dibaca lagi di menu Informasi, halaman Fenomena Langit.
- **Pengaman:** kalau fenomena wajib gagal terjadi, jadwalnya diulang sekali; kalau tetap gagal, musuhnya keluar tanpa fenomena supaya gelombang tidak macet.
- Matahari dan bulan berada lebih rendah selama fenomena supaya terlihat tanpa mendongak: gerhana matahari di selatan (arah laut), Bulan Darah dan gerhana bulan di utara.
- Fenomena ikut tersimpan di simpanan permainan, dan sama untuk semua pemain online.

## Peringkat Agen (terkuat sampai terlemah)

Peringkat ini penilaian saya dari angka di kode dan hasil simulasi: kontribusi damage ke musuh dan bos, perlindungan tim, kegunaan khusus (ekonomi, bencana, hantu), serta ketahanan. Peringkat bisa berubah mengikuti situasi, jadi tiap agen diberi kemungkinan naik dan turun beserta alasannya. Ini bukan aturan permainan, hanya panduan memilih formasi.

**Tingkat kesulitan penggunaan:** *Mudah* = otomatis atau pasif, tinggal pilih. *Sedang* = ada syarat posisi atau tombol skill yang perlu ditekan di saat yang tepat. *Sulit* = bergantung pada kondisi dan keputusanmu.

| No | Agen | Mengapa kuat atau lemah | Bisa naik ke | Bisa turun ke | Kesulitan |
|---|---|---|---|---|---|
| 1 | MUSTANG | Tidak bisa mati dan tidak diserang; rekan +20% gerak dan jeda serang −10%, slot senjata 10, peluru x4. Menguatkan seluruh tim tanpa risiko apa pun (terlalu kuat). | Tetap 1 | 3, jika senjata dan pelurumu sudah melimpah | Mudah |
| 2 | AXEL | Damage seluruh tim +15%, damage diterima tim −10%, darah 125%, pukul 6 damage/dtk. Efeknya ke semua orang sekaligus. | 1, jika timmu berisi banyak penyerang | 6, saat musuh hantu mendominasi (damage ke hantu −15%) | Mudah |
| 3 | AURIX | Pusaran 10 dtk radius 13 m: 5% darah tersisa per detik ke semua musuh (sekitar 40% darah bos, termasuk hantu dan mesin). Persentase, jadi makin kuat melawan bos (cenderung terlalu kuat). | 1, di gelombang bos | 10, jika musuh banyak yang terbang jauh atau slot hewan terpakai | Sedang |
| 4 | BUNGLO | Berubah jadi kamu 12 dtk dengan senjata dan peluru tanpa batas, statistik 120%. Kekuatannya ikut senjatamu. | 2, jika kamu membawa senjata kelas atas | 14, jika senjatamu lemah (darah hanya 60%) | Sulit |
| 5 | HA-YHA | 18 damage per tembakan sampai 100 m (kepala x2,4), bersembunyi di semak. Pembunuh bos jarak jauh. | 3, jika semak banyak dan musuh jarang mendekat | 13, jika musuh cepat menempel dan semak sedikit | Sedang |
| 6 | CAPING | Pusaran 20 dtk (kena semua musuh, bos, dan hewan sekitar): 5% darah tersisa yang menurun ke 0%, sekitar 39% darah per pusaran. Lempar diri hanya ke musuh udara, sehingga kuat bila ada pengatur musuh bergerombol. | 3, di gelombang bos dengan pasukan | 20, melawan satu sasaran tanpa kerumunan | Mudah |
| 7 | SENTRA | Damage semua bencana berkurang 60% (25% kemungkinan berkurang 80%), perahu, pagar, shield petir, parasut. Tidak melawan musuh; tak tergantikan di gelombang bencana. | 3, di gelombang penuh bencana | 20, di gelombang bos tanpa bencana | Mudah |
| 8 | PEBBLE | Tidak bisa mati; saat nyawamu <20%, tim berlindung 15 dtk dan serangan dipantulkan (100% turun ke 0%). Penyelamat terakhir. | 3, di tingkat sulit | 14, di tingkat mudah (jarang terpakai) | Mudah |
| 9 | SENA | Sniper tanpa reload, 13 damage per 2 dtk, akurasi 85%, mengincar bos lebih dulu. Stabil di 25–80 m. | 6, di gelombang bos | 15, jika musuh sering menempel | Mudah |
| 10 | KAGE | Pedang cepat (sekitar 6,9 damage/dtk) kini juga ke penembak jarak jauh; tim menghilang 5 dtk dan +20% gerak. | 6, di gelombang musuh dekat yang ramai | 16, melawan banyak penembak (harus mendekat dan terkena tembakan) | Mudah |
| 11 | FELOUR | Sayap penyembuh: 5 HP/dtk tim 8 dtk, dan mengangkut karakter utama kabur saat nyawa <15%. Satu-satunya penyelamat MC dari dekat kematian. | 6, di peran Agen Pendamping (MC sering sekarat) | 19, jika MC jarang terluka | Mudah |
| 12 | TWIN | Menyelesaikan misi, koin misi +50%, peluang 40% senjata mahal. Penghasil ekonomi terbaik. | 5, di gelombang awal sampai tengah | 18, di gelombang akhir saat misi sudah sedikit | Mudah |
| 13 | MYRIL | Sedot darah 4 damage/dtk dari musuh berdarah (bos maksimal 20 dtk), 50% hisapan menyembuhkan seluruh tim. Penyembuh sekaligus penyerang. | 8, di gelombang bos atau musuh besar | 20, jika tidak ada musuh berdarah darat | Mudah |
| 14 | BRAVO | Darah 150%, shotgun (sekitar 6 damage/dtk), paling sering diincar sehingga melindungi pemain. | 9, di gelombang banyak musuh dekat | 19, melawan musuh jarak jauh | Mudah |
| 15 | GAJARA | Getaran Tanah 10 damage area, pukulan 2x lebih cepat 8 dtk, damage hewan musuh ke tim berkurang 40% (termasuk hewan zombie dan mutasi). Gerak lambat (70%). | 8, di gelombang hewan | 20, di gelombang tanpa hewan | Sedang |
| 16 | MYKRO | Merasuki musuh berdarah terkuat (bukan bos): darah 500% dan damage 250% 11 dtk, hewan udara membuatnya terbang. Kelinci aslinya sangat rapuh. | 9, jika ada musuh kuat nonbos | 24, jika tidak ada sasaran yang cocok | Sulit |
| 17 | MEDIKA | Menyembuhkan tim 0,5%/dtk (3% saat kamu diam), pisau 4 damage/dtk, darah 60%. Kini bersaing dengan FELOUR dan MYRIL. | 11, di tingkat sulit | 22, jika tidak ada yang terluka | Mudah |
| 18 | VITO | Satu-satunya yang bisa jual beli di mana saja dan koin serta harga jual +50%. Damage kecil (sekitar 1/dtk) tetapi tak tergantikan untuk ekonomi. | 12, jika kamu sering kekurangan koin | 24, jika koin sudah melimpah | Mudah |
| 19 | JAGRA | Karabin otomatis stabil (4 damage/dtk, 8–30 m). Tidak punya kelebihan khusus. | 14, jika kamu butuh damage tambahan | 22, jika ada penyerang lain yang lebih kuat | Mudah |
| 20 | RUMI | Tiga proyektil energi (9 damage jika semua kena) tiap 2,2 dtk, percikan 2 m, kena udara dan darat. | 15, melawan gerombolan | 22, melawan satu sasaran | Mudah |
| 21 | AUTO | Darah 150%; saat nyawamu <20% menyatu jadi armor 15 dtk (kamu pulih 1 HP/dtk, damage +50%). Lambat (75%). | 12, di tingkat sulit | 24, saat nyawamu jarang rendah | Mudah |
| 22 | BOUNCE | Damage dasar 1,7/dtk, naik 10% berlipat tiap kill (sampai 20 tumpukan, bisa 6,7x), menghindar 35%. Rapuh (darah 50%). | 12, di gelombang banyak musuh | 25, saat kill jarang | Sedang |
| 23 | LUMIO | Malam: hantu dalam 18 m kehilangan 4% darah tersisa/dtk; lampu menembak musuh terbang. Siang lemah. | 10, di gelombang hantu (malam) | 27, di siang hari tanpa musuh terbang | Mudah |
| 24 | MR-WO | Tank pendek: darah 40%, pukul 2 damage/dtk, tiap gugur lalu kembali darah dan damage naik 20%. | 18, jika sering gugur di permainan panjang | 26, jika jarang gugur | Mudah |
| 25 | BRUTUS | Darah 350% dan paling sering diincar, tetapi damage dan gerak hanya 40% (sekitar 1 damage/dtk). Tiap gugur lalu kembali, damage naik 1 tetapi darah turun 5%. Pasif Tameng Hidup: peluru musuh yang mengenai badannya (area +20%) terserap, satu-satunya pelindung tembakan. Penahan, bukan penyerang. | 16, jika kamu sering terjepit | 28, saat musuh jauh dan tidak ada yang diincar | Mudah |
| 26 | MBAHAKA | Air suci ke semua musuh (hantu 100%, mesin 66,7%, lainnya 33,3%; sekitar 1,7 damage/dtk) dan 25% membatalkan bencana (−35% damage jika tetap terjadi). | 14, di gelombang hantu dengan bencana | 28, tanpa hantu dan bencana | Mudah |
| 27 | SPIKO | Duri 1,5 damage/dtk dan Duri Badai 6 dtk (sekitar 21 damage per musuh). Serangan biasa lemah, 120 dtk cooldown. | 19, di gelombang gerombolan | 29, jika musuh tersebar | Sedang |
| 28 | WEBRA | Tidak ada damage: jaring menahan musuh diam (bos 3 dtk), hantu hanya melambat 40%. Jatuhkan Terbang: musuh terbang yang terjaring jatuh ke tanah dan tidak bisa terbang 8 dtk (satu-satunya penjatuh musuh udara). | 21, di gelombang gerombolan besar | Tetap 28 | Sedang |
| 29 | LUNA | Kucing kecil: 3 damage per 3 dtk (tiap kena damage naik 5% dan gerak 3% berlipat, maks 50 tumpukan), gerak 60%, darah 50%. Pasif Tanda Pemburu: musuh yang ditandai menerima +25% damage dari semua sumber (unik). | 20, jika sering kena beruntun | Tetap 29 | Mudah |
| 30 | CABBAGE | Tank penahan: kubis kecil 3 damage per 3 dtk (20 m, darah 40). Saat mati berubah jadi kobis raksasa 30 dtk (6 damage per 1,5 dtk, 38 m, darah 160); waktu habis = kembali kecil seketika, gugur sungguhan hanya jika darah raksasa habis. Darah dasar kecil turun 10% tiap mati. | 21, jika sering jadi raksasa | Tetap 30 | Sedang |

## Online (tahap 1: lobi dan room)
Saat game dibuka muncul pilihan **OFFLINE** (bermain sendiri seperti biasa) dan **ONLINE**.

- **Masuk online:** isi nama pemain dan **PIN**. PIN disimpan di database Supabase milikmu dan diperiksa oleh server, bukan di kode game. Ganti PIN dengan `update app_cfg set v = '654321' where k = 'pin';` di SQL Editor Supabase.
- **Daftar room:** menampilkan nama room, host, kesulitan, aturan peran, dan jumlah pemain. Ikon gembok berarti room pakai kode.
- **Kode join:** tiap room baru mendapat kode 6 angka yang hanya diketahui host dan orang yang diberi tahu. Kode salah berarti tidak bisa masuk. Host bisa memilih room terbuka tanpa kode.
- **Buat room (pengaturan host):** tingkat kesulitan, aturan peran (Bebas, Semua MC, atau 1 MC + agen pendamping), jumlah rekan/agen per pemain (1–3), maksimal pemain (2–4), koin bersama atau pribadi, serta daftar agen yang dilarang. Pengaturan bisa diubah host selama di lobi.
- **Lobi:** daftar pemain dengan peran dan agen pilihannya, tanda siap, obrolan teks, dan tombol keluarkan pemain untuk host. Satu agen hanya boleh dipilih satu pemain dalam satu room. Pemain peran agen memainkan satu agen; pemain MC membawa rekan AI sebanyak batas room.
- **Mulai:** host bisa memulai bila semua siap dan aturan terpenuhi (mode 1 MC + agen butuh tepat 1 MC).
- **Perlengkapan online:** di permainan room, senjata, amunisi, granat, medkit, dan perlengkapan yang beredar serta peluang jatuh dari musuh hanya 50% dari permainan biasa.
- **Setelah kalah atau mengulang:** kamu kembali ke lobi room (menu awal permainan tidak muncul). Jika host menutup room saat bermain, permainan jalan terus dan perlengkapan kembali normal.
- **Dunia bersama (tahap 2A):** saat host menekan Mulai, semua pemain memuat ulang halaman dengan benih dunia yang sama lalu tersambung kembali ke room secara otomatis. Peta, pohon, dan bangunan jadi sama bagi semua pemain. Game dimulai setelah semua pemain tersambung kembali (maksimal 40 detik, pemain yang tidak kembali dikeluarkan).
- **Pemain saling terlihat:** posisi dan arah tiap pemain dikirim 5 kali per detik (1 kali per detik bila diam). Pemain lain tampil sebagai model MC atau agen yang dipilihnya, lengkap dengan nama di atas kepala. Bila tidak ada kabar 12 detik, avatar hilang dan muncul pesan "terputus".
- **Musuh bersama (tahap 2B):** hanya host yang menjalankan gelombang, musuh, bos, dan bencana alam; pemain lain melihat salinan musuh (diperbarui 5 kali per detik). Tembakan pemain lain mengurangi darah musuh di host, koin dan skor kill diberikan ke pemain yang menembak. Serangan musuh ke pemain lain dikirim host ke pemain tersebut. Hewan liar dan item tetap lokal tiap pemain.
- **Skala musuh:** jumlah musuh per gelombang ×1,5 (2 pemain), ×1,75 (3 pemain), ×3 (4 pemain). Bos tetap 1 ekor dengan darah ×1,25 / ×1,5 / ×2.
- **Nyawa MC:** tiap pemain MC punya 3 nyawa. Setelah tumbang menunggu 15 detik, lalu 25 detik, lalu 40 detik untuk bangkit; setelah nyawa ketiga habis pemain menonton rekan. Tim kalah jika semua MC kehabisan nyawa. Agen pendamping bebas gugur seperti biasa selama MC hidup.
- **Lobi:** nama dan PIN selalu diminta setiap menekan ONLINE. Pilih peran dan agen (boleh diganti), lalu tekan KUNCI PILIHAN; setelah semua pemain mengunci, permainan mulai otomatis dalam hitung mundur 5 detik (batal jika ada yang membuka kunci). Host boleh menekan MULAI kapan saja tanpa menunggu kunci; tetap ada hitung mundur 5 detik (bisa dibatalkan host). Obrolan terbaca semua pemain.
- **Toko, info, dan menu jeda tidak menjeda game di mode online:** dunia terus berjalan walau host (atau pemain mana pun) membuka menu.
- **Tema gelombang** di mode online hanya berupa notifikasi (tanpa pop-up dan tanpa menjeda host).
- **Sasaran musuh dan bos:** semua pemain beserta agen-agennya (bukan hanya host). Bantingan area bos juga mengenai semua pemain di jangkauan.
- **Hidupkan kembali:** rekan yang berdiri dalam jarak 3 m dari pemain tumbang selama 4 detik akan menghidupkannya (darah 60%), tanpa menunggu waktu tumbang habis. Nyawa yang sudah terpakai tidak kembali.
- **Skala musuh mengikuti pemain yang masih hidup:** pemain yang gugur permanen atau terputus tidak dihitung, sehingga gelombang berikutnya menyesuaikan.
- **Ping:** tekan N atau tombol 📍 di panel tim untuk menandai lokasi (tiang berwarna dan nama selama 10 detik, terlihat semua pemain).
- **Panel tim:** menampilkan nama, darah, dan status (⬇ tumbang, ☠ gugur, 📡 terputus) tiap pemain, plus tombol 🪙100 untuk mengirim 100 koin ke rekan (koin tetap pribadi).
- **Terputus:** karakter pemain yang terputus ditahan 60 detik (tidak bisa diserang, tidak dihitung dalam skala musuh); jika tersambung kembali ia lanjut, jika tidak dikeluarkan.
- **Papan skor** pemain muncul di akhir permainan (kill, skor, koin, jumlah menghidupkan rekan, jumlah tumbang).
- **Lobi:** tiap agen diberi ikon peran (🛡 tank, ✚ penyembuh, ⚔ penyerang, ✦ dukungan) dan ada ringkasan komposisi tim dengan peringatan bila belum ada penyembuh atau tank.
- **Ringan:** host hanya mengirim musuh dalam radius 200 m dari pemain mana pun, dengan laju adaptif (5 / 3 / 2,5 kali per detik menurut jumlah musuh) dan angka dipadatkan. Salinan musuh jauh dianimasikan lebih jarang dan disembunyikan di atas 210 m. Pesan jaringan dikurangi agar aman di batas gratis Supabase. Panel tim menampilkan ping (📶 ms).
- **Seru:** bonus koin tim tiap gelombang baru (15 + 2 × nomor gelombang), bonus tiap kelipatan 25 kill tim, +50 koin dan +100 skor untuk yang menghidupkan rekan, chat dalam game (tekan Enter, Esc untuk batal), dan 🏆 untuk pemain terbaik di papan skor.
- **Nyawa tim bersama (opsional, dipilih host saat membuat room):** kuota tim = 2 + 2 × jumlah pemain, tiap tumbang memakai 1 kuota dan bangkit 15 detik. Saat kuota habis, pemain yang tumbang berikutnya menonton rekan. Kuota tampil di panel tim.
- **Serangan area musuh** (sinar UFO, cincin api Banaspati, bantingan bos) kini mengenai semua pemain dalam jangkauan; bencana alam berjalan di tiap pemain.
- **Host keluar atau terputus:** pemain lain mendapat layar "Permainan online berakhir" dengan skor dan gelombang terakhir, lalu bisa memulai permainan offline.
- **Jaringan lambat:** ping dikirim ke host; bila ping pemain di atas 300 ms, host memperlambat kiriman musuh (×1,6, atau ×2,5 di atas 600 ms) dan pemain tersebut mengirim data lebih jarang. Batas putus koneksi dalam permainan dilonggarkan menjadi 30 detik, dengan peringatan "Koneksi ke host lemah" setelah 6 detik. Indikator ping berwarna hijau/kuning/merah.
- **Info rekan:** banner saat rekan tumbang, gugur, atau bangkit; panel tim menampilkan jarak ke tiap rekan. Layar "Menyambung kembali" punya tombol BATAL dan MULAI TANPA YANG BELUM TERSAMBUNG.
- **Belum ada:** migrasi host (host keluar = permainan berakhir) dan masuk kembali ke permainan yang sedang berjalan setelah halaman dimuat ulang.
- **Pengaturan server:** jalankan `supabase_setup.sql` di Supabase, lalu isi `SB_URL` dan `SB_KEY` di kode game.

## Bangunan Lebih Lega dan Gerak Anti-Macet

- **Bangunan:** tinggi tiap lantai 4,6 m (langit-langit bersih 4,3 m), pintu standar 3,4 m lebar x 4,1 m tinggi, tangga 2,6 m lebar dengan 10 anak tangga. Gudang dan lumbung punya pintu lebih lebar lagi. Lubang plafon di atas tangga diperpanjang di sisi bawah supaya agen tinggi tidak membentur plafon. Agen besar seperti Brutus (monster) dan Matengga bisa masuk lewat pintu dan naik tangga di semua bangunan.
- **Bos dan musuh raksasa** (misalnya Oars, Gendboss) tetap terlalu besar untuk masuk bangunan, itu disengaja.
- **Pencari jalan:** musuh, bos, hewan liar, hewan jinak, rekan AI, dan karakter utama AI sekarang mencari jalan sendiri. Mereka memutari tembok, pohon, batu, pagar, dan semak, atau lewat dalam bangunan bila pintunya membuat jalan lebih dekat. Untuk mencapai lantai atas mereka masuk lewat pintu mana pun yang terdekat lalu naik tangga. Kalau macet karena tong atau truk, mereka mencari jalan lagi.
- **Bos dan musuh yang terlalu besar untuk pintu** menunggu di depan pintu dan hanya bisa menyerang kalau kamu terlihat dari sana.
- **Musuh dan hewan terbang tidak bisa menembus tembok, lantai, dan atap.** Mereka naik melewati atap atau membelok. Yang kecil (elang, kelelawar, drone, Banaspati, kuyang) mengejar ke dalam lewat pintu, jendela, atau tangga. Yang besar (UFO, drone UFO, Naga Hitam, Malaikat Putih) tetap di luar dan hanya bisa mengenai kamu lewat pintu atau jendela yang terbuka. Burung di langit juga menghindari gedung tinggi.
- **Hantu ikut berjalan lewat pintu dan tangga**, tidak lagi menembus dinding. Kuntilanak tidak bisa berpindah gaib ke dalam bangunan.
- **Serangan terhalang bangunan:** pukulan, terkaman, sambaran, bantingan, raungan, sinar UFO, kilat, percikan ledakan, dan lingkaran api tidak menembus tembok, lantai, dan atap. Skill yang jatuh di bangunanmu dari luar bergeser ke luar tembok. Yang masih bisa masuk hanya peluru dan bola api yang tepat melewati pintu atau jendela, dan api di depan pintu bila kamu berdiri kurang dari 2,2 m dari pintunya.
- **Rekan AI dan karakter utama AI** naik ke lantai tempat kamu atau barang berada lewat pintu dan tangga, tidak lagi melompat-lompat atau mengambil barang menembus lantai.

## Tampilan Terbaru

- **Waktu barang (1 jam permainan = 5 detik):** barang yang tidak diambil hilang, lalu muncul lagi di tempat acak lain. Senjata api 24 jam, perlengkapan 18–24 jam, peluru, granat, medkit, dan senjata jarak dekat 12–20 jam. Senjata api dan perlengkapan terbaru terus berpindah sampai diambil; barang lain berhenti sesudah 3 hari supaya peta tidak penuh. Barang tidak hilang saat ada pemain di dekatnya. Sisa jam senjata api tertulis di peta. Barang di peta kini ikut tersimpan.
- **Pintu air selebar sungai:** bangunan beton dengan daun pintu baja dari tepi ke tepi. Saat misinya berjalan, sungai benar-benar terhalang; tiap roda tuas di kedua tepi mengangkat separuh pintu.
- **Bangunan misi tetap ada di peta:** pintu air, gubuk generator dengan roda air, antena menara, dan pemancar anomali. Peti harta, paket barang, dan puing hanya ada selama misinya.
- **Senjata baru mudah ditemukan:** pertama kali muncul 35–90 m dari pemain di tanah terbuka, diumumkan nama, jarak, dan arahnya, serta diberi nama dan lingkaran putih di peta. Legenda peta memuat warna tiap jenis senjata dan barang.
- **Hujan jadi gerimis lembut** tanpa bunyi tetes, dan suara sungai lebih pelan.
- **Suara makhluk lebih alami:** semua suara hewan, musuh, bos, dan rekan AI dibuat ulang (80-an suara) dengan meniru pita suara, napas, dan rongga mulut. Tiap suara punya beberapa versi dan nada acak supaya tidak terdengar berulang. Bunyi "bip" robot dan tembakan musuh diganti bunyi servo, relai, dan letusan pendek.
- **Suara ledakan hanya untuk ledakan:** granat, tong, dan truk. Bantingan, tubuh roboh, lemparan, semburan api, angin, dan petir memakai bunyinya sendiri.
- **Tanpa dengung datar:** angin, hujan, sungai, banjir, dan topan sekarang naik turun tidak beraturan, lebih pelan, dan nada paling rendahnya dibuang.
- **Suara berjangkauan:** dekat jelas, menengah samar dan teredam, di luar jangkauan tidak terdengar. Dinding ikut meredam.
- **Petir menyambar acak:** pohon, bangunan, musuh, hewan, atau tanah kosong; pemain hanya sesekali. Online, semua pemain melihat petir yang sama.
- **Pohon dan bangunan bisa terbakar** oleh petir dan ledakan. Apinya menjalar, melukai yang terlalu dekat, bisa merambat ke pohon sebelah saat kering, lalu padam sendiri. Hujan mempercepat padamnya.
- **Online satu dunia dan rebutan:** musuh, bos, hewan, senjata, peluru, perlengkapan, granat, dan medkit adalah benda yang sama untuk semua pemain. Tuan rumah jadi wasit: satu barang hanya untuk satu orang, yang duluan yang dapat, yang kalah cepat melihat tulisan "Keduluan (nama)!". Rekan AI ikut aturan yang sama, dan pemain yang tumbang tidak bisa mengambil barang.
- **Misi online diperebutkan:** semua pemain melihat satu misi dengan titik dan kemajuan yang sama. Hadiahnya hanya untuk pemain yang menyelesaikannya. Pada misi antar atau kawal, hanya yang ikut membawa atau mengawal yang bisa mengantar.
- **Berlaku di semua mode:** offline, online, dan kode rahasia. Di room online hanya tuan rumah yang mengundi misi dan memunculkan jatah barang; tamu menerimanya lewat jaringan, lengkap dengan level perlengkapannya, jadi peta semua pemain sama. Hari persiapan (gelombang 0) memakai jatah gelombang 1 supaya peta tidak kosong saat mulai. Saat SIMPAN dimuat lagi, gelombang, misi, kemajuan misi, titik-titiknya, dan jatah barang gelombang itu dikembalikan apa adanya, dan hadiah misi tidak diberikan dua kali. Kode rahasia lompat gelombang dan lompat ke akhir juga ikut menyegarkan jatah barang dan misinya.
- **Misi harian baru:** misi lama dihapus seluruhnya. Satu gelombang = satu hari penuh (06.00 ke 06.00), jadi tiap gelombang ada satu misi harian yang diundi sekali di awal hari. Undiannya memakai benih peta, jadi misinya tetap sama walau permainan dijeda, masuk toko, atau dimuat ulang, dan misi yang sama tidak keluar dua hari berturut-turut. Sepuluh misi dengan peluangnya: pulihkan listrik kota 10%, harta karun dasar laut 2,5%, pintu air 15%, selamatkan penjaga toko 15%, pulihkan komunikasi 12,5%, logistik gudang 12,5%, padamkan kebakaran hutan 10%, ambil persediaan medis 10%, pulihkan jalur transportasi 7,5%, selidiki sinyal anomali 5%.
- **Hadiah misi:** helm Lv2 (listrik), kacamata Lv2 (penjaga toko), sepatu Lv2 (komunikasi), rompi Lv2 (transportasi), 2 granat ledak (gudang), 2 granat asap (kebakaran), 2 medkit (medis), AK-47 (anomali, boleh didapat sebelum gelombang 14), dan koin untuk semuanya. Harta karun dasar laut punya misi sampingan berpeluang 1 dari 40 yang memberi satu perlengkapan Lv3. Tiap hadiah hanya diberikan sekali.
- **Dunia ikut berubah saat misi:** selama misi listrik berjalan, lampu jalan dan cahaya jendela seluruh kota padam, lalu menyala lagi begitu generator di kaki air terjun hidup. Benda misinya sederhana dan kusam: gubuk generator beratap seng, peti harta di dasar laut terdalam, gerbang dan tuas di sungai, antena di puncak menara, peti logistik di depan gudang, titik api di hutan, peti medis, puing di jalan, dan pemancar bertiga kaki.
- **Perlengkapan jadi 4 level:** sepatu, rompi, helm, dan kacamata kini Lv1–Lv4 dengan efek 5% → 10% → 20% → 40%. Efeknya tidak menumpuk, level tinggi menggantikan level rendah. Semua perhitungan efek dikumpulkan di satu tempat, jadi kecepatan, reload, tahan damage badan dan kepala, tahan bencana, cooldown, dan sebaran tembakan selalu cocok satu sama lain.
- **Jadwal buka perlengkapan:** sepatu G1/13/25/37, rompi G4/16/28/40, helm G7/19/31/43, kacamata G10/22/34/46. Level lama berhenti muncul setelah digantikan.
- **Jadwal buka senjata:** tiap senjata baru terbuka pada gelombang tertentu (Glock G2, SPAS-12 G3, FAMAS G4, MP5 G5, USP G7, Remington G8, M4A1 G9, Kar98k G10, Desert Eagle G12, AA-12 G13, AK-47 G14, M24 G15, LMG M249 G18, AWP G20, HMG M2 G25, 50 Cow G30, dan seterusnya). Sebelum gelombangnya, senjata itu tidak muncul di peta dan tidak ada di toko.
- **Jatah barang tiap gelombang:** barang tidak lagi diisi ulang terus-menerus. Tiap awal gelombang muncul jatah tetap: senjata yang baru terbuka, beberapa senjata lama, peluru sesuai senjata yang sudah terbuka, 1 granat ledak, 1 granat asap, dan 2 medkit. Peluru sebuah jenis tidak pernah muncul sebelum ada senjata jenis itu. Lihat waktu barang di atas.
- **Harga toko baru** mengikuti buku: sniper 900/600/750/1400, pistol 200/400/300, shotgun 350/450/550, rifle 700/600/500, MG 500/700/1200, peluru pistol 40, shotgun 60, rifle 75, sniper 100, MG 125, granat ledak 60, granat asap 50, medkit 75.
- **Lebih lancar:** musuh gelombang keluar bertahap, tidak sekaligus dalam satu saat. Model karakter disiapkan sedikit demi sedikit, hewan dan tanaman yang jauh digambar lebih ringan, dan riak air dihitung seperlunya.
- **Penjaga kelancaran:** bila gambar tersendat, ketajaman layar diturunkan sedikit demi sedikit (paling rendah 66%) lalu dikembalikan sendiri saat sudah lancar. Mutu grafis pilihanmu tidak diubah.
- **Kolong tangga dan sela sempit:** karakter tidak lagi terdorong sendiri ke tempat lain saat terjepit.
- **Hujan dan salju:** hujan kini berupa garis air tipis dengan jarak dan panjang yang berbeda, lebih rapat saat badai. Tiap tetes membuat cincin riak di genangan, sungai, dan danau. Butir salju beragam ukuran dan bentuknya.
- **Suara alam saat bencana:** tidak ada lagi letusan atau sirene di awal. Tiap bencana datang pelan dari jauh selama 10 detik peringatan, membesar, lalu mereda. Topan: angin dan deru rendah yang makin keras saat pusarannya mendekat. Banjir: hujan dan gemuruh air deras. Badai petir: hujan dan guntur yang bergulung. Badai salju: angin melolong. Kebakaran hutan: ranting berderak dan gemuruh api.
- **Suara air di sekitar:** gemericik sungai, deru air terjun, dan debur ombak terdengar dari arahnya, makin dekat makin jelas. Di dalam bangunan suaranya teredam dan hujan terdengar di atap.
- **Ukuran karakter di popup pemilih** (karakter utama, rekan AI, dan agen online) kini memakai satu skala meter yang sama, sesuai lembar ukuran. Gajah GAJARA tampak jauh lebih besar daripada kelinci MYKRO, dan bola BOUNCE memang sebesar bola. Ada garis tinggi tiap meter dan tulisan tinggi badannya.
- **Sikap di popup** sama dengan di permainan: bernapas, menoleh, dan tangan benar-benar memegang senjatanya.
- **Tokoh di latar menu awal** besarnya sebanding, dan setiap karakter di menu Informasi disertai tinggi badannya.
- **Warna kotak peluru** sama di peta, di tanah, di toko, dan di menu Informasi: sniper biru, pistol kuning, shotgun merah, rifle pink, MG hijau.
- **Satu perairan dari puncak sampai laut:** sungai, danau, muara, dan laut kini memakai satu permukaan air, jadi tidak ada lagi garis lurus, lembaran yang menumpuk, atau warna yang berubah mendadak di pertemuannya. Warna mengikuti kedalaman dan kekeruhan: sungai kehijauan, danau jernih, laut biru.
- **Air terjun:** airnya melengkung dari alur di puncak, jatuh makin cepat, terpisah, lalu pecah menjadi gumpalan dan butiran. Ada lapisan tipis di permukaan batu, aliran kecil di sisi, batu basah, percikan, dan kabut air yang terbawa angin. Di kakinya air bergolak dan berbuih pekat, lalu buihnya hanyut, terpecah, dan hilang sebelum menjadi aliran sungai biasa.
- **Arus sungai:** goresan dan buih mengikuti kelokan. Bagian sempit lebih deras, bagian lebar lebih tenang, air berbuih di belakang batu, dan arus melemah saat memasuki danau.
- **Muara:** ombak laut masuk ke mulut sungai lalu melemah ke hulu, permukaan sungai ikut naik turun, dan buih sungai terdorong ke laut lalu tertahan sebentar oleh ombak.
- **Pantai:** ombak menjilat pasir lalu surut. Pasir yang baru ditinggalkan air lebih gelap, dan renda buihnya tertinggal sebentar lalu menghilang.
- **Air mengikuti cuaca:** hujan lama membuat sungai lebih keruh dan air terjun lebih deras, angin menambah riak dan membawa kabut air, badai memperbesar ombak dan buih, dan cahaya bulan berkilau di permukaan air.
- **Senter di POV Tubuh** kini bersinar dari depan karakter, jadi kepala dan punggungnya tidak lagi putih silau.
- **Pohon di danau puncak** yang batangnya terendam air sudah dihilangkan.
- **Kabut lembah:** kabut tipis mengalir di dataran rendah dan di atas air saat fajar, terbawa angin, lalu hilang setelah matahari naik.
- **Api dan asap:** asap diterangi warna api di dekatnya, dan tepi asap, debu, dan cahaya melebur halus ke tanah.
- **Karakter:** rambut berkilau mengikuti arah helainya, kulit dan baju tampak basah saat hujan, dan malam hari ada cahaya bulan di tepi badan supaya karakter tetap terlihat.
- **Bangunan:** tanaman rambat, puing, dan rumput liar tumbuh di kaki tembok yang tidak terawat. Toko, jendela, pintu, dan grafiti tetap bersih.
- **Tumbuhan:** batang bambu beruas, bunga gelagah bulat, warna daun tiap pohon sedikit berbeda, dan padang rumput punya petak tua, muda, dan kering.
- **Tepi sungai dan danau:** lubang gelap berbentuk kotak yang kadang terlihat di tanah dekat sungai sudah ditutup.
- **Langit malam:** bintang berbeda terang dan berkelip, dengan sabuk bintang yang samar.
- **Mutu sedang, rendah, dan HP** kini juga mendapat gradasi warna. Malamnya lebih terang sehingga musuh dan jalan lebih mudah dilihat.
- **Popup dan tombol bergaya mainan karet:** semua popup memakai panel biru berbingkai krem dengan judul kuning, dan semua tombol berwarna, mengilap, melesak saat ditekan, lalu memantul dengan bunyi kecil. Tombol di layar permainan kini bergambar. Ukuran dan letak tombol tidak berubah.
- **Susunan menu mengikuti layar:** di HP tegak semua popup satu kolom dengan tombol tinggi yang mudah ditekan jempol; di HP mendatar dan PC isinya disusun menyamping (dua sampai empat kolom) supaya muat tanpa banyak menggulir. Ukurannya dihitung dari lebar dan tinggi layar, dari HP kecil sampai monitor besar. Tombol yang setara selalu sama besar walau tulisannya berbeda panjang.
- **Layar Menyiapkan sistem:** saat halaman dibuka, popup "Menyiapkan sistem, Mohon ditunggu" menutup seluruh layar sampai game siap, jadi tidak ada tombol yang tertekan sebelum waktunya.
- **Menu awal:** langit cerah, bukit, dan beberapa tokoh yang melompat-lompat. Tombol informasi (i) bisa dibuka sejak pilihan Offline dan Online, dan popupnya selalu paling depan.
- **Kolom PIN online:** ikon mata ada di dalam kolomnya. Tekan untuk melihat PIN; ikonnya tercoret selama PIN terlihat. Kolom nama dan PIN selalu kosong saat dibuka, tanpa saran isian dari sebelumnya.
- **Pratinjau 3D MC dan agen** selalu berbentuk wajar di layar ukuran apa pun, tidak lagi gepeng di PC, dan ukurannya menyesuaikan begitu modelnya selesai dimuat.
- **Popup Cuaca dan Waktu:** tiap pilihan bergambar pemandangan kecil dan semua ubinnya sama besar. Saat cuaca atau waktu terkunci, keterangannya tertulis di dalam popup, pilihan yang tidak bisa dipakai diredupkan, dan keadaan sekarang menyala hijau. Pesan besar permainan kini tampil di atas popup, tidak lagi tertutup.
- **Dinding kayu beragam:** tiap bangunan kayu punya lebar papan, arah papan (tegak atau mendatar), dan ronanya sendiri. Ada papan bermata kayu, papan kelabu kena cuaca, papan pengganti yang masih muda, cat merah yang mengelupas di lumbung, dan sebagian papan lapuk: menghitam, retak, berjamur, sampai bolong di ujungnya.
- **Toko terawat:** tembok, lantai, dan kayunya bersih dan utuh, dengan sangat sedikit lumut. Bangunan lain tetap kotor dan berlumut secara acak.
- **Granat asap** mengeluarkan asap putih pekat, siang maupun malam. Di dalamnya pandanganmu ikut memutih.
- **Barang di tanah** (senjata, peluru, medkit, perlengkapan, granat) tidak lagi memakai tabung cahaya ke langit, sama seperti barang yang jatuh dari musuh. Tandanya di radar dan peta tetap ada. Hanya titik misi yang masih punya cahaya pendek dan tipis, yang memudar ke atas dan menghilang saat kamu dekat.
- **Tombol isi peluru** kini tetap di atas tombol lompat dengan jarak yang lega. Dulu susunannya bisa berubah sendiri dan kedua tombol saling menempel.
- **Pohon beringin** menggantikan pohon berbatang gemuk yang lama: beberapa batang menyatu, dahan melebar, akar gantung, dan tajuk lebat seperti payung.
- **Menara pengawas kayu:** ujung tangganya kini langsung ke bordes dan pintu masuk berkusen, tidak lagi tertutup pagar.
- **Genangan hujan dan kubangan** beriak lembut saat dilewati siapa pun: langkah kaki, hewan, dan keempat roda truk.
- **LUNA dan AURIX di pundak:** saat aman, LUNA duduk di pundak kanan karakter utama dan AURIX bertengger di pundak kiri dengan sayap terlipat. Keduanya turun atau terbang begitu ada musuh. Pemain lain di room online juga melihatnya.
- **Bangunan kotor dan berlumut:** tiap bangunan punya kadar lumut dan kotoran sendiri secara acak. Lumut tumbuh di kaki tembok, sisi utara, bercak di dinding, lantai, dan atap; bangunan dekat air lebih berlumut. Sebagian bangunan tetap bersih.
- **Grafiti cat semprot:** sebelas tulisan (HELL HOUND, ROTTEN COLOSSUS, TOXIC SWAMP, BLOODHORN BEAST, STEEL REAPER, ALIEN OVERLORD, INFERNAL FLAME, FOREST NIGHTMARE, CRIMSON DESTROYER, FALLEN ANGEL, ECLIPSE WEREWOLF) ada di sebelas bangunan berbeda. FALLEN ANGEL di tower tengah; ECLIPSE WEREWOLF menghadap pegunungan tempat Manusia Serigala Merah muncul. Catnya hanya menempel di plester: di tempat plester terkelupas dan batanya terlihat, hurufnya ikut terpotong mengikuti bentuk kelupasan. Letaknya berbeda di tiap dunia.
- **Bulan** kini punya wajah seperti bulan asli: dataran terang, laut bulan yang gelap, dan beberapa kawah.
- **POV Tubuh:** kamera tidak lagi menembus tembok, pagar, atau batas peta. Di tempat sempit kamera naik ke atas kepala. Pagar di puncak berdiri tepat di garis batas, jadi karakter tidak bisa berada di luarnya.
- **Bos tumbang:** tidak ada lagi gerak lambat. Popup kecil "Bos tumbang!" muncul di tengah layar dengan tombol LANJUT (menutup sendiri setelah sekitar 10 detik). Setelah itu pemilihan rekan memakai popup yang sama dengan menu awal, lengkap dengan tampilan agennya. Peran Agen Pendamping memilih agennya lewat popup itu juga, baik di menu awal, setelah bos kalah, maupun saat karakter utama tumbang.
- **Toko** menampilkan gambar tiap barang. Nama Toko dan sisa koin di kiri atas serta tombol ← Kembali di kanan atas tetap diam saat isinya digulir. Tombol Beli (hijau) dan Jual (jingga) semuanya sama besar dan sejajar.
- **Jangkrung** kini mirip Zombie Tengkorak: tulangnya terlihat di balik kulit yang tipis, dengan rambut hitam panjangnya yang lama.
- **Jembatan kayu setengah oval** selebar jalan: papan berserat dengan celah, paku, lumut, bagian yang basah saat hujan, dan pagar di kedua sisi. Pantulannya terlihat di air.
- **Semua karakter bergaya chibi gemuk:** 10 MC, 30 agen, penjaga toko, hewan jinak, hewan buas, zombie, mutan, alien, robot, hantu, dan bos kini punya kepala bundar jauh lebih besar dari badannya, dahi lebar, pipi penuh, dagu mungil, serta mata besar yang berbinar. Leher, badan, lengan, dan kaki dibuat pendek dan tebal. Warna, pakaian, rambut, dan ciri khas tiap karakter tetap. Yang tua tetap tampak tua: rambut dan janggut putih, alis, dan kerutan halus.
- **Hewan dan makhluk:** kepala dibulatkan, moncong dan paruh dipendekkan, telapak digemukkan. Telinga, tanduk, surai, sisik, cangkang, sayap, ekor, dan pola warna dipertahankan, begitu juga jumlah kakinya. Cerberus tetap berkepala tiga dan tiap kepala punya mimik sendiri.
- **Robot:** kepala sensor bulat dengan visor lengkung dan dua mata cahaya. Berlaku juga untuk drone, robot laba-laba, UFO, pesawat tempur, AUTO, SENTRA, LUMIO, dan CAPING.
- **Musuh tetap imut:** luka zombie diganti lebam ungu dan tambalan berjahit. Semua musuh dan bos kini bermata berbinar seperti agen: iris berwarna yang lebar, pupil besar, dua titik kilau, dan garis kelopak gelap. Tiap jenis punya warna matanya sendiri, misalnya toska untuk Zombie Perempuan, biru untuk Zombie Gajah, dan emas untuk mutan.
- **Bidang tembak kepala:** kepala besar tidak membuat tembakan kepala lebih mudah. Bonus kepala hanya berlaku di tengah wajah, seukuran kepala lama. Peluru yang mengenai tepi terluar kepala (rambut atau pipi paling luar) dianggap meleset. Ukuran tabrakan, darah, damage, dan kecepatan tidak berubah.
- **Senjata, barang, dan perlengkapan:** 23 senjata dibuat pendek, tebal, dan bertepi tumpul seperti mainan, baik di tangan maupun di tanah (senjata di tanah kini sama bentuknya dengan yang dipegang). Helm, rompi, sepatu, kacamata, medkit, granat, dan kantong peluru juga gemuk membulat. Warna kantong peluru: sniper biru, pistol kuning, shotgun merah, rifle oranye, machine gun ungu.
- **Bahan karakter dibedakan:** kulit, kain, kulit sepatu, logam, bulu, sisik, tulang, kaca, dan daging busuk memantulkan cahaya dengan cara berbeda.
- **Tangan dan senjata:** dari sudut pandang mata, tangan gemuk dan lengan baju mengikuti MC yang dipilih. Dari sudut pandang tubuh, badan menyerong, kedua tangan menggenggam senjata, dan laras mengikuti arah bidikan. Teman online, MC yang dimainkan AI, dan TWIN juga terlihat memegang senjatanya.
- **Truk kargo enam roda** kini membulat: atap kabin melengkung, lampu depan bulat besar, sudut tumpul, dan ban gemuk. Tetap tiga poros dan enam roda. Badan truk bergetar halus saat mesin hidup, berayun saat melaju, dan miring saat membelok.
- **Persiapan model:** saat pertama dibuka, bentuk halus dibuat di latar belakang. Karakter yang belum selesai tampil dengan bentuk sederhana lalu berganti sendiri. Hasilnya disimpan di perangkat supaya pembukaan berikutnya lebih cepat. Tiap karakter punya tiga tingkat kerincian menurut jarak, dan versi HP lebih ringan.
- **Alam baru:** tanah bercampur rumput, tanah kerikil, pasir di tepi air, dan tebing batu retak. Rumput tumbuh lebat di sekitar pemain, bergoyang ditiup angin, dan rebah saat diinjak. Pohon dan semak kini berdaun sungguhan (ek, maple, pinus, bambu, palem, dedalu, dan lain-lain), sebagian menguning seperti musim gugur.
- **Bangunan baru:** plester yang mengelupas sampai batanya terlihat, papan kayu, genteng, noda lumut di dasar tembok.
- **Air:** gelombang, pantulan langit dan matahari, warna menurut kedalaman, dan buih tipis di tepi. Permukaan air **beriak lembut** setiap ada yang bergerak di dalamnya: langkah kaki, hewan, musuh, truk, dan benda yang jatuh. Riaknya menyebar, saling bertemu, dan memantul di tepi.
- **Laut:** ombak datang ke pantai, meninggi di air dangkal, pecah, lalu menjilat pasir. Pasir putih halus terangkat saat diinjak dan melayang tipis terbawa angin.
- **Cuaca menyatu dengan dunia:** satu arah angin menggerakkan hujan, salju, asap, api, pohon, dan rumput. Hujan dan salju tertahan atap; di dalam bangunan tetap kering. Salju menumpuk di tempat terbuka, tipis di bawah pohon, lalu mencair bertahap. Tanah menjadi lumpur setelah hujan, dan langkah meninggalkan jejak.
- **Banjir** datang sebagai gelombang dari sungai dan danau, merambat lewat tanah rendah, lalu surut meninggalkan lumpur. **Kebakaran** menjalar petak demi petak mengikuti angin, lebih sulit di tanah basah atau bersalju, dan meninggalkan arang serta abu.
- **Langit:** bulan selalu purnama, awan rendah saat mendung dan badai, bayangan awan yang bergerak di tanah, dan pelangi setelah hujan bila matahari muncul.
- **Animasi mati menurut tubuhnya:** manusia roboh sesuai arah tembakan, hewan berkaki empat tertekuk lalu rebah, burung kehilangan daya angkat dan berputar turun, serangga terbalik dengan kaki melipat, ular dan cacing merosot melingkar, ikan dan hiu terbalik lalu tenggelam, robot dan drone jatuh dengan percikan dan asap. Agen yang gugur juga roboh dulu.
- **Tanda serangan di tanah:** sebelum bantingan, lautan api, cincin api, petir, dan ledakan bos, lingkaran tipis muncul tepat seluas jangkauannya dan mengikuti lereng. Merah atau jingga berarti bahaya musuh, putih kebiruan milik Malaikat Putih, kuning dan merah muda milik tim. Batu ketapel dan peluru ledak juga menandai titik jatuhnya.
- **Gaya serang tiap karakter:** sabetan clurit, tebasan pedang, cakaran tiga garis, gigitan, capit, tusukan, hantaman palu, dan jeritan masing-masing punya bentuk jejak sendiri yang hanya tampil selama ayunan. Cerberus menggigit dengan tiga kepala bergantian. Percikan kecil di titik kena berbeda untuk daging, mesin, dan roh.
- **Peluru musuh berbeda bentuk:** koin Tuyul, palu Nenek Palu, tulang, lendir, cangkang, batu, baut energi, dan bola api berputar serta pecah sesuai bahannya.
- **Efek skill agen:** denyut hijau mengalir dari MEDIKA ke yang disembuhkan, lingkaran merah muda FELOUR, gelombang tanah GAJARA, ring duri SPIKO, bayangan memudar saat tim menghilang, dan perubahan bertahap BUNGLO. Musuh panggilan bos muncul lewat portal di tempat yang sah.
- **Tanda dan zona bos saat online:** semua pemain melihat tanda, lingkaran api, dan kilat putih yang sama. Pemain yang berdiri di dalamnya ikut terluka, bukan hanya tuan rumah.
- **Truk menyeberangi sungai:** truk bisa turun ke sungai dan danau. Makin dalam airnya makin berat dan lambat; di bagian yang dalam baknya sedikit terapung dan terseret arus. Laut yang terlalu dalam tetap tidak bisa dilewati.
- **Arus sungai dan ombak laut:** semua yang berada di air ikut terbawa, yaitu kamu, rekan, musuh, bos, dan hewan. Diam berarti hanyut ke hilir, melawan arus terasa berat, dan searah arus lebih cepat. Makin dalam makin kuat, di tepi hampir tidak terasa. Di laut badan maju mundur bersama ombak dan pelan-pelan terdorong ke pantai. Badan besar lebih sulit hanyut; yang terbang dan hantu tidak terpengaruh. Banjir membuat arus sungai lebih deras.
- **Truk di medan berat:** salju, lumpur, genangan banjir, dan angin dari depan membuat truk lebih lambat dan lebih lama mencapai laju penuh.
- **Ikon menu Informasi:** satu keluarga gambar vektor yang diambil dari bentuk karakter, hewan, musuh, bos, senjata, dan barang di dalam game, dengan warna bingkai menurut kelompoknya. Halaman baru **Karakter Utama (MC)** memperkenalkan kesepuluh MC.
- **Hantu yang kalah** terbungkus api putih-biru lalu memudar menjadi butir cahaya. Banaspati pecah menjadi lidah api.
- **Langit:** awan bergumpal yang terkena cahaya matahari, langit senja kemerahan, kabut tipis di kejauhan, dan barisan gunung bersalju di cakrawala.
- **Api dan ledakan:** lidah api, bola api, asap hitam, serpihan, percikan, dan bara dihitung di kartu grafis. Berlaku untuk kebakaran hutan, tong meledak, granat, lingkaran api, bola api musuh, Banaspati, Iblis Merah, dan Naga Hitam. Api yang terlalu dekat dengan mata dibuat tembus pandang supaya tidak menutup layar.
- **Tembakan:** kilat moncong, asap tipis, selongsong peluru, jejak peluru musuh, dan cipratan darah.
- **Sebelas efek cahaya dan bahan:** (1) batu, kayu, plester, dan daun bertekstur alami; (2) nat batu dan retakan menonjol; (3) tanah sebagian basah dan sebagian kering, cepat basah saat hujan lalu mengering pelan; (4) celah, sudut, dan kolong menggelap; (5) bangunan dan pohon punya bayangan yang memanjang saat sore; (6) daun dan rumput menyala saat matahari ada di belakangnya; (7) genangan, danau, sungai, banjir, dan jalan basah memantulkan bangunan, pohon, serta karakter; (8) tepi tubuh karakter menangkap cahaya, robot dan truk mengilap; (9) kabut tipis hangat di kejauhan; (10) lampu toko, lampu pintu, dan lampu truk benar-benar menyala dan menerangi sekitarnya saat malam; (11) satu warna film (ACES) untuk seluruh gambar. Efek nomor 4 dan pantulan benda pada nomor 7 hanya ada di grafis Tinggi.
- **Jalan dan halaman luar:** batu paving yang sebagian baloknya tertutup lumut hijau, celahnya ditumbuhi rumput, dengan rumpun rumput kecil dan daun gugur.
- **Lantai dalam bangunan** (lantai dasar, lantai atas, dan anak tangga): acian semen abu-abu dengan belang, noda, retak rambut, dan bagian acak yang terkelupas sampai beton kasarnya terlihat.
- **Tornado:** corong dari partikel uap putih kecil yang lembut dan tembus pandang, berputar memilin dari kaki yang sempit ke puncak yang lebar, dengan debu di kakinya serta daun dan ranting yang ikut terbang. Seluruhnya dihitung kartu grafis dan jumlah partikelnya mengikuti kualitas grafis.
- **Hantu agak tembus pandang:** semua musuh Babak 4, ditambah Banaspati Biru, Kuntilanak Merah, dan Prajurit Belanda di Babak 5.
- **Kepala Banaspati dan Banaspati Biru** terbungkus lidah api tiga dimensi (jingga dan biru) yang tetap berbentuk dari depan, samping, dan belakang, dengan percikan bunga api. Banaspati Biru kini juga memakai ponco hitam yang melayang di bawah kepalanya, sama seperti Banaspati.
- **Kebakaran hutan** memercikkan bunga api kecil yang terbang meliuk tinggi dan letupan kayu sesekali. Suaranya mulai pelan dari api yang menyala (tanpa ledakan), lalu gemuruh api dan kretek-kretek bara yang makin jelas saat kamu mendekat.
- **Nomor versi** (sekarang ver A.0.16) tampil sangat kecil di sudut kiri bawah dan selalu terlihat, di menu maupun saat bermain. Saat dibuka, game memeriksa apakah ada berkas yang lebih baru di server, lalu memuat ulang sendiri satu kali bila ada.
- **Efek sinematik** (bisa dimatikan di menu Pengaturan atau panel info): cahaya berpendar, sinar matahari, dan warna sinematik. Blur gerak hanya tipis di tepi layar saat lari, naik truk, terbang, atau terkena ledakan. Musuh dan senjata tetap tajam, dan blur mati saat membidik. Di HP efek ini hanya nyala pada grafis Tinggi. Kalau perangkat tidak kuat, pantulan benda dan celah gelap mati lebih dulu, lalu efek sinematik.
- **Gerak karakter:** langkah kecil yang memantul, badan memendek saat menapak lalu memanjang saat melayang, dan kepala mengangguk pelan. Langkah tetap mengikuti kecepatan asli supaya kaki tidak meluncur. Hewan berkaki empat berjalan, berderap, dan berlari melompat sesuai kecepatannya. Musuh menoleh ke sasarannya, punya ancang-ancang sebelum memukul, dan roboh bertahap saat mati.
- **Ukuran karakter** mengikuti tabel ukuran terbaru. MC punya tinggi berbeda: LYRA dan NOVA paling pendek (sekitar 1,65 m), CIPHER 1,71 m, HANZO 1,80 m, RAIN 1,85 m, BRAWN 2,06 m, dan FROST paling tinggi (2,23 m). Bos kini lebih kecil dari dulu: Gendruwo 8,4 m, Iblis Merah 7,3 m, Oars 5,4 m, Minotaur 4,9 m, Malaikat Putih 4,6 m, Katak Mutasi 4 m, Robot Android 2,9 m, dan Banaspati 1,9 m. Naga Hitam tetap musuh biasa terbesar dan kini lebih besar lagi: tinggi 6,9 m dengan sayap selebar 13 m. Badan tabrak, jangkauan pukul, dan letak nama ikut menyesuaikan.
- **Tampilan agen** mengikuti ciri khas di Buku 9, 10, dan 11: visor oranye HA-YHA, selempang dan pedang merah KAGE, sabuk juara dan kapak ganda AXEL, topi perawat MEDIKA, kacamata taktis VITO, cincin dan sirip SENTRA, lampu segi delapan LUMIO, robot perisai dua roda AUTO, dan BOUNCE sebagai bola sepak. Kemampuan agen tidak berubah.
- **Menu awal dirapikan dan pemilih MC/agen berupa popup kecil:** menu awal kini satu kolom di tengah (tombol Karakter utama, tombol Rekan AI, tingkat kesulitan, mode, kualitas grafis, MULAI). Menekan tombol MC atau Rekan AI membuka popup berukuran tetap (sama untuk semua karakter) berisi daftar nama, pratinjau 3D yang berputar, deskripsi, dan tombol PILIH/LEPAS. Di lobi online, agen dipilih lewat popup yang sama (agen yang dilarang, sudah diambil pemain lain, atau melebihi batas ditampilkan redup).
- **10 pilihan Karakter Utama (MC):** RAIN, HANZO, BRAWN, CIPHER, ORION, FROST, LYRA, VESPER, JADE, dan NOVA. Pilih lewat tombol **Karakter utama (MC)** di menu awal, tombol **Ganti karakter (MC)** di menu Jeda (hanya offline), atau tombol **MC saya** di lobi online. Saat nama dipilih, tampil pratinjau 3D yang berputar; tekan PILIH untuk memakainya. Pilihan tersimpan di perangkat. Sejak ver A.0.04 tiap MC punya kelebihan sendiri (lihat **Kelebihan 10 MC**). Senjata, barang, dan ukuran sasarannya tetap sama. TWIN memakai tampilan yang sama dengan MC-mu, sedangkan TWIN musuh memakai desain lain. Di online, pemain lain terlihat dengan desain pilihannya dan namanya muncul di atas kepala. Tubuh dibuat dari bola (kepala, sendi, tangan), tabung (lengan dan kaki), kotak, dan bentuk 2D yang diberi ketebalan (jaket, poni, tudung). Siku dan lutut menekuk saat berlari, berayun, dan duduk.
- **Angka damage** di menu Info (senjata, musuh, bos) dan tulisan damage merah di layar dibulatkan ke bilangan bulat, tanpa koma. Hitungan aslinya tetap memakai pecahan.
- **Peta HP dan PC sama persis di mode online:** letak tanah, sungai, bangunan, pohon, dan semak kini identik di semua perangkat dalam satu room. Untuk itu kerapatan pohon di PC mengikuti HP saat bermain online.
- **Peta online:** pemain lain ditandai segitiga pink muda di radar dan peta penuh (hanya pemainnya, agen pendampingnya tidak).
- **Menu pilih agen** (offline maupun online): popup dengan gambar 3D agen yang berputar, keterangan, dan ikon peran (🛡 tank, ✚ penyembuh, ⚔ penyerang, ✦ dukungan). Agen yang sedang dilihat berwarna kuning, yang sudah dipilih hijau atau biru. Pembeda hewan dan agen aktif saat kritis dibaca di menu Info; batas pilihan tetap berlaku.
- **Tombol ← Kembali** di menu awal (kesulitan, mode, pilih agen): kembali ke pilihan peran (Karakter Utama / Agen Pendamping / Buka Permainan) supaya bisa memilih ulang.
- **Mulai dari awal / Permainan baru** (tombol kotak merah dan menu Jeda): setelah memilih Ya, halaman dimuat ulang bersih. Posisi, peta, tampilan, sisa HUD online (Ping, nama rekan), dan sambungan room semuanya kembali ke awal.
- **HP mendatar:** tombol POV, Getar, Hemat baterai, Suara, dan Efek suara diperkecil 50%.
- **Dunia online dipakai bersama:** senjata, peluru, perlengkapan, medkit, granat, barang jatuhan musuh, misi, tong merah, hewan jinak, hewan liar, musuh, dan bos sama untuk semua pemain. Apa yang dilihat dan diambil satu pemain juga hilang di layar pemain lain (boleh saling berebut). Host yang mengatur dunianya.
- **Agen dan rekan AI pemain lain terlihat** di layar semua pemain, dengan nama pemilik di atasnya. Di radar dan peta penuh, pemain lain ditandai segitiga pink muda dan agen mereka segitiga kuning muda.
- **Misi online:** satu misi bersama (generator, jimat, tong, hantu/mesin, tower). Progresnya dihitung dari semua pemain dan hadiahnya untuk semua. Misi yang butuh senjata atau perlengkapan tertentu tidak muncul online.
- **Buaya, truk, dan peluru musuh (online):** buaya di rawa terlihat dan bisa dilawan bersama (nyawanya satu untuk semua). Truk yang dikemudikan satu pemain bergerak di layar semua orang, dan pemain lain tidak bisa masuk saat truk sedang dipakai. Peluru, bola api, dan batu dari musuh juga tampil di layar semua pemain (hanya visual; kerusakan tetap dihitung oleh host).
- **Bencana online:** tornado satu dan sama untuk semua pemain (mengejar pemain terdekat), arah banjir sama, kebakaran di titik yang sama. Efeknya dihitung per pemain: yang berlindung di bangunan tidak ikut terhempas.
- **HUD tim online** (nama, darah, jarak, kirim koin, Ping, sinyal) kini sangat kecil, di kanan bawah ikon perlengkapan.

## Daftar Agen AI (lengkap)

Ada 30 agen. Maksimal 3 dipilih per permainan, tiap agen sekali. Agen hewan (MUSTANG, AURIX, BUNGLO, GAJARA, WEBRA, SPIKO, MYKRO) hanya boleh satu, dan tombol kemampuannya dipakai bersama (kiri granat ledak, atau tombol B).

### Aturan umum

- **Darah:** 100% = 100 poin (nyawamu juga 100). Musuh dan bencana menyerang agen juga. Saat bencana dan kamu berlindung di dalam bangunan, semua rekan ikut masuk ke bangunan dan lantai yang sama (lewat pintu dan tangga, bila belum masuk setelah sekitar 3,5 detik mereka langsung dipindahkan ke dekatmu), tidak mengejar musuh keluar, dan tidak terkena angin topan selama di dalam. Setelah terkena serangan, agen kebal 0,5 detik. Agen gugur kembali setelah 40 sampai 60 detik di dekatmu.
- **Kecepatan:** kecepatan jalanmu 4,5 m/s (100%). Sepatu (Shoes) level 1/2/3 menaikkan kecepatan agen x1,1 / x1,25 / x1,5.
- **Jeda serang dan cooldown:** Helm level 1/2/3 mengalikan jeda serang dan cooldown skill dengan 0,9 / 0,75 / 0,5.
- **Damage:** semua damage ke musuh (kamu dan rekan) dikali 1,15 jika AXEL hidup, kecuali ke hantu dikali 0,85. Satuan damage sama dengan senjatamu (zombie Normal berdarah 9, harimau 10, beruang 28).
- **Prioritas diincar:** musuh memilih sasaran berdasarkan jarak dikurangi prioritas (dalam 48 m). Makin besar angkanya makin sering diincar. Kamu sendiri bernilai 3. Angka minus = paling terakhir diincar.
- **Jarak maksimal dari kamu:** tiap agen tidak mau menjauh melebihi batas ini (kolom Jarak Ikut). Sniper (HA-YHA dan SENA) boleh menjauh sampai 4× lebih jauh agar bisa bersembunyi dan membantu dari jauh. Jika terlalu jauh (55 m), agen langsung diteleport ke dekatmu.
- **Peluru:** semua agen berpeluru tidak habis.

### Ringkasan

| Agen | Darah | Gerak (m/s dan %) | Skill | Aktif | Lama skill | Cooldown | Jarak ikut |
|---|---|---|---|---|---|---|---|
| AURIX | 80% | 8 (178%), terbang | Pusaran angin | Manual | 10 s | 120 s | 10 m |
| BUNGLO | 60% | 3,15 (70%) | Berubah jadi kamu | Manual | 12 s | 120 s (berkurang Helm) | 10 m |
| BRUTUS | 350% | 2,08 (46%) | Tidak ada | - | - | - | 16 m |
| SENTRA | 120% | 5,0 (111%) | Anti bencana (damage berkurang 60%, peluang 25% berkurang 80%) | Otomatis | Selama bencana | - | 8 m |
| TWIN | 100% | 5,0 (111%) | Misi dan antar barang (hanya busur dan belati); tiap misi selesai: koin bonus +50% dan peluang 40% senjata mahal | Otomatis | - | - | 26 m |
| HA-YHA | 80% | 4,6 (102%) | Sembunyi di semak | Otomatis | maks 10 s | - | 72 m |
| SENA | 90% | 4,5 (100%) | Sniper energi presisi | Otomatis | - | - | 88 m |
| RUMI | 100% | 4,6 (102%) | Tiga proyektil energi dengan percikan | Otomatis | - | - | 16 m |
| JAGRA | 110% | 4,8 (107%) | Karabin energi otomatis | Otomatis | - | - | 14 m |
| MUSTANG | 100% (tidak bisa mati) | 6,8 (151%) | Slot senjata +5, peluru x4, rekan +20% gerak dan jeda serang −10% | Pasif | Selalu | - | 8 m |
| VITO | 100% | 5,0 (111%) | Koin dan harga jual +50%, jual beli di mana saja | Pasif | Selalu | - | 16 m |
| GAJARA | 150% | 3,15 (70%) | Getaran Tanah; damage hewan ke tim berkurang 40% | Manual + pasif | 8 s (pukulan 2x lebih cepat) | 90 s | 12 m |
| MBAHAKA | 100% | 4,4 (98%) | Batalkan bencana 25% | Otomatis | Tiap bencana | - | 14 m |
| LUMIO | 50% | Mengikuti kamu | Lampu malam, lukai hantu | Otomatis | Malam | - | 3 m (di atasmu) |
| KAGE | 80% | 7,4 (164%) | Tim menghilang, seluruh tim +20% gerak | Otomatis | 5 s | 120 s | 18 m |
| MEDIKA | 60% | 5,0 (111%) | Menyembuhkan 0,5% (bertarung) / 3% rekan, 1,5% kamu (diam) per detik | Otomatis | Selalu | - | 8 m |
| MYKRO | 5 (kelinci), 100% musuh asal, 500% saat boost | 5,5 (122%) | Merasuki musuh | Manual | 11 s (boost), lalu permanen | 100 s | 12 m |
| SPIKO | 120% | 4,5 (100%) | Duri 1,5/dtk, Duri Badai | Manual | 6 s | 120 s | 9 m |
| BRAVO | 150% | 5,0 (111%) | Tidak ada | - | - | - | 14 m |
| AUTO | 150% | 4,6 (102%) | Armor Auto: menyatu denganmu saat nyawamu di bawah 20% | Otomatis | 15 s | 100 s (sejak aktif; berkurang Helm) | 12 m |
| PEBBLE | tidak bisa mati | melayang di atas kepalamu | Berlindung dalam awan, serangan dipantulkan 100% turun ke 0% | Otomatis | 15 s | 90 s (berkurang Helm) | 3 m |
| AXEL | 125% | 4,4 (98%) | Tim +15% (hantu −15%) | Pasif | Selalu | - | 12 m |
| WEBRA | 70% | 6,0 (133%) | Jaring massal | Manual (+ otomatis) | 10 s | 120 s | 10 m |
| BOUNCE | 50% | 6,6 (147%) | Tumpukan damage tiap kill, menghindar 35%, kritis 35% | Pasif | Selalu | - | 14 m |
| CAPING | 70% | 7,0 (156%) | Melempar diri ke musuh; pusaran area saat musuh berkumpul | Otomatis | 20 s | 100 s (berkurang Helm) | 10 m |
| LUNA | 50% | 2,7 (60%) naik berlipat per tumpukan | Terkam musuh yang menyerangmu dan sasaran bertanda lingkaran merah | Otomatis | - | - | 6 m |
| CABBAGE | 40% (raksasa 160%) | 4,0 (90%) | Lontar kobis 3/3 dtk, raksasa 6/1,5 dtk | Otomatis (transformasi saat mati) | 30 s | - | 10 m |

### Detail per agen

#### AURIX (elang emas, hewan)
- **Darah:** 80%. **Gerak:** 8 m/s, terbang (2x saat mengikuti, 2,6x saat mengejar). Saat aman (tidak ada musuh dalam 30 m) ia bertengger di pundak kirimu dengan sayap terlipat. Selebihnya ia terbang melingkar di sekitarmu pada ketinggian berubah-ubah (sekitar 3 sampai 11 m). Saat mengejar musuh ia naik tinggi lalu menukik menyambar. Diincar hanya oleh musuh jarak jauh dan terbang.
- **Serangan otomatis:** cakar, damage 2 sekali serang, jeda 1,5 s (1,33 per detik), jarak 2,6 m. Hanya melawan **hewan**: Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar, Manusia Serigala, dalam 14 m darimu.
- **Skill manual (tombol hewan / B):** Pusaran Angin, 10 detik, cooldown 120 s, radius 13 m. Musuh terdorong keluar (16 m/s). Musuh yang menyentuh pusaran kehilangan **5% dari darah tersisa per detik** (50 darah menjadi 47,5 dalam 1 detik). Kuat melawan musuh berdarah besar dan bos.
- **Kekurangan:** tidak melawan hantu, robot, dan manusia. Rapuh.

#### BUNGLO (bunglon hijau, hewan)
- **Darah:** 60%. **Gerak:** 3,15 m/s (70%). Paling terakhir diincar (prioritas -30).
- **Serangan otomatis:** lidah, damage 2,4 sekali serang (damage pisau), jeda 1,5 s (1,6 per detik), jarak 4,2 m. Musuh darat dalam 14 m.
- **Skill manual:** berubah menjadi kamu selama 12 detik, cooldown 120 s (berkurang oleh Helm: 108 / 90 / 60 s). Bunglon memilih otomatis senjata terbaik dari **semua senjata yang kamu punya** sesuai jarak musuh (jarak dekat memakai senjata dekat), dengan damage x1,2 dan jeda tembak dibagi 1,2 (DPS x1,44). Bunglon memakai pelurumu: tiap tembakan mengurangi cadangan peluru milikmu, dan senjata yang pelurunya habis tidak dipakai (dia pindah ke senjata lain, terakhir pisau). Contoh DPS wujud kamu: AK-47 sekitar 65, LMG M249 sekitar 55, HMG M2 sekitar 88, 50 Cow sekitar 30, AWP 13, pisau 7,7. Memakai semua senjatamu dengan damage, kecepatan, jeda tembak, reload, dan darah 120% (darah 120, gerak 5,4 m/s). Musuh terjauh 95 m. Saat berubah dia paling diincar (prioritas 60) dan bencana juga mengincarnya. Setelah kembali, darah dibagi dua.
- **Kekurangan:** lambat, sangat rapuh dalam wujud bunglon.

#### BRUTUS (raksasa hijau)
- **Lemparan batu:** melempar batu ke musuh darat sejauh 5 sampai 18 m, damage 4, cooldown 15 s.
- **Darah:** 350%. **Gerak:** 2,08 m/s (46%). Prioritas diincar 45 (di atas Bravo).
- **Serangan:** pukulan, damage 2,8 sekali serang, jeda 2,75 s (1,0 per detik), jarak 2,7 m. Musuh darat dalam 32 m.
- **Kekurangan:** lambat, tidak bisa melawan musuh jarak jauh atau terbang. Berfungsi sebagai tameng.

#### SENTRA (robot anti bencana)
- **Darah:** 120%. **Gerak:** 5,0 m/s. Tidak menyerang.
- **Skill otomatis:** perahu saat banjir, pagar anti tornado, shield badai (anti petir), parasut otomatis saat jatuh, mantol saat kebakaran hutan. **Damage semua bencana ke tim berkurang 60%**, dan tiap bencana punya peluang **25%** berkurang **80%** (tim termasuk kamu).
- **Kekurangan:** tidak ikut bertarung.

#### TWIN (kembaranmu)
- **Darah:** 100%. **Gerak:** 5,0 m/s. Prioritas 8.
- **Serangan:** hanya memakai **busur** dan **belati**. Damage 150% dan kecepatan serangan 150% dari pemain (jeda pemain dibagi 1,5). Busur: damage 3,9 (kepala x2,2, peluang kepala 18%), jeda 1,17 s (0,86 per detik), jangkauan 34 m, jarak optimal 8 sampai 34 m (mundur jika musuh lebih dekat dari 8 m). Belati: damage 3,6, jeda 0,3 s (12 per detik), jarak 3 m, dipakai otomatis jika musuh darat sudah menempel. Akurasi busur dasar 80%. TWIN kini juga penyerang, selain mengerjakan misi.
- **Skill otomatis:** mengerjakan misi (berdiam di genset, ambil jimat, tembak tong meledak, ambil dan antar barang senjata atau perlengkapan) dalam 26 m.
- **Bonus misi:** setiap misi selesai selagi TWIN hidup, hadiah koin misi bertambah **50%**, dan ada peluang **40%** mendapat **satu senjata mahal** (level tertinggi Sniper, Shotgun, Assault Rifle, atau Machine Gun yang belum kamu punya), asalkan slot senjata belum penuh.
- **Misi tower:** jika kamu masuk ke dalam tower saat ada misi naik tower dan TWIN hidup, dia ikut menyelesaikan misinya setelah 4 detik, tanpa kamu harus sampai ke atap.
- **Kekurangan:** busur lebih lambat dari sebelumnya, belati hanya berguna saat musuh menempel.

#### HA-YHA (sniper hitam)
- **Darah:** 80%. **Gerak:** 4,6 m/s.
- **Serangan:** 50 Cow, damage 18 (kepala x2,4, peluang kepala 28%), jeda 1,5 s (12 per detik saat menembak), magasin 5, reload 10 s. Rata-rata dengan reload sekitar 5,1 per detik. Jangkauan sampai 100 m. Akurasi dasar 78%.
- **Skill otomatis:** bersembunyi di semak saat ada musuh dalam 45 m. Mencari semak dalam 20 m darinya. Saat bersembunyi tidak terlihat dan menembak dari sana. Menyingkir jika musuh lebih dekat dari 20 m.
- **Isi ulang cerdas:** saat peluru tinggal kurang dari 2, HA-YHA langsung mengisi ulang (10 detik, berkurang Helm), dan ia juga mengisi ulang sambil kabur dari musuh yang mendekat (kurang dari 20 m).
- **Kekurangan:** reload sangat lama (10 detik), lemah jarak dekat, damage turun jika semak tidak ada.

#### SENA (sniper presisi wanita)
- Senjata: senapan energi presisi. Damage 13 per tembakan, jeda 2 detik, akurasi 85%, jangkauan 90 m, jarak ideal 25 sampai 80 m. Tanpa reload.
- Prioritas target: bos yang terlihat, kalau tidak ada maka musuh terkuat (darah terbesar) yang terlihat.
- Tidak menembak musuh yang kurang dari 12 m dan mundur menjauh jika ada musuh kurang dari 25 m. Maju mendekat jika sasaran lebih jauh dari 80 m.
- Berbeda dari HA-YHA: tidak butuh semak dan tidak punya reload panjang, tetapi damage per tembakan lebih kecil dan lebih lambat.
- Darah 90%, gerak 4,5 m/s, jarak ikut 88 m.

#### RUMI (penembak energi wanita berambut panjang)
- Senjata: pelontar energi tiga proyektil. Damage 3 per proyektil (9 jika ketiganya kena), jeda antar rentetan 2,2 detik, akurasi 75%, jangkauan 70 m.
- Percikan energi radius 2 m, damage percikan 40% dari damage langsung (1,2 per proyektil) ke musuh lain di sekitar sasaran.
- Bisa menyerang musuh darat dan terbang. Memilih sasaran yang paling banyak musuh di sekitarnya (radius 2,5 m), dengan sedikit prioritas ke musuh terbang.
- Mundur jika musuh kurang dari 8 m, maju jika lebih jauh dari 45 m.
- Darah 100%, gerak 4,6 m/s, jarak ikut 16 m.

#### JAGRA (ranger tempur)
- Senjata: karabin energi otomatis. Damage 4,5 per tembakan, jeda 0,9 detik, akurasi 80%, jarak ideal 8 sampai 30 m, jangkauan maksimum 38 m.
- Prioritas target: musuh yang paling dekat dengan kamu.
- Mundur jika musuh kurang dari 6 m. Tidak sekuat BRAVO di jarak dekat, tetapi lebih berguna untuk serangan berkelanjutan dari jarak menengah.
- Darah 110%, gerak 4,8 m/s, jarak ikut 14 m.

#### MUSTANG (hewan)
- **Darah:** 100%, tidak bisa mati dan tidak diincar. **Gerak:** 6,8 m/s.
- **Pasif:** slot senjata 10 (biasa 5), batas peluru x4. **Semua rekan AI lain bergerak 20% lebih cepat (hanya gerak) dan jeda antar serangannya 10% lebih singkat** (serangan sekitar 1,11x lebih sering) selama MUSTANG ada. Tidak menyerang dan tidak punya tombol.
- **Saat kamu kalah:** MUSTANG langsung kabur ke tempat paling aman di peta (titik terjauh dari semua musuh), tidak dikejar dan tidak diserang, baik saat biasa maupun saat kabur. Jika kamu memilih LANJUTKAN, kamu muncul di dekat MUSTANG di tempat aman itu.
- **Kekurangan:** tidak bertarung.

#### BRUTUS: bonus kebangkitan
- **Tameng Hidup:** peluru musuh (bukan ledakan) yang masuk ke area badan BRUTUS (diperluas 20%) terserap tanpa damage, jadi tim di belakangnya terlindung. Satu-satunya agen yang menyerap tembakan.
- Tiap kali BRUTUS gugur lalu kembali, damage pukulan dan lemparan batunya naik 1, tetapi darahnya turun 5% dari darah sebelumnya (berlipat).

#### FELOUR dan sistem terbang
- **FELOUR** (🛡️, darah 75%): sepasang sayap pink muda berbulu. Tenang: menyatu menutup di punggung karakter utama. Saat perang: terbang mengitari dan menyerang (damage 4, jeda 2 detik). Darah karakter utama <50%: lingkaran penyembuh 8 detik (5/detik untuk karakter utama dan tim dalam 12 m, 2/detik untuk musuh sekitar; cooldown 90 detik; manual dengan tombol B saat kamu memainkannya). Darah <15%: menyatu ke punggung dan membawa karakter utama terbang kabur 10 detik (jika kamu yang memainkan FELOUR: terbang menjemput dulu, lalu kamu mengarahkan terbangnya 10 detik). Dengan FELOUR hidup di tim, karakter utama bisa terbang sendiri (klik ganda lompat).
- **Kontrol terbang** (AURIX, FELOUR, karakter utama berFELOUR): klik ganda tombol lompat untuk terbang atau hinggap/lepas landas. Saat terbang, klik ganda lagi: terbang otomatis ke tempat mendarat terdekat, tombol berubah ⬇; tekan ⬇ sekali untuk langsung mendarat di bawah (di atas 8 m ada luka jatuh).
- Yang terbang hanya bisa diserang musuh terbang atau musuh berserangan jarak jauh.
- Saat kamu memainkan LUNA, AURIX, atau FELOUR dan dekat karakter utama, tombol lompat jadi ⬆ (menyatu: LUNA di pundak kanan, AURIX di pundak kiri, FELOUR di punggung); lepas dengan klik ganda (AURIX/FELOUR langsung terbang, LUNA turun ke tanah).

#### Warna peran di pemilihan agen
- Hijau: penyembuh (MEDIKA, MYRIL, FELOUR). Biru: penahan (BRUTUS, AXEL, GAJARA, BRAVO, MR-WO, CABBAGE). Merah: penyerang (HA-YHA, SENA, JAGRA, RUMI, BOUNCE, AURIX, KAGE, SPIKO, MYKRO, BUNGLO). Oranye: pendukung (SENTRA, MBAHAKA, MUSTANG, VITO, AUTO, PEBBLE, LUMIO, CAPING, LUNA, TWIN, WEBRA). BUNGLO dan WEBRA kini ikut dipertimbangkan saat rekan AI diisi otomatis menurut peran; TWIN dan MYKRO tidak diisi otomatis.

#### Tombol Buka Permainan
- Tombol **📂 Buka Permainan** ada di paling bawah pop-up pilihan peran, pop-up "Kamu kalah", pop-up kemenangan, serta pop-up "Karakter utama tumbang" dan pemilihan formasi agen. Tombol ini membuka daftar slot simpanan; pilih **Buka** pada slot yang diinginkan (🗑 menghapus slot).

#### Agen yang tidak bisa dimainkan (khusus agen AI)
- Saat kamu bermain sebagai agen (pendamping), amunisi, senjata, dan granat tidak muncul dan tidak bisa diambil, karena peluru agen tak terbatas. Dari item di lapangan dan jatuhan musuh, agen hanya bisa mengambil medkit (untuk dirinya sendiri) dan perlengkapan bersama (helm, vest, sepatu, kacamata). Item misi tetap bisa diambil.
- Agen tanpa serangan dasar tidak bisa dipilih sebagai agenmu di pemilihan peran: **PEBBLE, MUSTANG, SENTRA, WEBRA, LUMIO, dan AUTO**. Di menu mereka bertanda 🤖. Mereka tetap bisa menjadi rekan AI dan terikat ke karakter utama.
- **BUNGLO** justru bisa kamu pilih. Skill (tombol B, cooldown 120 detik) dijalankan manual: selama 12 detik kamu berubah menjadi karakter utama dengan senjata MC (statistik 120%, peluru tak terbatas, nyawa +40), tombol 🔁 mengganti senjata MC. Setelah itu kembali menjadi bunglon (serangan lidah, damage 2,4 tiap 1,5 detik), yang bisa kamu pakai untuk bersembunyi.

#### TWIN sebagai agen yang kamu mainkan
- TWIN yang kamu mainkan ikut mengerjakan misi: berdiri dekat generator, mengambil jimat, naik ke atap tower, dan mengantar item misi. Hadiah misi dibagi dua dengan karakter utama (koin dan skor), ditambah bonus misi TWIN.

#### Truk
- Tombol lompat berubah menjadi tombol naik (⬆) saat dekat truk dan turun (⬇) saat di dalam. Di dalam truk senjata tidak bisa dipakai; serangan hanya lewat tabrakan truk.

#### Agen pertahanan 🛡️
- AUTO, PEBBLE, dan FELOUR bertanda 🛡️ di menu informasi dan pemilihan tim. Skill mereka aktif saat karakter utama lemah, sehingga tim hanya boleh berisi **satu** agen pertahanan, sama seperti aturan rekan hewan.

#### VITO (berjas hitam)
- **Darah:** 100%. **Gerak:** 5,0 m/s.
- **Serangan:** pistol Colt M1911 (pistol khusus VITO), damage 4 (kepala x2, peluang 12%), jeda 4 s (1,0 per detik di akurasi penuh), magasin 12, reload 1,96 s. Jarak optimal 7 sampai 16 m, jangkauan 34 m. Akurasi dasar 78%.
- **Belati:** saat musuh terlalu dekat (di bawah sekitar 3 m) VITO berhenti mundur dan menusuk dengan belati, damage 8, cooldown 60 s. Selama belati dalam cooldown dia mundur sambil menembak seperti biasa.
- **Pasif:** selama hidup, koin dari musuh dan misi serta harga jual barang naik 50%. **Bisa jual beli di mana saja** (tombol 🛒 atau T) tanpa pergi ke toko.
- **Kekurangan:** damage kecil dan tembakan lambat (tiap 4 s).

#### GAJARA (gajah, hewan)
- **Darah:** 150%. **Gerak:** 3,15 m/s (70%). Prioritas diincar 45 (setara BRUTUS). Sekarang **agen hewan**: memakai slot hewan (hanya satu hewan) dan tombol kemampuan bersama.
- **Serangan otomatis:** pukulan belalai/tubrukan, jeda 3 s, jarak 2,9 m. **Ke hewan** (Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar): damage 7,5 per serangan (2,5 per detik). **Ke musuh lain:** damage 2,4 per serangan (0,8 per detik). Musuh darat dan musuh terbang yang rendah (kurang dari 5 m di atasnya) dalam 26 m.
- **Skill manual (Getaran Tanah):** tombol bulat di kiri granat ledak. Radius 16 m dari GAJARA: **10 damage ke semua musuh darat** dan **5 (kejutan) ke musuh udara**. Setelah itu selama **8 detik** jeda pukulan menjadi **1,5 s** (2x lebih cepat: hewan 7,5 per 1,5 s = 5 per detik, lainnya 2,4 per 1,5 s = 1,6 per detik). **Cooldown 90 s** (berkurang oleh Helm).
- **Pasif:** damage dari **musuh hewan** ke seluruh tim hanya **25%** (berkurang 75%), baik saat biasa maupun saat skill aktif.
- **Pasif tornado:** saat ada tornado, semua rekan otomatis merapat ke kamu (termasuk GAJARA), dan kamu tidak bisa diterbangkan angin karena GAJARA terlalu berat, jadi tidak terlempar dan jatuh sampai mati. Tornado tetap melukai jika kamu berada tepat di pusatnya.
- **Kekurangan:** lambat, pukulan jarang di luar skill, tidak bisa memukul musuh terbang yang tinggi (5 m atau lebih), memakai slot hewan.

#### MBAHAKA (orang tua berbaju batik)
- **Darah:** 100%. **Gerak:** 4,4 m/s.
- **Serangan otomatis:** air suci, damage 2 sekali serang, jeda 1,2 s (1,7 per detik), jarak optimal 6 sampai 14 m, jangkauan 20 m, menembus tembok. Bonus: bos hantu (Gendruwo) x1,5 = 3 (2,5 per detik); **Banaspati x3 = 6** (api padam oleh air suci, 5 per detik). Hanya **hantu**: Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati (bos, x2 x1,5 = 3 per tembakan), dan Gendruwo.
- **Pasif bencana:** tiap bencana (tornado, kebakaran hutan, banjir, badai, badai salju abadi) punya peluang 25% dibatalkan tepat saat peringatan habis. Jika tetap terjadi, damage bencana ke tim berkurang 35% (bertumpuk dengan SENTRA: tersisa sekitar 20%, atau 13% pada peluang 25% SENTRA).
- **Kekurangan:** tidak melawan musuh selain hantu.

#### LUMIO (robot lampu)
- **Darah:** 50%, hanya terluka serangan udara (tembakan Drone dan musuh terbang, cakaran Elang, sentuhan Bayangan Putih, tembakan Banaspati). **Gerak:** selalu melayang di atasmu, tidak bisa diincar musuh darat.
- **Pasif malam:** lampu menyala (tanpa cooldown) saat gelap. Hantu dalam 18 m (Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati) kehilangan **4% dari darah tersisa per detik**.
- **Serangan otomatis:** laser, jeda 1,4 s, jangkauan 32 m. Siang damage 1,4 (1 per detik), malam damage 2,8 (2 per detik). Hanya musuh terbang.
- **Kekurangan:** siang hari lampu mati, tidak bisa menyerang musuh darat.

#### KAGE (berpakaian merah)
- **Lemparan shuriken:** melempar shuriken ke musuh penembak sejauh 3 sampai 18 m, damage 6, cooldown 30 s.
- **Darah:** 80%. **Gerak:** 7,4 m/s (tercepat).
- **Serangan:** pedang, damage 4,5, jeda 0,65 s (6,9 per detik), jarak 1,9 m. Musuh darat yang tidak menembak (jarak jauh dilewati), dalam 26 m.
- **Skill otomatis:** tim menghilang 5 detik (musuh kehilangan sasaran), aktif saat ada musuh waspada dalam 22 m (jarak jauh) atau 9 m (jarak dekat). Seluruh tim (termasuk kamu) bergerak 20% lebih cepat selama menghilang. Cooldown 120 s.
- **Kekurangan:** tidak melawan penembak jauh atau musuh terbang. Rapuh.

#### MEDIKA (perawat)
- **Lemparan suntikan:** melempar suntikan ke musuh darat sejauh 5 sampai 16 m, damage 3,2, cooldown 25 s.
- **Darah:** 60%. **Gerak:** 5,0 m/s. Prioritas diincar 12.
- **Serangan:** pisau bedah, damage 3,2, jeda 0,8 s (4 per detik), jarak 1,9 m. Musuh darat dalam 14 m.
- **Pasif:** menyembuhkan kamu dan tim **0,5% per detik** terus-menerus, termasuk saat bertarung. Jika kamu diam (tidak bergerak, tidak menembak, tidak reload, tidak terkena serangan 2,5 detik) menjadi **3% per detik** untuk rekan dan **1,5% per detik** untuk kamu (dari darah maksimal masing-masing).
- **Kekurangan:** rapuh, hanya jarak dekat.

#### MYKRO (kelinci berjamur, hewan)
- **Wujud kelinci:** darah 5 (satu serangan mati), gerak 5,5 m/s. **Tidak diincar musuh** dan **tidak bisa menyerang**.
- **Skill manual:** merasuki musuh terkuat (darah tertinggi) yang bukan bos, bukan musuh terbang, dan bukan hantu, dalam 30 m darimu. **Selain musuh, dia juga bisa merasuki hewan liar**: buaya danau, rusa, dan kelinci (yang paling kuat dipilih; rusa dan kelinci lemah, jadi hanya terpilih bila tidak ada musuh atau hewan yang lebih kuat). Musuh atau hewan itu hilang dari dunia dan menjadi temanmu dengan jamur di kepala. Cooldown 100 s.
  - **11 detik pertama (boost):** darah **500%** dan damage **250%** dari musuh yang dirasuki. Kecepatan gerak dan jeda serang tetap. Prioritas diincar 40 (salah satu sasaran utama musuh).
  - **Setelah itu:** darah dan damage kembali **100%** musuh aslinya (sisa darah dihitung proporsional), lemah, prioritas diincar -30 (sasaran paling akhir).
  - **Damage:** jarak dekat = damage gigit musuh per serangan (jeda 1,1 s). Contoh zombie 8 (20 saat boost), harimau 16 (40). Jarak jauh = damage tembak musuh dengan jeda aslinya.
  - **Gerak:** kecepatan musuh itu, minimal 4,4 m/s.
  - **Boost lagi:** jika cooldown selesai saat dia masih merasuki musuh (belum mati), tekan tombol: jika ada musuh lain yang lebih kuat dalam 30 m, dia pindah merasuki yang lebih kuat. Jika tidak ada yang lebih kuat atau tidak ada yang bisa dirasuki, wujud saat ini kembali ke boost 11 detik (darah penuh 500%).
  - **Yang bisa dirasuki:** hanya musuh biasa. Raksasa dan Gendruwo hanya muncul sebagai bos, jadi tidak bisa. Yang terkuat: Beruang (28), Mecha Robot (24), Manusia Serigala (14), Singa (12), Harimau (10).
  - **Jika gugur:** 40 sampai 60 detik kemudian kembali menjadi kelinci.
- **Kekurangan:** hanya satu hewan, tidak bisa merasuki bos, tidak ada musuh atau hewan liar dekat = skill gagal (cooldown tidak terpakai). Setelah boost darahnya kecil mengikuti musuh asalnya (zombie hanya 9).

#### SPIKO (landak)
- **Darah:** 120%. **Gerak:** 4,5 m/s. Prioritas 5.
- **Serangan otomatis:** duri, damage 1,5 per detik (tiap 1 detik), jangkauan 20 m, jarak optimal 5 sampai 14 m. Semua musuh, darat dan terbang, harus terlihat.
- **Skill manual:** Duri Badai 6 detik, cooldown 120 s. Semua musuh dalam radius 20 m darinya terkena damage per detik yang makin tinggi jika makin dekat: 5 per detik di dekatnya, turun merata sampai 2 per detik di jarak 20 m (total 30 sampai 12 per musuh dalam 6 s), serentak.
- **Kekurangan:** damage duri kecil, tidak sekuat serangan massal tanpa skill.

#### BRAVO (tentara)
- **Darah:** 150%. **Gerak:** 5,0 m/s. Prioritas diincar 30 (paling diincar setelah BRUTUS).
- **Serangan:** shotgun, 8 peluru x 1,65 (sekitar 10 per tembakan pada akurasi 70%, maksimal 13), jeda 1,05 s (sekitar 9,4 per detik), magasin 6, reload 2,4 s (rata-rata dengan reload sekitar 6,8 per detik). Efektif penuh di jarak sampai 11 m, turun sampai 20% di 23 m, jangkauan 19 m. Pentungan jarak dekat: damage 3,6, jeda 0,65 s (5,5 per detik), jarak 2,8 m.
- **Perilaku:** mundur jika musuh kurang dari 4 m, maju jika lebih dari 10 m.
- **Kekurangan:** lemah di jarak jauh, reload lama.

#### AUTO (robot humanoid)
- **Darah:** 150%. **Gerak:** 4,6 m/s.
- **Serangan:** jarak pendek, damage 5 tiap 3 detik, hanya musuh darat.
- **Skill otomatis (armor):** saat nyawamu di bawah 20%, Auto menyatu denganmu selama 15 detik. Serangan musuh melukai darah Auto, bukan darahmu. Rompi, Helm, dan Sepatu tetap berlaku. Kamu pulih 1 HP per detik (hanya kamu, Auto tidak ikut pulih), damage seranganmu +50%, kecepatan 75% dan tidak bisa lari. Cooldown 100 detik dihitung sejak armor aktif (berkurang Helm).
- **Jika gugur di dalam armor:** armor lepas, Auto kembali 40 sampai 60 detik kemudian, dan tidak bisa menjadi armor sampai cooldown selesai.
- **Kekurangan:** serangannya lemah, tameng habis oleh bos, kamu tetap rawan setelah armor berakhir.

#### PEBBLE (awan abu-abu)
- **Darah:** tidak bisa mati, tidak diincar musuh. Melayang tepat di atas kepalamu.
- **Skill otomatis:** saat nyawamu di bawah 20%, awan membesar dan kamu serta rekan dalam 12 m berlindung di dalamnya 15 detik. Semua serangan musuh tidak melukai. Detik 1 serangan dipantulkan 100% ke penyerangnya, turun bertahap sampai 0% di detik 10; detik 10 sampai 15 hanya melindungi tanpa pantulan. Cooldown 90 detik (berkurang Helm).
- **Batasan di dalam awan:** tidak bisa bergerak atau menyerang (kamu dan tim), tidak ada penyembuhan (meditasi, MEDIKA, Auto) selain Medkit untukmu. Damage bencana tetap 66,6%. Rekan di luar 12 m tidak terlindungi.
- **Kekurangan:** hanya berguna jika kamu punya Medkit atau penyembuh, pantulan hanya kuat di awal (detik 1 sampai 5), setelah itu mengecil.

#### AXEL (pegulat)
- **Lemparan kapak:** melempar kapak ke musuh darat sejauh 5 sampai 14 m, damage 6 (lebih kecil dari kapak biasa 9), cooldown 40 s.
- **Darah:** 125% hanya untuk dirinya sendiri (tidak menambah darah karakter utama dan rekan lain). **Gerak:** 4,4 m/s. Prioritas diincar 18.
- **Serangan:** kapak, damage 9, jeda 1,5 s (6 per detik), jarak 2,2 m. Musuh darat dalam 28 m.
- **Pasif:** semua damage ke musuh (kamu dan rekan) x1,15, tetapi ke hantu (Kuntilanak, Pocong, Tuyul, Bayangan Putih, Banaspati) x0,85. Damage yang diterima tim dikali 0,9 (berkurang 10%).
- **Kekurangan:** serangan lambat, tidak bisa menyerang musuh terbang.

**Adegan kematian bos (gelombang 5, 10, sampai 50):** begitu darah bos terakhir di gelombang itu habis, permainan masuk slow motion sekitar 10 detik dengan kecepatan 25% (ada tombol **LANJUT** di bawah layar untuk melewatinya). Bos yang berdarah menyemburkan darah dari luka, yang bertubuh mesin atau energi menyemburkan percikan api dan asap yang makin lama makin padam. Bos goyah, lalu jatuh tersungkur dan menghantam tanah dengan guncangan layar (bos terbang jatuh menukik ke tanah). Pasukan gelombang itu ikut mati perlahan satu per satu: sebagian roboh, sebagian terbakar dan menyusut seperti hantu. Musuh gelombang berikutnya yang sudah muncul lebih awal tidak ikut mati. Menjelang akhir slow motion muncul tulisan **BOS (nama) TELAH TUMBANG** selama 2 detik dengan latar masih slow motion. Lalu muncul pilihan rekan AI: tambah 1 rekan gratis pada bos gelombang 10, 20, 30, 40, atau ganti formasi dengan biaya (50 koin x gelombang per rekan baru). Pada bos gelombang 50, setelah tulisan itu muncul ucapan selamat dulu (lihat bagian Tamat).

**Animasi serangan fisik rekan AI:** agen yang menyerang dengan senjata dekat atau tubuhnya kini bergerak saat menyerang. AXEL dan BRAVO menebas dari atas, BRUTUS menghantam dengan dua tangan, KAGE menebas menyamping, MEDIKA, VITO, TWIN, dan BUNGLO (wujud kamu) menusuk, AUTO meninju, GAJARA membanting, AURIX menukik, dan BUNGLO biasa menerjang. Badan agen maju ke arah musuh saat mengenai, lalu kembali ke tempatnya. LUNA melompat menerkam dan CAPING terbang menyambar, lalu keduanya kembali ke posisi awal. Gerakan yang sama muncul saat kamu memainkan agen itu.

#### CAPING (topi caping merah terbang)
- **Darah:** 70%. **Gerak:** 7,0 m/s. Terbang di dekatmu dan tidak bisa dipukul musuh darat jarak dekat.
- **Serangan:** melempar diri dengan cepat ke musuh dalam jarak dekat–menengah (sampai 14 m), damage 6, jeda 3 detik, lalu terbang kembali.
- **Skill otomatis:** jika 3 musuh atau lebih berkumpul dalam 5 m, CAPING berputar di atas mereka selama **20 detik** (radius 6,5 m, area mengikuti kerumunan). Damage per detik dimulai dari 5% darah musuh yang tersisa di detik pertama, lalu turun merata sampai 0% di detik terakhir. Cooldown 100 s (berkurang Helm).

#### LUNA (kucing hitam)
- **Tanda Pemburu (pasif):** selama LUNA hidup di tim, musuh yang ditandai (sasaran karakter utama, atau yang baru menyerang karakter utama) menerima +25% damage dari semua sumber. Tidak ada agen lain yang memberi pengali damage ke sasaran.
- **Darah:** 50%. **Gerak awal:** 2,7 m/s (60% gerak pemain). Diincar musuh paling akhir.
- **Serangan:** menyerang musuh yang menyerangmu dan sasaran yang kamu tandai dengan lingkaran merah (dalam 22 m darimu): mengejar, menerkam, lalu kembali. Damage 3, jeda 3 detik.
- **Tumpukan:** tiap serangan yang kena menambah damage 5% dan kecepatan gerak 3% secara eksponensial (berlipat, maks 50 tumpukan). Jika LUNA gugur, tumpukan berkurang 20.
- **Saat aman:** LUNA naik dan duduk di pundak kananmu (terlihat di POV Tubuh), lalu turun begitu ada musuh. Tingginya sekitar 0,7 m.

#### CABBAGE (kubis, penahan)
- **Wujud kecil:** kubis sebesar kelinci, hijau muda memutih ke atas, berkaki sepasang, pelontar kobis kecil di atasnya. Menyerang musuh dan hewan di darat maupun udara sejauh **20 m**, damage **3 tiap 3 dtk**. Darah **40** (40%). Gerak 4,0 m/s. Prioritas diincar 24.
- **Berubah saat mati:** begitu darah kecil habis ia tidak gugur, melainkan langsung menjadi **kobis raksasa** (sekitar 6 kali ukuran, sebesar beruang) selama **30 detik**: berkaki sepasang, lengan berotot kiri dan kanan yang bergantian melempar kobis besar sejauh **38 m** (darat dan udara), damage **6 tiap 1,5 dtk**, darah **160**, prioritas diincar 50.
- **Kembali kecil:** jika 30 detik berakhir sementara darah raksasa masih ada, CABBAGE langsung menjadi kobis kecil lagi tanpa jeda 40 sampai 60 detik (darah kecil penuh sesuai darah dasarnya).
- **Gugur sungguhan:** hanya terjadi saat darah raksasa habis; ia kembali sebagai kobis kecil setelah 40 sampai 60 detik.
- **Darah dasar menurun:** tiap kali kobis kecil mati, darah dasarnya turun **10%** dari sebelumnya (40, 36, 32,4, … sampai paling rendah 4). Makin sering mati, makin sedikit lawan yang perlu dilewati sebelum ia berubah menjadi raksasa.
- **Kamu memainkannya:** tembak untuk melempar kobis (jangkauan dan damage mengikuti wujudnya). Saat darahmu habis kamu berubah menjadi raksasa 30 detik dengan darah penuh; setelah waktunya habis kamu langsung kembali kecil dengan darah penuh; hanya jika darah raksasa habis berlaku aturan tumbang agen seperti biasa.
- Tidak memakai tombol kemampuan, tidak termasuk agen hewan (boleh bersama agen hewan lain).

#### WEBRA (laba-laba, hewan)
- **Jatuhkan Terbang:** jaring tunggalnya juga mengincar musuh terbang (bukan hantu) dengan jangkauan 24 m untuk musuh darat dan 36 m untuk musuh terbang; yang terjaring jatuh ke tanah, terluka akibat jatuh dari ketinggian (bukan dari jaring), dan tidak bisa terbang 8 detik (bos 3 detik). Jaring massal tetap hanya untuk musuh darat.
- **Darah:** 70%. **Gerak:** 6,0 m/s. Prioritas -10.
- **Otomatis:** menembak jaring ke satu musuh darat dalam 24 m tiap 4 s, musuh terjerat dan diam 3 detik. Tidak ada damage. Menjaga jarak minimal 7 m.
- **Skill manual:** jaring radius 20 m darimu, semua musuh darat terjerat **8 detik** (bos darat hanya **3 detik**), cooldown 120 s. Musuh terjerat tetap bisa dilukai oleh seranganmu.
- **Kekurangan:** tidak berdamage, musuh terbang dan hantu tidak terjerat.

#### BOUNCE (bola hitam putih)
- **Inisiatif berburu:** di awal permainan, saat tidak ada musuh dalam 45 m dan tumpukannya masih di bawah 8, BOUNCE AI memburu hewan jinak (rusa, kelinci, bebek) agar cepat menumpuk damage. Tumpukan bertambah tiap membunuh siapa pun, termasuk hewan.
- **Darah:** 50%. **Gerak:** 6,6 m/s (sedikit di bawah Kage).
- **Serangan:** menembakkan dirinya seperti bola ke musuh sampai 13 m (jarak menengah), damage awal 1,7 per detik. Tiap membunuh musuh (last hit milik Bounce sendiri) damage naik 10% berlipat, sampai 20 tumpukan (1,7 jadi sekitar 11,4; dengan kritis rata-rata 15,4 per detik).
- **Pasif:** menghindar 35% (tidak berlaku untuk serangan area dan bencana), kritis 35% (menyerang 2 kali sekaligus).
- **Jika gugur:** tumpukan berkurang 10, kembali 40 sampai 60 detik kemudian.
- **Kekurangan:** darah kecil, jarak menengah saja, mudah mati oleh serangan area dan bos.

### Efek lain yang perlu diketahui

- **Badai salju abadi (20 sampai 35 detik):** gerak dan kecepatan serang kamu, semua agen, dan semua musuh turun 50%; di luar bangunan kamu juga kehilangan 3 nyawa per detik (cooldown skill agen tidak ikut melambat). SENTRA tidak memberi perlindungan karena badai ini tidak memiliki damage.
- **Tuyul:** ada di musuh malam dan boleh dijaring WEBRA. Prioritaskan membunuhnya agar koin tidak berkurang.
- **Ular memanjat pohon:** GAJARA dan AURIX dapat melukainya saat ia memanjat atau turun.

### Catatan perbandingan cepat

- **Penjaga tim:** BRUTUS, GAJARA, BRAVO (diincar duluan). Agen yang paling aman: BUNGLO biasa, MYKRO kelinci, WEBRA.
- **Tertinggi damage per detik:** KAGE 6,9, AXEL 6,0, BRAVO 5,5 sampai 9,4, HA-YHA 5,1 sampai 12, tetapi tiap agen punya syarat musuh (lihat Bisa menyerang).
- **Khusus hantu:** MBAHAKA dan LUMIO. **Khusus hewan:** AURIX dan GAJARA. **Khusus musuh terbang:** LUMIO.

## Daftar Musuh (lengkap, per babak dan level)

Semua angka untuk kesulitan **Normal**. Mudah: jumlah x0,75, darah x0,7, damage x0,7. Susah: jumlah x1,3, darah x1,5, damage x1,3.

**Sistem level.** Tiap babak punya **7 tingkat level** (termasuk bos). Dua level terendah muncul di awal babak, lalu musuh yang levelnya satu tingkat lebih tinggi masuk kira-kira tiap 2 gelombang. Level yang sudah terlalu rendah makin jarang. Tiap naik satu level, darah dasar x1,155 dan damage dasar x1,125.

**Kemampuan menurut level** (berlaku untuk semua musuh biasa):

- **Lv.7 ke atas, mengamuk:** saat darah tinggal 40%, musuh berasap merah, lari 22% lebih cepat, menyerang 22% lebih sering, damage +10%.
- **Lv.9 ke atas, menghindar:** melompat ke samping saat kamu membidiknya. Tunggu ia mendarat, atau tembak dari sisi lain.
- **Lv.11 ke atas, kulit baja:** tembakan ke badan berkurang 15%. Kepala tetap titik lemahnya.

**Musuh naik level.** Mulai gelombang ke-5 dalam babak, sebagian musuh muncul +1 atau +2 level di atas level dasarnya (paling sering di gelombang ke-9 dan ke-10). Tiap tambahan level: darah x1,2, damage x1,12, badan +4%, koin +15%. Darah dan damage semua musuh juga naik sedikit tiap gelombang.

**Bos** punya darah puluhan kali musuh biasa. Darahnya bertambah bila rekan AI lebih dari 3.

### Babak 1: Wabah Zombie (gelombang 1 sampai 10)

| Level | Musuh | Wujud | Darah | Kecepatan | Serangan | Koin |
|---|---|---|---|---|---|---|
| 3 | Zombie Kelinci | Rusuk terbuka, telinga sobek; kecil dan sangat cepat | 5 | 6 m/s | Pukul/gigit 4, terkam 7 | 6 |
| 3 | Zombie Tikus | Mata putih, tulang rusuk terbuka, ekor panjang bersegmen | 4,4 | 5,6 m/s | Pukul/gigit 4, terkam 7 | 6 |
| 4 | Zombie Buncit | Perut membesar dengan rompi robek; lambat, darah tebal | 17,6 | 1,5 m/s | Pukul/gigit 8 | 7 |
| 4 | Zombie Separuh | Tubuh atas yang merayap dengan lengan; tulang belakang dan pelvis terbuka | 8,6 | 2,9 m/s | Pukul/gigit 7 | 7 |
| 5 | Zombie Laki-laki | Siluet humanoid standar dengan baju dan celana compang-camping | 12,8 | 2,2 m/s | Pukul/gigit 8 | 8 |
| 5 | Zombie Perempuan | Rambut panjang gumpalan besar, baju merah dan rok robek; paling lincah | 10,8 | 3,3 m/s | Pukul/gigit 7 | 8 |
| 5 | Zombie Rusa | Tanduk bercabang dan rongga rusuk; menyeruduk cepat | 12,2 | 5,3 m/s | Pukul/gigit 7, terkam 11 | 8 |
| 6 | Zombie Palu | Rompi terbuka, otot terlihat, membawa palu godam besar di tangan kanan | 19,8 | 2,3 m/s | Pukul/gigit 14 | 9 |
| 6 | Zombie Buaya | Tubuh rendah bersisik dengan rusuk terbuka; rahang panjang | 21,2 | 3,5 m/s | Pukul/gigit 11, terkam 17 | 9 |
| 7 | Zombie Kuat | Massa otot dada, bahu, dan lengan sangat besar; melempar batu | 33,6 | 2,3 m/s | Pukul 20, lempar batu 13 | 10 |
| 7 | Zombie Gajah | Skala besar dengan gading, belalai bersegmen, dan rusuk terbuka | 49,2 | 2,5 m/s | Pukul/gigit 19, terkam 29 | 10 |
| **8** | **ZOMBIE CERBERUS** (bos gel. 5) | Anjing zombie berkepala tiga. Menerkam dan menggigit dengan tiga kepala; memanggil 3 zombie tiap 14 detik | **310** | | lihat keterangan | 150 |
| **9** | **ZOMBIE OARS** (bos gel. 10) | Raksasa merah berotot. Membanting tanah (radius 14 m), melempar batu besar; memanggil 3 zombie tiap 14 detik | **570** | | lihat keterangan | 200 |

| Gel. | Level yang muncul | Jumlah (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|
| 1 | 3, 4 | 12 / 16 / 21 | Zombie Kelinci, Zombie Tikus, Zombie Buncit, Zombie Separuh | - |
| 2 | 3, 4 | 15 / 20 / 26 | Zombie Kelinci, Zombie Tikus, Zombie Buncit, Zombie Separuh | - |
| 3 | 3, 4, 5 | 18 / 24 / 31 | Zombie Kelinci, Zombie Tikus, Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa | - |
| 4 | 3, 4, 5 | 18 / 24 / 31 | Zombie Kelinci, Zombie Tikus, Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa | - |
| 5 | 3, 4, 5, 6 | 21 / 28 / 36 | Zombie Kelinci, Zombie Tikus, Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa, Zombie Palu, Zombie Buaya | Zombie Cerberus Lv.8 |
| 6 | 3, 4, 5, 6 | 24 / 32 / 42 | Zombie Kelinci, Zombie Tikus, Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa, Zombie Palu, Zombie Buaya | - |
| 7 | 4, 5, 6, 7 | 27 / 36 / 47 | Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa, Zombie Palu, Zombie Buaya, Zombie Kuat, Zombie Gajah | - |
| 8 | 4, 5, 6, 7 | 30 / 40 / 52 | Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa, Zombie Palu, Zombie Buaya, Zombie Kuat, Zombie Gajah | - |
| 9 | 4, 5, 6, 7 | 33 / 44 / 57 | Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa, Zombie Palu, Zombie Buaya, Zombie Kuat, Zombie Gajah | - |
| 10 | 3, 4, 5, 6, 7 | 36 / 48 / 62 | Zombie Kelinci, Zombie Tikus, Zombie Buncit, Zombie Separuh, Zombie Laki-laki, Zombie Perempuan, Zombie Rusa, Zombie Palu, Zombie Buaya, Zombie Kuat, Zombie Gajah | Zombie Oars Lv.9 |

### Babak 2: Hutan Mutasi (gelombang 11 sampai 20)

| Level | Musuh | Wujud | Darah | Kecepatan | Serangan | Koin |
|---|---|---|---|---|---|---|
| 4 | Kecoak Mutasi | Cangkang kubah berlapis cokelat, antena panjang, enam kaki berduri | 8,6 | 5,6 m/s | Pukul/gigit 6, terkam 9 | 7 |
| 4 | Kelabang Mutasi | Tubuh bersegmen panjang dengan kaki berulang dan rahang berbisa | 12,2 | 4,2 m/s | Pukul/gigit 7 | 7 |
| 5 | Hyena Mutasi | Pola bintik normal dengan sepasang tungkai depan tambahan | 13,6 | 6,3 m/s | Pukul/gigit 9, terkam 13 | 8 |
| 5 | Ular Mutasi | Tubuh bersegmen melengkung dengan duri kecil di punggung | 12,2 | 4,7 m/s | Pukul/gigit 9, terkam 13 | 8 |
| 6 | Laki-laki Mutasi | Kulit manusia normal dengan lengan kiri berupa capit raksasa | 20,6 | 3 m/s | Pukul/gigit 14 | 9 |
| 6 | Perempuan Mutasi | Kulit manusia normal dengan sepasang lengan tambahan; meludahkan racun | 16,4 | 3,3 m/s | Tembakan 8, jarak 22 m | 9 |
| 6 | Orangutan Mutasi | Bulu oranye bergumpal, torso besar, lengan tambahan | 25,6 | 4,6 m/s | Pukul/gigit 12, terkam 19 | 9 |
| 7 | Beruang Mutasi | Pelat batu di punggung dan ekor reptil berduri | 38,4 | 3,9 m/s | Pukul/gigit 19 | 10 |
| 7 | Monster Bunglon Mutasi | Duri besar di kepala dan punggung, ekor gulung berujung gada | 27 | 4,4 m/s | Lemparan 11, jarak 18 m | 10 |
| 8 | Monster Bekicot Mutasi | Cangkang spiral berduri dengan sepasang lengan depan | 45,4 | 1,5 m/s | Tembakan 14 (ledakan), jarak 26 m | 12 |
| **9** | **MONSTER KATAK MUTASI** (bos gel. 15) | Katak mutasi raksasa berkapak batu. Hantamannya menggetarkan tanah (radius 12 m); memanggil 3 hewan mutasi tiap 14 detik | **770** | | lihat keterangan | 250 |
| **10** | **MINOTAUR** (bos gel. 20) | Banteng humanoid raksasa. Melempar batu beruntun dari jauh, menyeruduk, dan menanduk; memanggil 2 hyena mutasi tiap 18 detik | **980** | | lihat keterangan | 300 |

| Gel. | Level yang muncul | Jumlah (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|
| 11 | 4, 5 | 30 / 40 / 52 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi | - |
| 12 | 4, 5 | 30 / 40 / 52 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi | - |
| 13 | 4, 5, 6 | 33 / 44 / 57 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi | - |
| 14 | 4, 5, 6 | 36 / 48 / 62 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi | - |
| 15 | 4, 5, 6, 7 | 36 / 48 / 62 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi, Beruang Mutasi, Monster Bunglon Mutasi | Monster Katak Mutasi Lv.9 |
| 16 | 4, 5, 6, 7 | 39 / 52 / 68 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi, Beruang Mutasi, Monster Bunglon Mutasi | - |
| 17 | 4, 5, 6, 7 | 42 / 56 / 73 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi, Beruang Mutasi, Monster Bunglon Mutasi | - |
| 18 | 5, 6, 7, 8 | 45 / 60 / 78 | Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi, Beruang Mutasi, Monster Bunglon Mutasi, Monster Bekicot Mutasi | - |
| 19 | 5, 6, 7, 8 | 48 / 64 / 83 | Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi, Beruang Mutasi, Monster Bunglon Mutasi, Monster Bekicot Mutasi | - |
| 20 | 4, 5, 6, 7, 8 | 51 / 68 / 88 | Kecoak Mutasi, Kelabang Mutasi, Hyena Mutasi, Ular Mutasi, Laki-laki Mutasi, Perempuan Mutasi, Orangutan Mutasi, Beruang Mutasi, Monster Bunglon Mutasi, Monster Bekicot Mutasi | Minotaur Lv.10 |

### Babak 3: Invasi Mesin (gelombang 21 sampai 30)

| Level | Musuh | Wujud | Darah | Kecepatan | Serangan | Koin |
|---|---|---|---|---|---|---|
| 5 | Drone | Modul pusat bersudut dengan lensa biru dan empat rotor berpelindung | 8 | 5,6 m/s | Tembakan 7, jarak 19 m | 8 |
| 5 | Robot Laba-laba | Cangkang mekanis rendah, sensor merah, delapan kaki bersegmen | 12,8 | 5 m/s | Pukul/gigit 9, terkam 13 | 8 |
| 6 | Alien Batu | Tubuh masif dari bidang batu berfaset dengan celah energi biru | 35,4 | 1,9 m/s | Pukul 19, lempar batu 13 | 9 |
| 6 | Robot Roda Satu | Rangka putih bervisor oranye di atas satu roda besar berprofil | 17 | 4,7 m/s | Tembakan 8, jarak 21 m | 9 |
| 7 | Alien Biru Arcturian | Ramping berkulit biru, kepala oval besar, setelan armor | 18,8 | 2,9 m/s | Tembakan 8 x2, jarak 32 m | 10 |
| 7 | Robot Anjing | Badan mekanis putih bersegmen, kaki berengsel, visor merah | 18,8 | 6,6 m/s | Pukul/gigit 12, terkam 18 | 10 |
| 7 | Drone UFO | Piring terbang kecil dengan kubah sensor dan cincin lampu biru | 18,8 | 4,4 m/s | Tembakan 12, jarak 35 m | 10 |
| 8 | Alien Reptilian | Reptil hijau berdiri tegak bertali dada, ekor panjang bergerigi | 31,2 | 5,2 m/s | Pukul/gigit 15, terkam 23 | 12 |
| 8 | Robot Manusia | Torso mekanis berlapis armor putih abu-abu dengan inti dada biru | 29,4 | 2,9 m/s | Tembakan 9 x3, jarak 26 m | 12 |
| 9 | Alien Grey | Abu-abu ramping klasik dengan kepala membesar dan mata hitam | 26,2 | 2,5 m/s | Lingkaran api 12 per detik | 14 |
| **10** | **ROBOT ANDROID** (bos gel. 25) | Robot android raksasa emas dan merah. Menembak 3 peluru beruntun; tiap 7 detik semburan 5 sinar area; memanggil robot dan drone tiap 14 detik | **1200** | | lihat keterangan | 350 |
| **11** | **UFO RAKSASA** (bos gel. 30) | Pesawat induk raksasa. Cahaya di bawahnya melukai, laser ledak radius 7 m; memanggil 3 drone tiap 14 detik | **1420** | | lihat keterangan | 45 |

| Gel. | Level yang muncul | Jumlah (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|
| 21 | 5, 6 | 39 / 52 / 68 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu | - |
| 22 | 5, 6 | 42 / 56 / 73 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu | - |
| 23 | 5, 6, 7 | 45 / 60 / 78 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO | - |
| 24 | 5, 6, 7 | 48 / 64 / 83 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO | - |
| 25 | 5, 6, 7, 8 | 51 / 68 / 88 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO, Alien Reptilian, Robot Manusia | Robot Android Lv.10 |
| 26 | 5, 6, 7, 8 | 51 / 68 / 88 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO, Alien Reptilian, Robot Manusia | - |
| 27 | 5, 6, 7, 8 | 54 / 72 / 94 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO, Alien Reptilian, Robot Manusia | - |
| 28 | 6, 7, 8, 9 | 57 / 76 / 99 | Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO, Alien Reptilian, Robot Manusia, Alien Grey | - |
| 29 | 6, 7, 8, 9 | 60 / 80 / 104 | Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO, Alien Reptilian, Robot Manusia, Alien Grey | - |
| 30 | 5, 6, 7, 8, 9 | 60 / 80 / 104 | Drone, Robot Laba-laba, Alien Batu, Robot Roda Satu, Alien Biru Arcturian, Robot Anjing, Drone UFO, Alien Reptilian, Robot Manusia, Alien Grey | Ufo Raksasa Lv.11 |

### Babak 4: Kebangkitan Gaib (gelombang 31 sampai 40)

| Level | Musuh | Wujud | Darah | Kecepatan | Serangan | Koin |
|---|---|---|---|---|---|---|
| 6 | Tuyul | Tubuh kecil berkepala gundul besar bertelinga runcing; mencuri koin | 11,4 | 4,8 m/s | Lemparan 8, jarak 19 m | 9 |
| 6 | Gundul Pringis | Kepala gundul abu-abu tanpa badan, menyeringai, menggelinding dan memantul | 13,4 | 5,2 m/s | Tubrukan 15 | 9 |
| 7 | Kuyang | Kepala wanita terbang dengan rambut panjang dan organ dalam menjuntai | 16,4 | 4 m/s | Gigitan 15 | 10 |
| 7 | Jangkrung | Kerangka berkulit tipis dengan rambut hitam panjang terurai dan jubah gelap compang-camping | 26,2 | 4,2 m/s | Pukul/gigit 14 | 10 |
| 8 | Kakek Clurit | Kakek pucat berpeci dan berjenggot putih bersenjata clurit | 26,4 | 3,4 m/s | Pukul/gigit 19 | 12 |
| 8 | Nenek Palu | Nenek bersanggul putih berkebaya dan jarik dengan palu besi | 26,4 | 2,6 m/s | Lemparan 14, jarak 18 m | 12 |
| 8 | Babi Ngepet | Babi hutan hitam, surai tajam, taring putih, mata merah | 37,8 | 6 m/s | Pukul/gigit 18, terkam 28 | 12 |
| 9 | Kuntilanak | Wanita pucat berambut panjang bergaun putih yang melayang | 26,2 | 2,6 m/s | Jeritan 19 | 14 |
| 9 | Pocong | Terbungkus kain kafan putih dengan tiga ikatan tali; melompat | 29,4 | 4,4 m/s | Tubrukan 19 | 14 |
| 10 | Leak | Makhluk merah bermahkota emas, bertaring, berlidah panjang | 59,2 | 3,5 m/s | Tembakan 17 (ledakan), jarak 24 m | 16 |
| **11** | **BANASPATI** (bos gel. 35) | Roh api raksasa berjubah hitam. Melayang sambil melempar bola api besar, mengepung sasaran dengan cincin api dan hujan bola api kecil, serta membakar siapa pun yang tersentuh; memanggil tuyul dan kuyang tiap 13 detik. Senter tidak melukainya | **1640** | | lihat keterangan | 380 |
| **12** | **GENDRUWO** (bos gel. 40) | Raksasa berbulu lebat. Bantingan radius 16 m; memanggil 3 hantu tiap 14 detik | **2100** | | lihat keterangan | 500 |

| Gel. | Level yang muncul | Jumlah (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|
| 31 | 6, 7 | 42 / 56 / 73 | Tuyul, Gundul Pringis, Kuyang, Jangkrung | - |
| 32 | 6, 7 | 45 / 60 / 78 | Tuyul, Gundul Pringis, Kuyang, Jangkrung | - |
| 33 | 6, 7, 8 | 48 / 64 / 83 | Tuyul, Gundul Pringis, Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet | - |
| 34 | 6, 7, 8 | 51 / 68 / 88 | Tuyul, Gundul Pringis, Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet | - |
| 35 | 6, 7, 8, 9 | 54 / 72 / 94 | Tuyul, Gundul Pringis, Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet, Kuntilanak, Pocong | Banaspati Lv.11 |
| 36 | 6, 7, 8, 9 | 54 / 72 / 94 | Tuyul, Gundul Pringis, Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet, Kuntilanak, Pocong | - |
| 37 | 6, 7, 8, 9 | 57 / 76 / 99 | Tuyul, Gundul Pringis, Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet, Kuntilanak, Pocong | - |
| 38 | 7, 8, 9, 10 | 60 / 80 / 104 | Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet, Kuntilanak, Pocong, Leak | - |
| 39 | 7, 8, 9, 10 | 63 / 84 / 109 | Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet, Kuntilanak, Pocong, Leak | - |
| 40 | 6, 7, 8, 9, 10 | 63 / 84 / 109 | Tuyul, Gundul Pringis, Kuyang, Jangkrung, Kakek Clurit, Nenek Palu, Babi Ngepet, Kuntilanak, Pocong, Leak | Gendruwo Lv.12 |

### Babak 5: Kiamat Dan Penguasa Dunia (gelombang 41 sampai 50)

| Level | Musuh | Wujud | Darah | Kecepatan | Serangan | Koin |
|---|---|---|---|---|---|---|
| 8 | Zombie Tengkorak | Kepala tengkorak pada tubuh zombie kekar | 39,8 | 2,7 m/s | Lemparan 15, jarak 19 m | 12 |
| 8 | Zombie Tangan Tiga | Lengan ketiga muncul dari punggung | 42,6 | 3,1 m/s | Pukul/gigit 19 | 12 |
| 8 | Zombie Bersayap | Tanpa lengan; sepasang sayap membran dan kaki bercakar | 22,6 | 6,6 m/s | Menukik 17 | 12 |
| 9 | Monster Cacing Mutasi | Tubuh berlapis lempeng dengan rahang melingkar penuh gigi | 65,6 | 4,2 m/s | Pukul/gigit 22, terkam 35 | 14 |
| 9 | Manusia Kelelawar | Humanoid kelelawar beraksen merah dengan dua pasang sayap | 30,6 | 7,4 m/s | Menukik 21 | 14 |
| 9 | Manusia Serigala Mutasi | Humanoid kekar berbulu dengan kepala serigala dan ekor lebat | 47 | 5,8 m/s | Pukul/gigit 21, terkam 33 | 14 |
| 10 | Alien Manusia Nordic | Berambut pirang, mata biru terang, armor putih bergaris energi | 39,2 | 3,4 m/s | Tembakan 14 x2, jarak 37 m | 16 |
| 10 | Drone Pesawat Tempur | Badan jet bersayap delta, pilon senjata, dua nosel pendorong | 35,4 | 9 m/s | Tembakan 20 (ledakan), jarak 51 m | 16 |
| 10 | Robot Roda Dua | Torso robot bervisor biru dan antena dengan dua roda besar | 53 | 5,2 m/s | Tembakan 10 x4, jarak 26 m | 16 |
| 11 | Banaspati Biru | Kepala api biru dengan ponco hitam yang melayang di bawahnya | 42,2 | 4,2 m/s | Bola api 26 | 19 |
| 11 | Kuntilanak Merah | Varian bergaun merah berlengan lebar; jeritannya jauh lebih sakit | 48 | 3,2 m/s | Jeritan 30 | 19 |
| 11 | Prajurit Belanda | Tentara kolonial mayat hidup berseragam biru, menembak dengan senapan | 49,6 | 2,4 m/s | Tembakan 26, jarak 53 m | 19 |
| 12 | Naga Hitam | Naga hitam bersayap, bertanduk, dan berekor duri. Berputar di udara, menukik menerkam, lalu menyemburkan tiga bola api | 96,8 | 6,8 m/s | Menukik 27, 3 semburan api 17 | 23 |
| **13** | **IBLIS MERAH** (bos gel. 45) | Iblis bertrisula. Lautan api, 3 bola api sekaligus, ledakan neraka, dan bantingan; memanggil Banaspati Biru, manusia serigala, dan manusia kelelawar | **2500** | | lihat keterangan | 250 |
| **15** | **MALAIKAT PUTIH** (bos gel. 50) | Bos akhir. Terbang, petir dan lautan api putih, dentuman, ledakan, 3 fase, mengubah hewan menjadi musuh, dan memanggil semua jenis musuh | **4500** | | lihat keterangan | 300 |

| Gel. | Level yang muncul | Jumlah (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|
| 41 | 8, 9 | 54 / 72 / 94 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi | - |
| 42 | 8, 9 | 57 / 76 / 99 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi | - |
| 43 | 8, 9, 10 | 60 / 80 / 104 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua | - |
| 44 | 8, 9, 10 | 63 / 84 / 109 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua | - |
| 45 | 8, 9, 10, 11 | 66 / 88 / 114 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua, Banaspati Biru, Kuntilanak Merah, Prajurit Belanda | Iblis Merah Lv.13 |
| 46 | 8, 9, 10, 11 | 63 / 84 / 109 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua, Banaspati Biru, Kuntilanak Merah, Prajurit Belanda | - |
| 47 | 8, 9, 10, 11 | 66 / 88 / 114 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua, Banaspati Biru, Kuntilanak Merah, Prajurit Belanda | - |
| 48 | 9, 10, 11, 12 | 69 / 92 / 120 | Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua, Banaspati Biru, Kuntilanak Merah, Prajurit Belanda, Naga Hitam | - |
| 49 | 9, 10, 11, 12 | 72 / 96 / 125 | Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua, Banaspati Biru, Kuntilanak Merah, Prajurit Belanda, Naga Hitam | - |
| 50 | 8, 9, 10, 11, 12 | 75 / 100 / 130 | Zombie Tengkorak, Zombie Tangan Tiga, Zombie Bersayap, Monster Cacing Mutasi, Manusia Kelelawar, Manusia Serigala Mutasi, Alien Manusia Nordic, Drone Pesawat Tempur, Robot Roda Dua, Banaspati Biru, Kuntilanak Merah, Prajurit Belanda, Naga Hitam | Malaikat Putih Lv.15 |

Gelombang 51 ke atas mengulang pola 1 sampai 50 dengan darah +50% dan damage +30% tiap putaran.

## Daftar Hewan: Jinak dan Liar

Tiap hewan punya level dasar jenisnya; 22% muncul +1 level dan 8% +2 level.

### Hewan jinak (tidak pernah menyerang)

| Level | Hewan | Jumlah | Darah |
|---|---|---|---|
| 1 | Ikan | 25 | 0,8 |
| 1 | Katak | 10 | 0,8 |
| 1 | Kadal | 10 | 0,8 |
| 1 | Bekicot | 10 | 0,8 |
| 2 | Kelinci | 26 | 1,5 |
| 2 | Bebek | 26 | 1,5 |
| 2 | Tikus | 12 | 1,5 |
| 2 | Kura-kura | 6 | 1,5 |
| 3 | Burung Dara | 30 | 2,5 |
| 3 | Gagak | 8 | 2,5 |
| 3 | Trenggiling | 5 | 2,5 |
| 4 | Sapi | 9 | 4 |
| 4 | Rusa | 18 | 4 |

### Hewan liar (ekosistem)

- Berkeliaran dan tidak menyerang selama tidak diganggu; menyerang jika ditembak, ditikam, atau terkena ledakan. Serigala, singa, dan kelelawar membawa kawanannya (dalam 25 m).
- 25% agresif: menyerang duluan jika kamu mendekat dalam sekitar 26 m (30 m untuk yang terbang, 7 m jika kamu bersembunyi di semak).
- Tenang kembali setelah 10 detik jika kamu lebih dari 44 m darinya.
- Tidak dihitung dalam gelombang. Buaya selalu menjaga danau dan sungai, hiu menjaga laut di pojok kiri bawah peta.

Tiap bonus level: darah x1,3, damage x1,15, kecepatan x1,03.

| Level | Hewan | Darah | Kecepatan | Jumlah | Muncul |
|---|---|---|---|---|---|
| 3 | Kelelawar | 5 | 7 m/s | 5 | malam |
| 3 | Elang | 5 | 8 m/s | 3 | siang |
| 4 | Ular | 6 | 4,4 m/s | 4 | siang |
| 4 | Hyena | 7,2 | 6,2 m/s | 4 | malam |
| 5 | Buaya | 16 | 2,4 m/s | 18 | danau dan sungai |
| 5 | Orang Utan | 21 | 3,6 m/s | 2 | siang |
| 5 | Serigala | 8 | 6,2 m/s | 5 | malam |
| 5 | Harimau | 10 | 6 m/s | 3 | siang |
| 5 | Singa | 12 | 6,4 m/s | 2 | siang |
| 6 | Beruang | 28 | 3,6 m/s | 3 | siang |
| 6 | Hiu | 27,2 | 7,4 m/s | 4 | laut (kiri bawah peta) |

## MYKRO (kelinci berjamur)

MYKRO bisa merasuki **musuh** (termasuk hewan mutasi dan zombie hewan), **buaya**, **rusa**, dan **kelinci**. Yang dipilih adalah yang paling kuat (darah terbesar) dalam jarak 30 m. Bebek, burung, dan gagak belum bisa dirasuki.

## Catatan perilaku hewan liar

Bagian ini hanya catatan perilaku. Hewan liar hidup di peta sebagai ekosistem (pasif, kecuali diserang atau 25% agresif). Versi mutasinya adalah musuh gelombang Babak 2. Buaya adalah penunggu danau dan hiu penunggu laut. Manusia Serigala bukan satwa liar, melainkan musuh mutasi. Angka damage dan darah memakai tabel di atas.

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

### Hyena (malam)
- **Darah:** 8. **Gerak:** 6,2 m/s. Terkam 9 (damage dasar). Mirip serigala tetapi lebih kecil, berbulu cokelat keabuan, dan sedikit lebih lambat.
- **Counter:** sama seperti serigala; jangan biarkan berkelompok.

### Hiu penjaga (selalu, di laut)
- **Darah:** 27,2. **Gerak:** 7,4 m/s saat mengejar. Gigit damage dasar 22, lalu berputar 2 sampai 3 detik sebelum menggigit lagi. Hanya menyerang yang berenang di air dalam.
- **Counter:** tetap di air dangkal atau di pasir, tembak saat siripnya terlihat.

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

## Panduan agen AI: kekuatan, combo, kelemahan, dan counter

Berdasarkan angka terbaru. Aturan pilihan: maksimal 3 agen per permainan; hewan (MUSTANG, AURIX, BUNGLO, GAJARA, WEBRA, SPIKO, MYKRO) hanya boleh satu. "Counter" di sini berarti dua hal: musuh atau situasi yang paling mengalahkan agen itu, dan cara menutup kelemahannya.

Catatan umum:
- Musuh memilih sasaran berdasarkan jarak dikurangi prioritas. Prioritas tertinggi: BRUTUS dan GAJARA (45), BRAVO (30), CABBAGE (24; 50 saat raksasa), AXEL (18), MEDIKA (12), MYKRO saat boost (40), TWIN (8), SPIKO (5), kamu (3), WEBRA (−10), BUNGLO dan MYKRO setelah boost (−30); kelinci MYKRO tidak diincar sama sekali.
- Kamu hanya bisa terluka satu kali per detik. Tameng yang menarik serangan melindungi kamu.
- Pengali damage musuh naik sampai x3 di gelombang 26, jadi agen berdarah kecil cepat gugur di gelombang tinggi.

### Daftar agen (urut abjad)

#### AURIX (elang emas, darah 80%)
- **Kekuatan:** terbang 8 m/s, pusaran angin 10 detik (radius 13 m, cooldown 120 s) memangkas 5% darah tersisa per detik. Besar melawan bos.
- **Combo:** AXEL + BRAVO + AURIX (bos), AURIX + HA-YHA + BRUTUS.
- **Kelemahan:** hanya menyerang hewan (2 dmg), rapuh, hanya kena musuh jarak jauh dan terbang.
- **Counter:** Drone, Elang, Banaspati, Kelelawar. Tutup dengan LUMIO dan tameng.

#### BUNGLO (bunglon, darah 60%)
- **Kekuatan:** berubah menjadi kamu 12 detik. Otomatis memilih senjata terbaik dari semua senjata yang kamu punya (damage x1,2, jeda tembak /1,2, memakai peluru milikmu dan pindah senjata jika habis), darah 120. Dengan senapan serbu atau senapan mesin, DPS-nya sekitar 55 sampai 88, jauh di atas agen mana pun (BRAVO 9). Cooldown 120 s berkurang oleh Helm (terendah 60 s). Paling jarang diincar (prioritas −30). Termasuk agen terkuat jika kamu punya banyak senjata, terutama bersama MUSTANG (10 slot).
- **Combo:** BUNGLO + AXEL + BRAVO. BUNGLO + BRUTUS (aman).
- **Kelemahan:** aktif 10% sampai 20% waktu (12 detik per 120 sampai 60 detik), lambat dan rapuh sebagai bunglon, bencana mengincarnya saat berubah, setelah kembali darahnya dibagi dua. Kekuatannya bergantung pada senjata yang kamu punya: dengan pisau dan busur saja hanya sekitar 8 sampai 15 DPS.
- **Counter:** bencana saat berubah, sniper musuh jarak jauh. Gunakan skill saat tidak ada bencana.

#### BRUTUS (raksasa, darah 350%)
- **Kekuatan:** tank terbaik, prioritas 45, memukul dekat 1 DPS. Membuat agen rapuh dan kamu tidak diserang.
- **Combo:** BRUTUS + AXEL + HA-YHA, BRUTUS + BRAVO + MEDIKA, BRUTUS + TWIN.
- **Kelemahan:** gerak 2,08 m/s (lambat), damage sangat kecil.
- **Counter:** penembak jauh dan terbang, hantu menembus dia, bola api Banaspati. Tutup dengan LUMIO, HA-YHA, atau MEDIKA.

#### SENTRA (robot anti bencana, darah 120%)
- **Kekuatan:** damage semua bencana ke tim tinggal 30% (peluang 25% tinggal 20%), perahu banjir, pagar tornado, shield petir, parasut, mantol api. Kebal efek bencana.
- **Combo:** SENTRA + MBAHAKA + BRAVO. SENTRA + HA-YHA (aman di bencana).
- **Kelemahan:** tidak ikut bertarung, tidak membantu melawan musuh biasa, tidak berpengaruh pada badai salju abadi.
- **Counter:** gelombang tanpa bencana; bos berat seperti Minotaur. Tutup dengan tameng dan damage tinggi.

#### GAJARA (gajah, hewan, darah 150%)
- **Kekuatan:** damage dari musuh hewan ke tim hanya 25%. Pukulan 7,5 ke hewan dan 2,4 ke lainnya tiap 3 detik. Skill Getaran Tanah (90 s): 10 damage ke musuh darat dan 5 ke musuh udara dalam 16 m, lalu 8 detik memukul 2x lebih cepat. Saat tornado, semua rekan merapat ke kamu dan kamu tidak bisa diterbangkan. Tank (prioritas 45).
- **Combo:** GAJARA + BRAVO + AXEL untuk gelombang siang yang penuh hewan. GAJARA + HA-YHA + BRUTUS (aman, HA-YHA menembak dari jauh). Memakai slot hewan, jadi tidak bisa bersama AURIX, WEBRA, MUSTANG, SPIKO, MYKRO, atau BUNGLO.
- **Kelemahan:** lambat, damage biasa kecil, tidak memukul musuh terbang tinggi, memakai slot hewan.
- **Counter:** musuh jarak jauh dan terbang tinggi, hantu, malam hari. Tutup dengan LUMIO, MBAHAKA, atau HA-YHA.

#### TWIN (kembaran, darah 100%)
- **Kekuatan:** mengerjakan misi sendiri, antar barang, busur dan belati. Tiap misi selesai: koin misi +50% dan peluang 40% senjata mahal.
- **Combo:** VITO + TWIN + AXEL (ekonomi), TWIN + BRUTUS (aman di dekat tameng).
- **Kelemahan:** DPS rendah (busur 1,8, belati 6,4), harus dalam 26 m untuk misi.
- **Counter:** semua musuh yang mengejar; Tuyul, serigala. Tutup dengan tameng dan jangan menjauh dari area misi.

#### HA-YHA (sniper, darah 80%)
- **Kekuatan:** 50 Cow damage 18 per tembakan dari jarak sampai 100 m, bersembunyi di semak, sangat baik melawan bos dan musuh jauh.
- **Combo:** BRUTUS + AXEL + HA-YHA, AXEL + HA-YHA + WEBRA, KAGE + HA-YHA.
- **Kelemahan:** reload 10 detik, lemah jarak dekat, jika tidak ada semak damage turun.
- **Counter:** musuh cepat dan terkam (Minotaur, Singa, Harimau), serta musuh terbang. Tutup dengan tameng dan WEBRA.

#### SENA (sniper presisi, darah 90%)
- **Kekuatan:** tembakan 13 tiap 2 detik sampai 90 m tanpa reload dan tanpa semak. Mengincar bos dan musuh terkuat.
- **Combo:** BRUTUS + AXEL + SENA, SENA + MEDIKA, SENA + KAGE.
- **Kelemahan:** tidak menembak musuh di bawah 12 m dan harus sibuk mundur; damage per detik rendah (6,5).
- **Counter:** gelombang gerombolan dan musuh cepat. Tutup dengan RUMI atau BRAVO.

#### RUMI (penembak energi, darah 100%)
- **Kekuatan:** tiga proyektil dengan percikan radius 2 m, menyerang musuh darat dan terbang, cocok untuk gerombolan.
- **Combo:** RUMI + BRUTUS + SENA, RUMI + AXEL, RUMI + LUMIO untuk hantu.
- **Kelemahan:** damage tunggal kecil (maks 9 per rentetan), akurasi 75%.
- **Counter:** bos berdarah besar dan musuh yang melompat dekat. Tutup dengan SENA atau BRAVO.

#### JAGRA (ranger tempur, darah 110%)
- **Kekuatan:** serangan terus menerus tiap 0,9 detik pada jarak menengah, menjaga jarak aman, memilih musuh terdekat denganmu.
- **Combo:** JAGRA + BRUTUS + MEDIKA, JAGRA + SENA, JAGRA + AXEL.
- **Kelemahan:** damage 4,5 kecil, jangkauan hanya 38 m, mundur terus jika musuh cepat mendekat.
- **Counter:** musuh jarak jauh (Mecha Robot, UFO) dan terbang tinggi. Tutup dengan SENA atau HA-YHA.

#### VITO (berjas hitam, darah 100%)
- **Kekuatan:** koin dari musuh dan misi serta harga jual +50% selama hidup, dan bisa jual beli di mana saja tanpa ke toko. Mempercepat membeli Vest, Helm, dan senjata.
- **Combo:** VITO + TWIN + AXEL. VITO + MUSTANG (peluang tembak lebih banyak, slot besar).
- **Senjata:** Colt M1911 (damage 4, tembak tiap 4 s) dan belati saat musuh terlalu dekat (damage 8, cooldown 60 s).
- **Kelemahan:** pistol hanya sekitar 0,9 DPS, tidak melindungi.
- **Counter:** musuh yang menyerang dari mana saja; Tuyul mencuri koin dan menghapus keuntungan. Jaga dengan tameng dan bunuh Tuyul lebih awal.

#### MBAHAKA (orang tua batik, darah 100%)
- **Kekuatan:** air suci ke hantu (damage 2, Banaspati x3, Great Banaspati x3), 25% bencana dibatalkan, damage bencana −35%.
- **Combo:** LUMIO + MBAHAKA + AXEL (malam melawan hantu), SENTRA + MBAHAKA + BRAVO.
- **Kelemahan:** tidak melawan musuh selain hantu.
- **Counter:** gelombang siang dan musuh non-hantu (zombie, harimau). Tutup dengan BRAVO dan AXEL.

#### LUMIO (robot lampu, darah 50%)
- **Kekuatan:** lampu malam, hantu dalam 18 m kehilangan 4% darah tersisa per detik, laser 1 DPS siang dan 2 DPS malam ke musuh terbang.
- **Combo:** LUMIO + MBAHAKA + AXEL. LUMIO + BRAVO (BRAVO lemah vs terbang, LUMIO menutup).
- **Kelemahan:** siang hari lampu mati, tidak menyerang darat, hanya terluka serangan udara.
- **Counter:** siang hari dan musuh darat. Tutup dengan BRAVO atau AXEL.

#### KAGE (pedang, darah 80%)
- **Kekuatan:** gerak 7,4 m/s (tercepat), pedang 6,9 DPS, tim menghilang 5 detik (cooldown 120 s) yang membuat musuh kehilangan sasaran, dan seluruh tim +20% gerak selama itu.
- **Combo:** AXEL + BRAVO + KAGE. KAGE + HA-YHA: tim menghilang saat HA-YHA menembak.
- **Kelemahan:** tidak menyerang penembak jauh dan musuh terbang, rapuh.
- **Counter:** semua musuh jarak jauh dan terbang, serta bos mesin (Mecha Drone, UFO). Tutup dengan HA-YHA, LUMIO, atau AURIX.

#### MEDIKA (perawat, darah 60%)
- **Kekuatan:** menyembuhkan 0,5% per detik terus; saat kamu diam, rekan 3% dan kamu 1,5% per detik.
- **Combo:** BRUTUS + BRAVO + MEDIKA, AXEL + BRAVO + MEDIKA.
- **Kelemahan:** rapuh, hanya jarak dekat (pisau 4 DPS), efek besar hanya saat kamu diam.
- **Counter:** serangan area dan jarak jauh (Drone, UFO, bola api), bantingan Gendruwo. Lindungi dengan BRUTUS dan jangan biarkan menjadi sasaran.

#### MYKRO (kelinci berjamur)
- **Kekuatan:** merasuki musuh atau hewan liar terkuat (buaya, rusa, kelinci; bukan bos, bukan terbang, bukan hantu), 11 detik darah 500% dan damage 250% dari musuh asal (jadi sasaran utama musuh), lalu menjadi sekutu permanen berdarah dan berdamage 100% musuh asal (lemah, sasaran paling akhir). Kelinci sangat rapuh tapi tidak diincar musuh. Cooldown 100 detik.
- **Combo:** MYKRO + AXEL + BRAVO (musuh sekutu memperkuat tim). MYKRO + BRUTUS.
- **Kelemahan:** kelinci tidak bisa menyerang, skill gagal jika tidak ada musuh dalam 30 m.
- **Counter:** gelombang bos dan musuh terbang. Pakai skill saat ada Beruang, Mecha Robot, atau Singa. Raksasa dan Gendruwo hanya muncul sebagai bos, jadi tidak bisa dirasuki. Jika cooldown selesai dan tidak ada musuh yang lebih kuat dari yang sedang dirasuki, dia masuk mode boost lagi.

#### SPIKO (landak, darah 120%)
- **Kekuatan:** duri 20 m yang mengenai semua jenis musuh, Duri Badai 30 (dekat) sampai 12 (tepi) per musuh di radius 20 m (6 s, cooldown 120 s). Bagus melawan kerumunan musuh kecil.
- **Combo:** SPIKO + AXEL + BRAVO (Duri Badai menambah damage saat musuh bergerombol).
- **Kelemahan:** damage biasa 0,8 per detik, skill sekali per 2 menit.
- **Counter:** musuh berdarah besar (Beruang 28, bos), musuh yang tidak perlu didekati. Tutup dengan damage besar dari BRAVO atau HA-YHA.

#### BRAVO (tentara, darah 150%)
- **Kekuatan:** shotgun sampai 9,4 DPS di jarak 11 m, pentungan 5,5 DPS, darah besar, diincar kedua setelah BRUTUS dan GAJARA. Peluru tidak habis.
- **Combo:** AXEL + BRAVO + KAGE (damage tim tertinggi), AXEL + BRAVO + MUSTANG, BRUTUS + BRAVO + MEDIKA (paling tahan lama), AXEL + BRAVO + AURIX (cocok untuk bos).
- **Kelemahan:** lemah di jarak jauh (efektif penuh sampai 11 m, turun sampai 20% di 23 m), reload 2,4 s, tidak bisa melawan musuh terbang tinggi.
- **Counter:** Drone, Elang, UFO, Mecha Drone (terbang), penembak jauh (Mecha Robot, Laser Robot, Alien). Tutup dengan HA-YHA atau LUMIO dan pilih lokasi dengan banyak penghalang.

#### MUSTANG (kuda, tidak bisa mati)
- **Kekuatan:** +20% gerak dan jeda serang −10% untuk semua rekan, slot senjata 10, peluru x4, tidak diserang. Saat kamu kalah, MUSTANG kabur ke tempat paling aman dan kamu muncul di dekatnya jika memilih LANJUTKAN.
- **Combo:** AXEL + BRAVO + MUSTANG, MUSTANG + HA-YHA + KAGE.
- **Kelemahan:** tidak bertarung dan memakai satu slot hewan.
- **Counter:** tidak ada yang melawannya langsung. Kelemahan: kalau tidak banyak rekan petarung, bonusnya kecil.

#### AUTO (robot humanoid, darah 150%)
- **Kekuatan:** armor otomatis 15 detik saat nyawamu di bawah 20%: serangan musuh melukai Auto (Rompi tetap berlaku), kamu pulih 1 HP per detik dan damage +50%.
- **Combo:** PEBBLE (dua pertahanan berurutan), MEDIKA, medkit.
- **Kelemahan:** kecepatan 75% dan tidak bisa lari selama armor, serangan sendiri hanya 1,7 per detik, cooldown 100 detik.
- **Counter:** bos berdamage besar dan serangan beruntun yang menghabiskan tameng.

#### PEBBLE (awan abu-abu di atas kepala, tidak bisa mati)
- **Kekuatan:** 15 detik tim kebal di dalam awan. Pantulan serangan 100% di detik 1, turun sampai 0% di detik 10, lalu hanya melindungi. Jendela aman untuk memakai Medkit.
- **Combo:** Medkit, AUTO, MEDIKA (setelah awan hilang).
- **Kelemahan:** tim tidak bisa menyerang atau bergerak di dalam, bencana tetap 66,6%, pantulan makin kecil seiring waktu.
- **Counter:** bencana (petir, topan, banjir) dan kerumunan yang menunggu di luar.

#### AXEL (pegulat, darah 125%)
- **Kekuatan:** damage seluruh tim +15% (ke hantu −15%), damage diterima tim −10%, kapak 6 DPS.
- **Combo:** dengan hampir semua agen. Terbaik dengan BRAVO + KAGE, BRAVO + MUSTANG, dan HA-YHA + WEBRA.
- **Kelemahan:** serangan lambat, tidak bisa menyerang musuh terbang. Bila gugur, bonus hilang 30 detik.
- **Counter:** bos berserk dan terkam besar (Minotaur, Gendruwo) menghabiskan darahnya. Lindungi dengan BRUTUS sebagai tameng atau jaring WEBRA.

#### WEBRA (laba-laba, darah 70%)
- **Kekuatan:** jaring otomatis 3 detik per 4 detik, jaring massal 8 detik (bos 3 detik) radius 20 m, cooldown 120 s. Pengendali kerumunan terbaik.
- **Combo:** AXEL + HA-YHA + WEBRA, WEBRA + BRAVO + KAGE (musuh diam, tim menghabisi).
- **Kelemahan:** tidak berdamage, tidak menjerat musuh terbang dan hantu.
- **Counter:** gelombang terbang dan hantu (Drone, Elang, Kelelawar, Banaspati). Tutup dengan LUMIO atau MBAHAKA.

#### BOUNCE (bola hitam putih, darah 50%)
- **Kekuatan:** damage naik sampai 10,8 per detik (14,5 dengan kritis) setelah 20 kill, menghindar 35%, gerak cepat.
- **Combo:** AXEL (+15% damage tim, hantu −15%), BRAVO yang menjaga garis depan.
- **Kelemahan:** jarak serang hanya menengah, rapuh, tidak menghindari area dan bencana, tumpukan turun 10 saat gugur.
- **Counter:** penembak jauh dan musuh terbang, bos dengan serangan area.

### Ringkasan cepat

| Peran | Pilihan terbaik |
|---|---|
| Tank utama | BRUTUS, GAJARA, BRAVO |
| Penambah damage tim | AXEL, MUSTANG |
| Damage tertinggi | KAGE, BRAVO, HA-YHA |
| Anti bos | AURIX, WEBRA, HA-YHA |
| Anti hantu | MBAHAKA, LUMIO |
| Anti terbang | LUMIO, AURIX |
| Anti bencana | SENTRA, MBAHAKA |
| Ekonomi | VITO, TWIN |
| Penyembuh | MEDIKA |

## Daftar Senjata Sniper Arena

Semua angka diambil langsung dari kode game (versi terbaru).

### Cara membaca

- **Damage:** nilai dasar per peluru (sudah termasuk pengali senjata api x1,5). Tembakan kepala dikalikan **pengali kepala**. Damage akhir ke musuh bergantung pada darah musuh dan tingkat kesulitan.
- **Damage per detik (DPS):** damage x peluru per tembak, dibagi jeda tembak pada mode tercepat, tanpa memperhitungkan reload dan meleset.
- **Jarak efektif:** damage penuh sampai jarak ini. Setelah itu damage turun sampai **jarak maksimal**, paling rendah tinggal 35% dari damage dasar.
- **Jeda tembak:** selang antar tembakan. Pada mode Semi dipakai jeda semi bila ada. Pada mode Burst, jeda antar rentetan dihitung terpisah.
- **Reload:** waktu isi ulang magasin. Helm level 1 sampai 3 mengurangi reload dan jeda skill rekan (x0,9 / x0,75 / x0,5).
- **Penyebaran:** besar sebaran tembakan (makin kecil makin akurat). Glasses menguranginya, dan bidikan zoom jauh lebih rapat.
- **Hentakan:** besar sentakan senjata; makin tinggi, tembakan beruntun makin melebar.
- **Harga jual** di toko adalah 50% harga beli (naik 50% bila MAFIA hidup).
- **Senjata awal:** Pisau dan Busur. Maksimal 5 senjata dibawa (10 bila RANGGO ikut).

### Sniper Rifle

Peluru: **Peluru Sniper** (paket 10 peluru seharga 16 koin, isi maksimal 40).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AWP | .338 Lapua Magnum | 13,5 | 1 | x2,4 | 1,5 s | 9 | Pump/bolt | 5 | 2,8 s | 136 m | 208 m | 0,008 | 0,1 | 190 |
| Kar98k | 7.92x57mm Mauser | 9 | 1 | x2,4 | 1,75 s | 5,1 | Pump/bolt | 5 | 3 s | 96 m | 152 m | 0,011 | 0,085 | 70 |
| M24 | 7.62x51mm NATO | 9,75 | 1 | x2,4 | 1,3 s | 7,5 | Pump/bolt | 5 | 2,6 s | 120 m | 176 m | 0,007 | 0,075 | 120 |
| 50 Cow | .50 BMG | 18 | 1 | x2,4 | 0,85 s | 21,2 | Semi | 10 | 3 s | 160 m | 240 m | 0,014 | 0,15 | 280 |

### Pistol

Peluru: **Peluru Pistol** (paket 34 peluru seharga 6 koin, isi maksimal 250).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Glock 17 | 9x19mm | 1,95 | 1 | x2 | 0,16 s | 12,2 | Semi | 17 | 1,4 s | 22 m | 48 m | 0,014 | 0,03 | 20 |
| Desert Eagle | .50 AE | 6,3 | 1 | x2 | 0,5 s | 12,6 | Semi | 7 | 1,9 s | 32 m | 68 m | 0,01 | 0,1 | 60 |
| USP Tactical | .45 ACP | 3 | 1 | x2 | 0,2 s | 15 | Semi | 12 | 1,5 s | 30 m | 60 m | 0,006 | 0,05 | 30 |

### Shotgun

Peluru: **Peluru Shotgun** (paket 16 peluru seharga 10 koin, isi maksimal 60).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SPAS-12 | 12 gauge | 1,5 | 8 | x1,5 | 0,95 s (semi 0,45 s) | 26,7 | Pump/bolt, Semi | 8 | 2,6 s | 11 m | 32 m | 0,15 | 0,1 | 80 |
| Remington 870 | 12 gauge | 1,65 | 9 | x1,5 | 1 s | 14,8 | Pump/bolt | 6 | 2,4 s | 10 m | 30 m | 0,14 | 0,1 | 50 |
| AA-12 | 12 gauge | 0,975 | 8 | x1,5 | 0,2 s | 39 | Otomatis | 20 | 3 s | 10 m | 27 m | 0,17 | 0,07 | 150 |

### Assault Rifle

Peluru: **Peluru Rifle** (paket 60 peluru seharga 12 koin, isi maksimal 240).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AK-47 | 7.62x39mm | 4,5 | 1 | x2 | 0,1 s (semi 0,17 s) | 45 | Otomatis, Semi | 30 | 2,5 s | 52 m | 96 m | 0,024 | 0,03 | 80 |
| M4A1 | 5.56x45mm NATO | 3 | 1 | x2 | 0,08 s (semi 0,12 s) | 37,5 | Otomatis, Semi | 30 | 2 s | 72 m | 120 m | 0,013 | 0,02 | 120 |
| FAMAS | 5.56x45mm NATO | 3 | 1 | x2 | 0,07 s (semi 0,13 s) (burst 3 peluru tiap 0,055 s, jeda rentetan 0,28 s) | 23,1 | Burst, Semi | 25 | 2,2 s | 60 m | 104 m | 0,015 | 0,02 | 100 |

### Machine Gun

Peluru: **Peluru MG** (paket 100 peluru seharga 22 koin, isi maksimal 400).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MP5 SMG | 9x19mm | 1,65 | 1 | x2 | 0,075 s (semi 0,1 s) (burst 3 peluru tiap 0,06 s, jeda rentetan 0,22 s) | 22 | Otomatis, Semi, Burst | 30 | 1,9 s | 32 m | 72 m | 0,028 | 0,015 | 60 |
| LMG M249 | 5.56x45mm NATO | 2,85 | 1 | x2 | 0,075 s | 38 | Otomatis | 100 | 3 s | 80 m | 128 m | 0,035 | 0,025 | 150 |
| HMG M2 Browning | .50 BMG | 6,75 | 1 | x2 | 0,11 s | 61,4 | Otomatis | 100 | 3 s | 104 m | 160 m | 0,045 | 0,045 | 260 |

### Senjata jarak dekat

Tanpa peluru. Menyerang musuh di depan dalam sudut sempit (sekitar 66 derajat) dan satu lantai. Damage ikut bonus tim (RUSHO +15%) dan armor ROBOTO (x1,5).

| Senjata | Damage | Jeda | Jangkauan | DPS | Harga |
|---|---|---|---|---|---|
| Pisau | 2,4 | 0,45 s | 2,6 m | 5,3 | bawaan |
| Pedang | 4,5 | 0,7 s | 3,2 m | 6,4 | 30 |
| Pentungan Bisbol | 3,6 | 0,65 s | 3 m | 5,5 | 18 |
| Kapak Besar | 9 | 1,3 s | 3 m | 6,9 | 45 |
| Tongkat Panjang | 2,2 | 0,55 s | 4,4 m | 4 | 15 |

### Busur

Panah tidak terbatas, tidak perlu beli peluru. Senjata bawaan.

| Senjata | Damage | Pengali kepala | Waktu pasang panah | DPS | Jarak efektif | Jarak maks | Penyebaran |
|---|---|---|---|---|---|---|---|
| Busur | 2,6 | x2,2 | 1,5 s | 1,7 | 36 m | 68 m | 0,008 |

### Granat dan perlengkapan

| Barang | Efek | Harga | Harga jual |
|---|---|---|---|
| Granat ledak | Dilempar sekitar 15 m, meledak setelah 1,6 s, radius 7,5 m. Ke pemain dan rekan sampai 33 (turun menurut jarak), ke musuh sampai 13,3 (turun menurut jarak). Membakar tanah dan meledakkan tong. Jeda lempar 0,8 s | 20 | 10 |
| Granat asap | Meledak setelah 1,3 s, asap radius 8 m selama 14 s. Musuh di dalam asap bingung | 12 | 6 |
| Medkit | Memulihkan darah, maksimal bawa 9 | 25 | 12 |

### Peluru (beli di toko)

| Jenis | Isi paket | Harga paket | Kapasitas maks |
|---|---|---|---|
| Peluru Pistol | 34 | 6 | 250 |
| Peluru Shotgun | 16 | 10 | 60 |
| Peluru Rifle | 60 | 12 | 240 |
| Peluru Sniper | 10 | 16 | 40 |
| Peluru MG | 100 | 22 | 400 |

Tiap gelombang baru mengisi penuh magasin dan menambah 35% isi paket ke cadangan peluru.

### Senjata khusus rekan AI

| Pemilik | Senjata | Damage | Kecepatan serang | Jarak / catatan |
|---|---|---|---|---|
| MAFIA | Colt M1911 (pistol khusus) | 4 (kepala x2) | tiap 4 s | optimal 7 sampai 16 m, jangkauan 34 m, akurasi dasar 78% |
| MAFIA | Belati | 8 | cooldown 60 s | hanya saat musuh terlalu dekat (di bawah sekitar 3 m) |
| KAGE | Shuriken lempar | 6 | cooldown 30 s | 18 m, hanya musuh yang menembak |
| NUUN | Suntikan lempar | 3,2 | cooldown 25 s | 16 m |
| RUSHO | Kapak lempar | 6 | cooldown 40 s | 14 m |
| BUTO | Batu lempar | 4 | cooldown 15 s | 18 m |
| BUNGLO | Senjata milikmu (cadangan peluru berkurang 1 per tembak) | damage senjata x1,2 | kecepatan senjata x1,2 | berubah 12 s, cooldown 120 s |

Daftar lengkap serangan tiap rekan ada di `Daftar_Agen_AI.md`.

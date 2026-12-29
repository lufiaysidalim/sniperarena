# Panduan Bentuk MC (acuan model MC-01)

Semua 10 MC dibuat dengan resep yang sama. Pembuatnya ada di `mcspec.py` (bagian dan proporsi), `mcvars.py` (10 varian), dan `gen_mcdata.py` (data untuk game).

## Proporsi (relatif terhadap rig lama)
| Bagian | Nilai |
|---|---|
| Kaki | panjang 60% (`LEGK=.6`), lebar 120% (`LW=1.2`), jarak antarkaki tetap |
| Kepala | 130% (`HK=1.3`), bola polos tanpa wajah, diturunkan 0,15u (leher pendek) |
| Badan | lebar 1,0 (dasar), pinggang jaket 0,78 dan ujung bawah 1,02, panjang jaket sampai menutup pinggul |
| Sendi | bola di bahu, siku, pinggul, lutut, dan pergelangan kaki; diameter maksimal 105% dari anggota yang tersambung |
| Tangan | satu bola (r=.27u), tanpa jari dan tanpa sendi pergelangan |
| Tinggi total | sekitar 2,02 satuan game |

## Cara menyusun
1. Anggota gerak berupa tabung meruncing. Ujungnya berhenti tepat di pusat bola sendi.
2. Bola sendi berada di tengah sambungan. Posisi sendi diperiksa persis di pusatnya.
3. Pakaian berupa poligon 2D yang diberi ketebalan (ekstrusi): jaket, poni, tudung, rompi. Saku dan pita bawah ditambahkan sebagai bagian terpisah.
4. Rambut terdiri dari tutup kepala, poni tebal, kotak belakang, dan kotak samping. Ukurannya sedikit lebih besar dari bola kepala supaya kulit tidak tembus.
5. Properti (ransel, busur) dipasang terpisah di soket tangan atau punggung.
6. Bagian dikelompokkan ke grup rig: body, head, armU/armF, legU/legS (kiri; kanan dicerminkan), serta daftar bagian bercahaya (glow).
7. Di game, siku dan lutut ditekuk oleh `mcJoints`.

## Menambah MC baru
1. Di `mcvars.py`, salin satu varian `V*` lalu ubah warna, rambut (`head_items`), baju (`torso`), dan `extra`.
2. Tambahkan varian itu ke daftar `MCV`.
3. Tambahkan satu baris nama, gelar, dan deskripsi di `INFO` dalam `gen_mcdata.py`.
4. Jalankan `python3 gen_mcdata.py`, lalu `./build.sh`. Menu pilihan dan pratinjau akan otomatis memuat MC baru.

## Ukuran
Satu file GLB sekitar 0,5–0,66 MB. Data di dalam game hanya sekitar 43 KB untuk 10 MC, karena dibuat dari bentuk dasar, bukan mesh berat.

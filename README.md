# CircuitEDA 2.0.1

**Ekstensi untuk EasyEDA Standard, dikembangkan oleh CircuitLAB.id.** Gambar batas papan langsung di kanvas, buat label silkscreen dengan latar terbalik, dan ekspor papan ke STEP dari editor yang sudah kamu gunakan.

![Contoh ikon ribbon dan palet warna CircuitEDA 2.0](assets/ribbon.svg)

[Pasang ekstensi](#pemasangan) · [Panduan fitur](#panduan-fitur) · [Tema](#tema-dan-palet-pcb) · [Batasan](#batasan-dan-pengujian)

## Pemasangan

**Pembaruan desktop 2.0.1** memperbaiki ikon yang menjadi kotak dan tata letak New Project. Simpan desain, hapus entri ekstensi lama dari Extensions Setting, lalu tutup dan buka kembali EasyEDA Desktop sebelum memasang versi ini. Periksa versi 2.0.1 di daftar ekstensi. Nama tema gelap hijau di versi ini adalah Carbon Mint. Jika menu masih menampilkan Flux AI, periksa apakah ekstensi lama masih berjalan.

1. Unduh ZIP dari halaman **Releases** atau pilih **Code → Download ZIP**. Ekstrak arsip di komputer.
2. Buka [EasyEDA Standard](https://easyeda.com/editor). Simpan pekerjaan terlebih dahulu.
3. Jika kamu memakai CircuitEDA 1.x atau 2.0.0, hapus entri lamanya lewat **Advanced → Extensions → Extensions Setting**. Nonaktifkan ekstensi tema lain yang bentrok, kemudian muat ulang editor.
4. Buka **Advanced → Extensions → Extensions Setting → Load Extension → Select Files**.
5. Masuk ke folder [Extension](Extension/). Pilih **manifest.json dan extension.js sekaligus** dengan menahan Ctrl atau Cmd. Klik **Open**.
6. Isi kolom **Extension ID** di bawah daftar file dengan `circuiteda`. Kolom ini wajib diisi meskipun kedua file sudah dipilih.
7. Klik **Load Extension**. Pastikan statusnya aktif, tutup dialog, lalu muat ulang editor.

Buka skematik untuk melihat **Design → Power → +12V**. Buka dokumen PCB untuk melihat **Board Shape**. Isi ribbon berubah sesuai jenis dokumen.

> Gunakan editor Standard asli. Aplikasi desktop CircuitEDA lama sudah memiliki fitur serupa. Memasang keduanya sekaligus dapat memunculkan tombol ganda.

## Panduan fitur

| Tujuan | Lokasi di ribbon | Cara pakai |
| --- | --- | --- |
| Memberi nama net +12V | Design → Power → +12V | Klik titik koneksi di skematik. Tekan Esc untuk selesai. |
| Membuat outline | Design → Board Shape → Outline | Pilih Rectangle, Circle, atau Polygon. Lebar garis awal 0,254 mm di layer 10. |
| Mengatur radius | Pilih garis outline → Properties | Isi Corner radius dan klik Apply. Batasnya setengah sisi terpendek. |
| Membuat teks invert | Design → Place → Text | Tulis label, pilih font, layer dan Invert. Klik Place Text, lalu klik posisi label. |
| Mengatur layer | Design → Layers → Layers | Buka All, Copper, Non-Copper atau Object. Pin panel agar tetap terbuka. |
| Mengubah warna PCB | Design → Layers → Colors | Pilih palet dan warna Workspace. |
| Mengekspor model 3D | Manufacturing → Mechanical → STEP | Atur ketebalan, lubang via, silkscreen dan komponen. Klik Export STEP. |
| Membaca proyek Pro | Open Pro | Pilih berkas .epro atau .epro2, periksa ringkasan, lalu klik Open copy. |

### Menggambar outline

Tutup dialog **New PCB** bawaan sebelum memilih alat outline. Untuk persegi panjang, klik dua sudut berlawanan. Untuk lingkaran, klik pusat lalu titik di tepi. Untuk poligon, klik tiap titik dan tekan Enter untuk menutup bentuk. Backspace membatalkan titik terakhir.

**Replace existing outline** mengganti kontur tertutup yang ada, termasuk cutout. Simpan salinan sebelum menggunakannya. Periksa kembali bahwa tidak ada garis rangkap dan kontur luar benar-benar tertutup.

### Mengedit label

Setiap label baru disimpan sebagai satu objek `TEXT` dalam JSON Standard. Pilih label dan buka **Text** lagi untuk mempertahankan efek invert saat mengedit. Bottom Silk dicerminkan otomatis. Hasil font dapat berbeda antarperangkat. Cek Gerber sebelum produksi.

## Tema dan palet PCB

Pilih tema di dekat **Help** atau pada baris tab ribbon jika jendela sempit. Versi 2.0 menyediakan 12 tema gelap, 4 tema terang, dan **Original**. Halaman Start, panel proyek, dan ikon menggunakan tampilan CircuitEDA. Pilih **Classic** untuk kembali ke toolbar asli tanpa mematikan fitur lain.

| Pilihan sebelumnya | Nama di 2.0 | Ciri utama |
| --- | --- | --- |
| Flux AI | Carbon Mint | Abu gelap dan aksen mint |
| Liquid Glass | Sapphire Glass | Panel biru transparan dan sudut membulat |
| KiCad | Navy Trace | Kanvas biru tua dan outline kuning |
| Altium Designer | Onyx Amber | Bagian dalam hitam dan lubang hijau gelap |
| Fusion PCB | Copper Tide | Bagian dalam hitam, outline emas tua, lubang mengikuti Workspace |

Nama sebelumnya hanya digunakan untuk membantu migrasi. Jika preferensi lama masih ada di profil browser yang sama, ekstensi akan memilih padanan terdekat. Pilihan warna PCB terpisah dari tema aplikasi.

- **Alt + Shift + D** berganti antara Original dan tema terakhir.
- **Alt + Shift + R** berganti antara ribbon dan Classic.
- **Esc** mengakhiri penempatan objek atau menutup menu aktif.

## Batasan dan pengujian

- Ekstensi ini ditujukan untuk EasyEDA Standard. Uji lokal menggunakan aset editor Standard 6.5.61 di Chromium dengan layanan jaringan disimulasikan. Klien desktop, login, dan pengambilan model komponen daring belum diuji langsung.
- Impor Pro menghasilkan salinan untuk inspeksi. Simbol dan footprint dapat terurai menjadi objek dasar. Periksa kembali posisi, pad, net, layer, aturan desain dan copper pour. Tidak tersedia penyimpanan kembali ke format Pro.
- STEP AP214 menggunakan mm. Komponen memerlukan model 3D yang terhubung dan akses internet. Hasil mesh, silkscreen dan lubang perlu diperiksa di CAD sebelum dipakai untuk produksi.
- Simbol +12V memberi nama net. Tegangan fisik dan sumber simulasi harus ditentukan dalam desain.
- Ekstensi bekerja di dalam editor dan dapat membaca serta mengubah dokumen aktif. Pasang dari sumber tepercaya dan simpan cadangan. Tema disimpan di profil lokal. Akun, pustaka dan layanan editor tetap mengikuti EasyEDA.

## Pemecahan masalah

| Gejala | Solusi |
| --- | --- |
| Extension ID is required | Ketik `circuiteda` pada kolom di bawah daftar file. |
| Extension ID is duplicated | Hapus entri lama, muat ulang editor, lalu pasang ulang. |
| Ribbon tidak muncul | Buka dokumen PCB atau skematik. Periksa status ekstensi dan tekan Alt + Shift + R. |
| Tampilan bertumpuk | Nonaktifkan ekstensi tema lain, lalu muat ulang. |

Untuk menghapus CircuitEDA, pilih **Disable** atau hapus entri melalui **Extensions Setting**, lalu muat ulang editor. Jika melaporkan bug, sertakan versi editor, browser dan langkah reproduksi. Samarkan nama akun dan desain pribadi.

## Kredit dan penggunaan

CircuitEDA adalah ekstensi independen dari CircuitLAB.id. Proyek ini tidak berafiliasi dengan EasyEDA, JLCPCB, LCSC, atau penyedia aplikasi lain yang disebutkan. Editor EasyEDA tidak disertakan.

Paket ini memuat versi JavaScript yang siap dipasang. Informasi penggunaan dan komponen pihak ketiga tersedia di [NOTICE.md](NOTICE.md), [lisensi Inter](licenses/Inter-OFL.txt), dan [lisensi fflate](licenses/fflate-LICENSE.txt).

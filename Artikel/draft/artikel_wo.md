# Pengembangan Aplikasi Mobile Pengelolaan Operasional Wedding Organizer Menggunakan Flutter dan Hive dengan Pengujian Black-Box

**Suryani Amilia Putri¹\***  
¹Program Studi Teknik Informatika, Fakultas Teknik, Universitas Islam Madura, Pamekasan, Indonesia  
\*Email Korespondensi: `suryaniamiliaputri@gmail.com`

---

## Abstrak

Usaha penyelenggara pernikahan atau *wedding organizer* (WO) skala mikro sering menghadapi kendala pencatatan manual berupa pemesanan ganda inventaris, bentrok penugasan tim lapangan, serta tidak terjaganya jeda pencucian busana pengantin pasca-acara. Kondisi jaringan internet yang tidak selalu stabil saat konsultasi di lokasi klien turut menghambat penggunaan aplikasi berbasis web daring. Penelitian ini mengembangkan aplikasi mobile pengelolaan operasional WO bagi Neng Tiara Make Up Dekorasi menggunakan kerangka kerja lintas perangkat Flutter dan basis data lokal Hive (`wo_neng_tiara_box`) berprinsip penyimpanan luring mandiri (*offline-first*). Aplikasi mengintegrasikan katalog 16 busana pengantin (`BJ-01` sampai `BJ-16`) dan 18 set dekorasi (`DK-01` sampai `DK-18`), penyimpanan draf konsultasi otomatis, alur pencatatan lima tahap, serta empat aturan bisnis deterministik untuk validasi konflik tim penanggung jawab (`R-01`), ketersediaan inventaris hari pelaksanaan (`R-02`), jeda pencucian H+1 khusus busana (`R-03`), dan pengembalian inventaris ke gudang (`R-04`). Fungsionalitas sistem diverifikasi menggunakan pengujian *Black-Box* tanpa kuesioner responden dengan fokus pada alur operasional utama dan skenario pencegahan bentrok. Hasil pengembangan menunjukkan seluruh fitur inti serta penegakan aturan bisnis berjalan terstruktur langsung pada perangkat tanpa ketergantungan peladen eksternal.

**Kata Kunci:** *wedding organizer*; Flutter; Hive; penjadwalan berbasis aturan; pengujian *black-box*.

---

## 1. Pendahuluan

Pengelolaan operasional pada usaha jasa *wedding organizer* (WO) menuntut ketepatan koordinasi antara jadwal acara klien, penugasan tim pelaksana, dan kesiapan aset fisik yang disewakan. Pada usaha skala mikro seperti Neng Tiara Make Up Dekorasi di Kecamatan Jrengik, Kabupaten Sampang, Madura, pelayanan meliputi pemilihan 16 koleksi busana pengantin, 18 set dekorasi pelaminan, serta penugasan dua tim penanggung jawab lapangan, yakni Tim A dan Tim B. Ketika proses konsultasi tatap muka dan pencatatan jadwal masih mengandalkan buku catatan atau ingatan pengelola, risiko pemesanan ganda (*double booking*), bentrok penugasan tim pada tanggal yang sama, dan kelupaan mencatat status barang mudah terjadi. Literatur penjadwalan menegaskan bahwa ketidakefisienan dan konflik jadwal dapat memangkas hingga 20% kapasitas produktif akibat keterlambatan operasional dan beban perbaikan konflik [1]. Selain itu, penyewaan busana pengantin memiliki kendala khusus berupa kebutuhan waktu perawatan pasca-pemakaian. Studi pengukuran waktu kerja standar pada layanan *laundry dry and cleaning* mencatat bahwa rangkaian pencucian hingga siap digunakan kembali membutuhkan waktu sekitar 29 jam 17 detik [2], sehingga ketersediaan busana pengantin tidak dapat dianggap langsung siap pakai pada keesokan harinya tanpa alokasi jeda pencucian satu hari (H+1).

Sejumlah penelitian sebelumnya telah mengupayakan digitalisasi manajemen WO untuk menggantikan pembukuan konvensional. Pengembangan sistem informasi berbasis web diterapkan untuk menata paket layanan, jadwal acara, dan transaksi penyewaan pada berbagai objek usaha menggunakan beragam pendekatan rekayasa perangkat lunak, seperti perancangan bertema budaya lokal oleh Rachman et al. [3], pemetaan paket bertingkat pada Nazwa WO oleh Andini [4], pendekatan berorientasi objek oleh Aman dan Suroso [5], metode *Unified Approach* oleh Fatimah dan Faizal [6], serta kerangka kerja Scrum oleh Wulandari et al. [7]. Sejalan dengan kebutuhan mobilitas, Handoko [8] mengembangkan sistem pemesanan WO berbasis aplikasi seluler dan memperoleh nilai keberhasilan pengujian fungsional sebesar 100%, meskipun operasionalnya tetap bergantung pada koneksi internet. Pada aspek pengelolaan inventaris, Nuranisyah et al. [9] memanfaatkan kerangka kerja Laravel untuk pendataan aset WO, sementara Marasabessy et al. [10] dan Marlina et al. [11] merancang sistem penyewaan paket pernikahan berbasis komputer meja Java dan laman web. Pelacakan aset fisik secara lebih disiplin juga dibahas pada domain peminjaman peralatan laboratorium berbasis RFID oleh Choerudin et al. [12], peminjaman barang instansi oleh Suwartiningsih dan Mujito [13], serta peminjaman kendaraan dinas oleh Syarli et al. [14]. Akan tetapi, sistem penyewaan WO terdahulu umumnya masih berfokus pada pencatatan paket umum atau riwayat transaksi daring tanpa mengunci ketersediaan unit spesifik secara luring disertai jeda perawatan busana.

Pada domain penjadwalan berbasis aturan, penelitian di luar sektor pernikahan telah membuktikan efektivitas validasi otomatis untuk mencegah bentrok pemakaian sumber daya. Sunata dan Wibowo [15] menerapkan pengujian konflik otomatis pada sistem penjadwalan klinik gigi guna memastikan jadwal berurutan tanpa tumpang tindih diterima sedangkan jadwal bertumpuk ditolak. Pendekatan serupa diterapkan Arguelles et al. [16] melalui algoritma berbasis aturan untuk mencegah bentrok janji temu, sementara kajian optimasi penjadwalan di PLOS ONE oleh Zhang [17] merumuskan tiga batasan dasar alur kerja bertahap berupa ketergantungan urutan tugas, kapasitas sumber daya, dan jendela waktu. Meskipun demikian, aturan penjadwalan klinik atau janji temu berlaku pada layanan yang langsung tersedia kembali segera setelah sesi berakhir, sehingga belum menyertakan masa jeda pencucian seperti pada aset busana pengantin. Di sisi lain, ketergantungan pada peladen web sering menjadi hambatan bagi pelaku usaha mikro di daerah ketika sinyal internet di lokasi konsultasi tidak stabil. Penelitian Syah et al. [18] pada aplikasi kasir usaha mikro membuktikan bahwa arsitektur penyimpanan lokal utama (*offline-first*) mampu memproses transaksi lokal di bawah 0,1 detik tanpa menunggu jaringan, sementara kajian aplikasi jasa seluler oleh Mahzarena [19], Paramita dan Pernando [20], Putra et al. [21], serta perancangan antarmuka berpusat pada pengguna oleh Pradana et al. [22] menegaskan pentingnya kesederhanaan alur kerja operasional bagi pengguna non-teknis.

Berdasarkan telaah pustaka tersebut, teridentifikasi celah penelitian pada belum tersedianya sistem informasi mobile luring mandiri bagi WO skala mikro yang memadukan manajemen aset pada tingkat unit individual, alur konsultasi bertahap, serta mesin aturan pencegahan bentrok jadwal dan masa jeda pencucian busana secara terintegrasi. Sebagian besar sistem WO masih memerlukan koneksi internet aktif dan peladen terpusat [3]–[9], sedangkan implementasi arsitektur penyimpanan lokal mandiri baru banyak diuji pada transaksi kasir ritel [18] dan belum diadaptasi untuk penjadwalan kalender penyewaan aset fisik yang memiliki masa perawatan. Selain itu, penelitian pencatatan aset sewaan belum menggabungkan penguncian unit spesifik dengan validasi dua arah atas jadwal pencucian H+1 pasca-acara.

Untuk menjawab permasalahan operasional dan kesenjangan tersebut, penelitian ini mengembangkan aplikasi mobile pengelolaan jadwal dan inventaris pada Neng Tiara Make Up Dekorasi menggunakan kerangka kerja lintas platform Flutter berbasis Material Design 3 dan basis data lokal Hive (`wo_neng_tiara_box`). Aplikasi dirancang dengan alur operasional lima tahap mulai dari halaman beranda profil usaha, pemilihan katalog 16 koleksi baju pengantin, pemilihan katalog 18 set dekorasi pelaminan, pengisian jadwal acara, hingga catatan final transaksi. Penyimpanan draf pilihan katalog dan data pengantin dilakukan secara otomatis ke Hive agar data konsultasi tidak hilang saat aplikasi ditutup. Penegakan integritas jadwal diwujudkan melalui empat aturan bisnis deterministik, meliputi pencegahan bentrok harian tim penanggung jawab Tim A dan Tim B (`R-01`), penguncian ketersediaan unit inventaris pada hari pelaksanaan (`R-02`), pemberlakuan jeda pencucian H+1 dua arah khusus kategori baju (`R-03`), serta pengembalian status barang ke gudang setelah acara selesai (`R-04`).

Ruang lingkup penelitian dibatasi pada pengelolaan jadwal operasional dan inventaris internal pada Neng Tiara Make Up Dekorasi secara luring lokal pada perangkat, tanpa integrasi gerbang pembayaran daring maupun sinkronisasi awan multi-perangkat. Evaluasi perangkat lunak difokuskan pada verifikasi kebenaran fungsionalitas inti dan penegakan aturan bisnis menggunakan metode pengujian *Black-Box* tanpa penyebaran kuesioner responden. Kontribusi utama dari penelitian ini berupa rancangan dan implementasi nyata sistem reservasi aset WO berbasis Flutter dan Hive yang mampu beroperasi mandiri di lapangan serta membuktikan keterujian aturan bisnis pencegahan bentrok jadwal, tim pelaksana, dan masa perawatan busana secara terstruktur.

---

## 2. Metode Penelitian

Penelitian ini menggunakan pendekatan rekayasa perangkat lunak melalui studi kasus operasional pada usaha jasa *wedding organizer* (WO) Neng Tiara Make Up Dekorasi yang berlokasi di Dusun Bates, Desa Bancelok, Kecamatan Jrengik, Kabupaten Sampang, Madura. Unit analisis berfokus pada alur layanan konsultasi klien, pencatatan pemesanan jadwal acara, pengawasan ketersediaan aset fisik pada tingkat unit individual, serta pengendalian penugasan tim lapangan. Sumber data primer diperoleh melalui observasi alur operasional penyewaan dan inventarisasi aset aktual usaha yang mencakup 16 koleksi busana pengantin (`BJ-01` hingga `BJ-16`), 18 set dekorasi pelaminan (`DK-01` hingga `DK-18`), dua tim penanggung jawab lapangan yakni `Tim A (Budi)` dan `Tim B (Andi)`, serta aturan internal jeda pencucian busana satu hari pasca-acara. Data sekunder dikumpulkan melalui telaah 22 publikasi ilmiah yang relevan mengenai digitalisasi WO, pelacakan aset sewaan, penjadwalan berbasis aturan, arsitektur *offline-first*, serta manajemen waktu layanan pencucian [1]–[22].

Pelaksanaan penelitian disusun dalam empat tahapan berurutan yang saling terhubung, meliputi tahap analisis kebutuhan operasional, perancangan arsitektur sistem dan aturan bisnis, implementasi aplikasi mobile, serta pengujian fungsional *Black-Box*. Pada tahap pertama, alur layanan manual dipetakan untuk mengidentifikasi titik rawan kesalahan, khususnya pada konsultasi tatap muka di lokasi calon pengantin yang sering terkendala sinyal seluler dan berisiko menimbulkan kehilangan catatan pilihan klien. Tahap kedua merumuskan rancangan arsitektur perangkat lunak berprinsip penyimpanan luring mandiri (*offline-first*) sebagaimana prinsip ketahanan transaksi lokal pada studi Syah et al. [18], sekaligus merancang antarmuka bertahap yang sederhana bagi pengguna non-teknis sesuai pendekatan perancangan berpusat pada pengguna [22]. Tahap ketiga mengimplementasikan rancangan tersebut ke dalam kode program pada berkas `main.dart` menggunakan kerangka kerja Flutter (Dart SDK `^3.7.2`) dengan standar antarmuka Material Design 3 (`useMaterial3: true`), serta mengintegrasikan paket `hive` (`^2.2.3`) dan `hive_flutter` (`^1.1.0`). Tahap keempat memverifikasi perilaku fungsional sistem melalui eksekusi langsung seluruh skenario uji operasional pada aplikasi.

Dari sisi arsitektur data dan antarmuka, aplikasi menginisialisasi kotak penyimpanan lokal Hive bernama `wo_neng_tiara_box` secara asinkron di fungsi `main()` sebelum antarmuka dijalankan, sehingga proses pembacaan maupun penulisan data langsung tersimpan pada penyimpanan lokal perangkat tanpa peladen eksternal. Untuk mencegah hilangnya data pilihan klien ketika aplikasi ditutup atau disegarkan di tengah sesi konsultasi, sistem memisahkan penyimpanan draf konsultasi dan riwayat jadwal terkunci ke dalam lima kunci penyimpanan, yakni `selected_barang` untuk daftar kode inventaris terpilih, `draft_pengantin` yang terhubung pada *listener* kolom teks nama pengantin dan lokasi secara otomatis, `draft_tgl` untuk tanggal acara target (`YYYY-MM-DD`), `draft_pj` untuk tim penanggung jawab sementara, serta `jadwal_booking` untuk daftar transaksi pemesanan permanen. Alur interaksi pengguna dibagi menjadi lima halaman berurutan (`_halamanAktif` 0 sampai 4), mulai dari beranda identitas usaha (`_halamanWelcome`), katalog 16 busana pengantin, katalog 18 set dekorasi pelaminan (`_halamanKatalog`) yang dilengkapi dialog perbesaran foto (`InteractiveViewer` skala 0,8x hingga 3,5x), formulir pencatatan jadwal (`_halamanInputJadwal`), hingga halaman catatan final dan pelepasan status barang (`_halamanFinalCatatan`). Tata letak katalog dan formulir diatur menggunakan `LayoutBuilder` serta `FittedBox` agar jumlah kolom katalog otomatis menyesuaikan lebar layar—satu kolom pada layar sempit di bawah 560 piksel, dua kolom pada rentang 560–899 piksel, dan tiga kolom pada layar 900 piksel ke atas—sedangkan masukan tanggal dan pilihan tim disusun vertikal pada lebar di bawah 420 piksel guna mencegah *overflow* di layar telepon pintar.

Pengendalian bentrok jadwal dan perawatan aset dimodelkan melalui mesin aturan bisnis deterministik empat lapis di dalam fungsi `_cekStatusBarang()` dan `_simpanJadwal()`. Mengacu pada prinsip pencegahan pemesanan ganda dan penjadwalan berbasis batasan sumber daya [15]–[17], serta temuan waktu standar pencucian sekitar 29 jam 17 detik pada studi Sari et al. [2], seluruh transaksi berstatus aktif (selain `Selesai`) diperiksa secara otomatis sebelum katalog ditampilkan dan saat tombol `Simpan & Kunci Jadwal` ditekan. Khusus untuk kategori busana pengantin (`Baju`), Rule `R-03` melakukan pemeriksaan dua arah pada selisih satu hari guna menjamin jadwal yang sudah terpesan pada keesokan harinya tidak tertabrak pemesanan baru pada hari sebelumnya. Rincian spesifikasi keempat aturan bisnis tersebut disajikan pada Tabel 1.

**Tabel 1.** Rancangan Mesin Aturan Bisnis Pencegahan Bentrok Operasional (`R-01` s.d. `R-04`)

| Kode Aturan | Fokus Validasi | Cakupan Entitas | Mekanisme Logika dalam Sistem |
| :--- | :--- | :--- | :--- |
| `R-01` | Konflik jadwal tim penanggung jawab | `Tim A (Budi)` dan `Tim B (Andi)` | Menolak penyimpanan di `_simpanJadwal()` apabila tim terpilih sudah terikat pada jadwal aktif (`status != 'Selesai'`) di tanggal acara yang sama. |
| `R-02` | Konflik ketersediaan inventaris hari H | Seluruh 16 busana (`BJ`) dan 18 dekorasi (`DK`) | Menandai barang berstatus `Terpakai Hari H (R-02)` dan menonaktifkan tombol pilih di katalog jika ID barang telah tercantum pada jadwal aktif di `tglPilih`. |
| `R-03` | Jeda perawatan *laundry* H+1 dua arah | Khusus kategori `Baju` (`BJ-01`–`BJ-16`) | Menghitung otomatis `tgl_buffer = tgl_acara + 1 hari`. Menandai `Laundry H+1 (R-03)` jika `tgl_buffer == tglPilih` (cek maju) dan `Bentrok Jadwal Besok` jika `tgl_acara == tglBesok` (cek mundur). |
| `R-04` | Pengembalian barang ke gudang | Seluruh item dan tim PJ dalam satu transaksi | Menekan tombol `Selesai Acara / Kembali Gudang (R-04)` mengubah status transaksi menjadi `Selesai` di Hive, sehingga aset dan tim PJ kembali `Tersedia`. |

Untuk memastikan kesesuaian perilaku sistem terhadap kebutuhan operasional, pengujian perangkat lunak dilaksanakan menggunakan metode *Black-Box Testing* tanpa melibatkan penyebaran kuesioner ataupun pengukuran persepsi responden. Evaluasi memusatkan perhatian pada verifikasi fungsionalitas inti dari sisi masukan pengguna, respons antarmuka (notifikasi *SnackBar* dan perubahan badge status pada kartu katalog), serta ketepatan penolakan maupun penerimaan transaksi oleh aturan `R-01` hingga `R-04`. Kriteria keberhasilan pengujian ditetapkan berdasarkan kesesuaian 100% antara luaran aktual aplikasi yang terekam pada tangkapan layar pengujian dengan perilaku yang diharapkan pada setiap skenario uji. Daftar tujuh skenario pengujian *Black-Box* yang dirancang dan dijalankan pada aplikasi tercantum pada Tabel 2.

**Tabel 2.** Rancangan Skenario Pengujian *Black-Box* Fitur Operasional dan Aturan Bisnis

| No. | Skenario Pengujian | Kondisi / Masukan Uji | Hasil yang Diharapkan |
| :---: | :--- | :--- | :--- |
| 1 | Validasi konflik jadwal tim PJ (`R-01`) | Memilih tim `Tim A (Budi)` pada tanggal `2026-12-25` ketika tim tersebut sudah memiliki jadwal aktif pada tanggal yang sama. | Sistem menolak proses penyimpanan booking dan menampilkan pesan penolakan konflik Tim PJ (`R-01`). |
| 2 | Validasi konflik inventaris (`R-02`) | Membuka katalog baju pada tanggal acara `2026-12-25` yang sama dengan jadwal aktif item `BJ-01` dan `BJ-02`. | Kartu `BJ-01` dan `BJ-02` berstatus merah `Terpakai Hari H (R-02)` dengan tombol `Pilih Ini` dinonaktifkan. |
| 3 | Penerapan *laundry* H+1 (`R-03`) | Mengubah pemilih tanggal di katalog baju menjadi `2026-12-26` (H+1 dari jadwal aktif `2026-12-25`). | Item `BJ-01` dan `BJ-02` menampilkan status merah `Laundry H+1 (R-03)` dan tetap terkunci dari pemilihan. |
| 4 | Pengembalian barang ke gudang (`R-04`) | Menekan tombol hijau `Selesai Acara / Kembali Gudang (R-04)` pada transaksi aktif di halaman `4. Catatan` lalu memeriksa ulang katalog. | Status transaksi berubah menjadi `Selesai`, muncul pesan konfirmasi `R-04`, dan item `BJ-01` serta `BJ-02` kembali berstatus `Tersedia`. |
| 5 | Penyimpanan data booking | Mengisi nama pengantin, memilih tanggal, tim PJ, serta barang yang tersedia, lalu menekan `Simpan & Kunci Jadwal`. | Data booking tersimpan permanen ke Hive (`wo_neng_tiara_box`) dan tampil di halaman `4. Catatan`. |
| 6 | Penghapusan data booking | Menekan ikon hapus (tempat sampah) pada salah satu kartu jadwal di halaman `4. Catatan`. | Data booking terhapus dari daftar serta basis data Hive dan muncul notifikasi konfirmasi penghapusan. |
| 7 | Validasi *input* kosong | Menekan tombol `Simpan & Kunci Jadwal` pada halaman `3. Jadwal` saat kolom `Nama Pengantin & Lokasi Acara` masih kosong. | Sistem menolak penyimpanan dan memunculkan notifikasi peringatan agar nama pengantin dan lokasi acara diisi terlebih dahulu. |

---

## 3. Hasil dan Pembahasan

### 3.1. Implementasi Aplikasi Mobile dan Penyimpanan Lokal Hive

Implementasi sistem menghasilkan aplikasi mobile lintas perangkat Neng Tiara Dekorasi berbasis Flutter dan Material Design 3 yang beroperasi mandiri menggunakan penyimpanan lokal Hive (`wo_neng_tiara_box`). Pada halaman beranda, aplikasi menyajikan identitas usaha Neng Tiara Make Up Dekorasi secara terstruktur disertai tombol navigasi langsung menuju katalog busana pengantin. Seluruh 34 unit inventaris—terdiri atas 16 busana pengantin (`BJ-01` hingga `BJ-16`) dan 18 set dekorasi pelaminan (`DK-01` hingga `DK-18`)—ditampilkan bersama gambar masing-masing, kode unit, deskripsi ringkas, pemilih tanggal acara, serta tombol perbesaran foto melalui dialog `InteractiveViewer`. Melalui integrasi `_loadAllFromHive()`, `_saveDraftToHive()`, dan `_saveJadwalToHive()`, setiap pemilihan aset pada katalog, perubahan tanggal, pemilihan tim penanggung jawab, hingga pengetikan nama pengantin tersimpan langsung pada perangkat sehingga tetap terjaga ketika aplikasi ditutup atau peramban dimuat ulang.

### 3.2. Hasil Pengujian Fungsionalitas dan Aturan Bisnis (*Black-Box Testing*)

Seluruh tujuh skenario pada Tabel 2 dijalankan secara langsung pada aplikasi untuk mengamati kesesuaian antara masukan pengguna dan respons aktual sistem. Pada catatan awal pengujian (`TABEL PENGUJIAN.docx`), enam skenario langsung dinyatakan berhasil, sedangkan skenario pengembalian barang ke gudang (`R-04`) awalnya tercatat memerlukan verifikasi lanjutan karena baru teramati ketersediaan tombolnya. Verifikasi lanjutan kemudian dilaksanakan dan terekam secara lengkap melalui tangkapan layar eksekusi tombol `Selesai Acara / Kembali Gudang (R-04)` hingga pemeriksaan ulang status inventaris di katalog. Rangkuman hasil pengujian aktual seluruh skenario disajikan pada Tabel 3.

**Tabel 3.** Hasil Pengujian *Black-Box* Fitur Operasional dan Aturan Bisnis

| No. | Skenario Pengujian | Hasil Pengujian Aktual | Bukti Pengamatan | Status |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Validasi konflik jadwal tim PJ (`R-01`) | Input jadwal baru `maftah` pada tanggal `2026-12-25` dengan `Tim A (Budi)` ditolak karena `Tim A (Budi)` sudah bertugas pada transaksi `khoir` di tanggal tersebut; tampil notifikasi merah `DITOLAK (Rule R-01): Tim A (Budi) sudah bertugas di tanggal 2026-12-25!`. | `Gambar 1` | Berhasil |
| 2 | Validasi konflik inventaris (`R-02`) | Pada tanggal `2026-12-25`, kartu `BJ-01` dan `BJ-02` yang dipakai transaksi `khoir` menampilkan label merah `Terpakai Hari H (R-02)` dengan tombol `Pilih Ini` nonaktif, sedangkan `BJ-03` tetap berstatus `Tersedia`. | `Gambar 2` | Berhasil |
| 3 | Penerapan *laundry* H+1 (`R-03`) | Saat pemilih tanggal digeser ke `2026-12-26` (H+1 dari jadwal `2026-12-25`), kartu `BJ-01` dan `BJ-02` otomatis menampilkan label merah `Laundry H+1 (R-03)` dan tombol pemilihan tetap terkunci, sedangkan `BJ-03` tetap `Tersedia`. | `Gambar 3` | Berhasil |
| 4 | Pengembalian barang ke gudang (`R-04`) | Tombol hijau `Selesai Acara / Kembali Gudang (R-04)` pada transaksi `khoir` mengubah chip status menjadi `Selesai`, memunculkan notifikasi `Rule R-04 Aktif: Barang kembali ke gudang!`, dan mengembalikan `BJ-01` serta `BJ-02` ke status `Tersedia` pada `2026-12-26`. | `Gambar 4(a)` dan `Gambar 4(b)` | Berhasil |
| 5 | Penyimpanan data booking | Transaksi yang disimpan muncul secara terstruktur pada halaman `4. Catatan` (`khoir` dan `Mafthah & Andi`) lengkap dengan tanggal acara, tanggal `Laundry H+1 (R-03)`, tim PJ, dan rincian aset. | `Gambar 5` | Berhasil |
| 6 | Penghapusan data booking | Menekan ikon hapus pada kartu booking mengurangi daftar transaksi di halaman `4. Catatan` (dari 3 menjadi 2 catatan) dan menampilkan notifikasi jingga `Jadwal booking berhasil dihapus.`. | `Gambar 6` | Berhasil |
| 7 | Validasi *input* kosong | Menekan `Simpan & Kunci Jadwal` saat kolom `Nama Pengantin & Lokasi Acara` kosong ditolak dengan notifikasi jingga `Harap isi Nama Pengantin & Lokasi Acara!`. | `Gambar 7` | Berhasil |

![Pengujian Konflik Jadwal Tim Penanggung Jawab (R-01)](../Pengujian/Gambar%201.%20Pengujian%20Konflik%20Jadwal%20Tim%20Penanggung%20Jawab%20%28R-01%29.png)  
**Gambar 1.** Penolakan transaksi baru oleh Rule `R-01` ketika `Tim A (Budi)` sudah terjadwal pada `2026-12-25`.

![Pengujian Konflik Ketersediaan Inventaris (R-02)](../Pengujian/Gambar%203.%20Pengujian%20Konflik%20Ketersediaan%20Inventaris%20%28R-02%29.png)  
**Gambar 2.** Penguncian inventaris `BJ-01` dan `BJ-02` dengan label `Terpakai Hari H (R-02)` pada tanggal acara aktif.

![Pengujian Jeda Pencucian H+1 (R-03)](../Pengujian/LAUNDRY%20.png)  
**Gambar 3.** Pemberlakuan status `Laundry H+1 (R-03)` pada `BJ-01` dan `BJ-02` saat tanggal digeser ke `2026-12-26`.

![Pengujian Eksekusi Tombol Selesai Acara (R-04)](../Pengujian/SELESAI%20ACARA.png)  
**Gambar 4(a).** Perubahan status transaksi `khoir` menjadi `Selesai` beserta notifikasi aktivasi Rule `R-04`.

![Verifikasi Ketersediaan Inventaris Pasca Rule R-04](../Pengujian/Screenshot%202026-12-20%20132157.png)  
**Gambar 4(b).** Status `BJ-01` dan `BJ-02` kembali `Tersedia` setelah transaksi diselesaikan melalui Rule `R-04`.

![Pengujian Penyimpanan Data Booking pada Halaman Catatan](../Pengujian/LOCAL%20.png)  
**Gambar 5.** Daftar riwayat transaksi tersimpan pada penyimpanan lokal Hive di halaman `4. Catatan`.

![Pengujian Penghapusan Data Booking](../Pengujian/Hapus%20data%20booking.png)  
**Gambar 6.** Penghapusan transaksi pada halaman `4. Catatan` disertai notifikasi konfirmasi.

![Pengujian Validasi Input Kosong](../Pengujian/validasi%20input%20kosong.png)  
**Gambar 7.** Penolakan penyimpanan ketika kolom `Nama Pengantin & Lokasi Acara` masih kosong.

Pengamatan langsung pada Gambar 1 hingga Gambar 7 memperlihatkan bahwa seluruh aturan bisnis dan kendali antarmuka bekerja saling melengkapi untuk menjaga konsistensi operasional. Rule `R-01` pada Gambar 1 mencegah satu tim penanggung jawab ditugaskan pada dua lokasi berbeda di hari yang sama sebelum data masuk ke Hive. Pada tingkat inventaris, Rule `R-02` (Gambar 2) dan Rule `R-03` (Gambar 3) memblokir pemilihan ulang `BJ-01` dan `BJ-02` pada hari acara maupun hari berikutnya, sambil tetap membiarkan busana lain yang tidak terikat jadwal (`BJ-03`) tersedia untuk dipilih klien lain. Setelah tombol penyelesaian acara pada Gambar 4(a) dijalankan, sistem langsung melepaskan penguncian sehingga `BJ-01` dan `BJ-02` tampil hijau kembali pada Gambar 4(b). Sementara itu, Gambar 5 hingga Gambar 7 membuktikan bahwa persistensi riwayat transaksi pada Hive, penghapusan catatan booking, serta penolakan masukan nama pengantin kosong berjalan sesuai perilaku yang diharapkan.

### 3.3. Pembahasan Komparatif dan Keterbatasan Sistem

Dibandingkan penelitian sistem informasi WO sebelumnya yang umumnya bertumpu pada situs web daring dan peladen terpusat [3]–[7], [9], [11] atau aplikasi seluler yang tetap mensyaratkan koneksi internet [8], aplikasi yang dibangun pada penelitian ini mampu menjalankan pencatatan, validasi bentrok, dan penyimpanan riwayat booking secara luring mandiri di perangkat melalui kotak penyimpanan `wo_neng_tiara_box`. Pencapaian tersebut memperluas penerapan arsitektur *offline-first* yang sebelumnya divalidasi oleh Syah et al. [18] pada aplikasi kasir ritel menuju domain penjadwalan kalender penyewaan aset WO. Selain itu, penerapan aturan deterministik `R-01` hingga `R-04` menjawab keterbatasan studi penjadwalan klinik atau janji temu [15], [16] dengan menambahkan jeda perawatan H+1 khusus busana yang berlandaskan kebutuhan waktu proses pencucian pada studi Sari et al. [2], tanpa menghadirkan kerumitan konfigurasi berlebih bagi pengelola usaha skala mikro sebagaimana diingatkan pada literatur penjadwalan [1].

Dari sisi rancangan kode dan evaluasi, terdapat dua keterbatasan yang perlu dicatat secara terbuka. Pertama, karena seluruh data disimpan secara lokal pada masing-masing perangkat menggunakan Hive tanpa modul sinkronisasi awan, aplikasi ini ditujukan bagi pengelola tunggal atau perangkat operasional utama dan belum mendukung pencatatan bersamaan dari beberapa perangkat admin yang berbeda; risiko konflik sinkronisasi multi-perangkat tersebut juga menjadi catatan terbuka pada kajian arsitektur *offline-first* terdahulu [18]. Kedua, evaluasi dalam penelitian ini baru mencakup pengujian fungsional *Black-Box* terhadap tujuh skenario operasional utama dan belum menyertakan pengujian kegunaan berbasis kuesioner responden pengguna akhir maupun pengujian skenario cek mundur H-1 secara terpisah dalam dokumentasi uji.

---

## 4. Kesimpulan

Penelitian ini telah merancang, mengimplementasikan, dan menguji aplikasi mobile pengelolaan operasional *wedding organizer* untuk Neng Tiara Make Up Dekorasi menggunakan kerangka kerja Flutter, Material Design 3, serta basis data lokal Hive (`wo_neng_tiara_box`). Sistem mengintegrasikan katalog 16 busana pengantin (`BJ-01` sampai `BJ-16`) dan 18 set dekorasi pelaminan (`DK-01` sampai `DK-18`) ke dalam alur pencatatan lima tahap yang menyimpan draf konsultasi maupun riwayat transaksi secara permanen di perangkat. Berdasarkan hasil pengujian *Black-Box* pada tujuh skenario operasional, aplikasi berhasil memvalidasi kekosongan masukan, menyimpan dan menghapus catatan jadwal, menolak penugasan ganda tim penanggung jawab (`R-01`), mengunci inventaris pada hari pelaksanaan (`R-02`), memberlakukan jeda pencucian H+1 khusus busana (`R-03`), serta melepaskan kembali status ketersediaan barang setelah acara dinyatakan selesai (`R-04`).

Untuk pengembangan lanjutan, sistem dapat dilengkapi modul sinkronisasi hibrida luring-ke-awan agar pencatatan jadwal tetap aman ketika suatu saat usaha dikelola oleh lebih dari satu perangkat admin secara paralel. Selain itu, perlu dilakukan evaluasi lapangan terhadap pemilik serta staf Neng Tiara Make Up Dekorasi guna mengukur tingkat kemudahan penggunaan antarmuka dan mencatat waktu layanan konsultasi pada kondisi operasional nyata, beserta penambahan skenario uji otomatis untuk pemeriksaan mundur H-1 dan batas pergantian kalender.

---

## Ucapan Terima Kasih

Penulis menyampaikan terima kasih kepada pengelola Neng Tiara Make Up Dekorasi di Kecamatan Jrengik, Kabupaten Sampang, Madura, atas dukungan data operasional dan inventaris selama penyusunan penelitian ini, serta kepada Program Studi Teknik Informatika, Fakultas Teknik, Universitas Islam Madura atas bimbingan akademik yang diberikan.

---

## Daftar Pustaka

[1] “Reducing Scheduling Conflicts Using Machine Learning and Optimization Techniques,” in *2026 Eighth International Conference on Computational Intelligence and Communication Technologies (CCICT)*, 2026, doi: 10.23919/CCICTCPS00010.2026.00020.

[2] T. N. Sari, N. Arifiya, A. Nurfida, and R. Hermawan, “Penentuan Waktu Standar Pada Jasa Laundry Dry and Cleaning di PT XYZ,” *Jurnal Rekayasa Sistem Industri*, vol. 9, no. 1, 2023, doi: 10.33884/jrsi.v9i1.8148.

[3] R. Rachman, W. Wiguna, T. Arifin, and A. Solihat, “Sistem Informasi Manajemen Wedding Organizer Tema Adat Sunda Berbasis Web,” *Jurnal Responsif: Riset Sains dan Informatika*, vol. 5, no. 1, pp. 34–42, 2023, doi: 10.51977/jti.v5i1.960.

[4] Andini, “Sistem Informasi Manajemen Nazwa Wedding Organizer Berbasis Web,” *Jurnal Perangkat Lunak*, vol. 3, no. 3, pp. 124–135, 2021. [Online]. Available: https://jurnalftik.unisi.ac.id/index.php/jupel/article/download/1714/1042/

[5] M. Aman and Suroso, “Pengembangan Sistem Informasi Wedding Organizer Menggunakan Pendekatan Sistem Berorientasi Objek Pada CV Pesta,” *Jurnal Janitra Informatika dan Sistem Informasi*, vol. 1, no. 1, pp. 47–60, 2021, doi: 10.25008/janitra.v1i1.119.

[6] D. D. S. Fatimah and I. M. Faizal, “Rancang Bangun Sistem Informasi Wedding Organizer Berbasis Web Menggunakan Metode Unified Approach,” *Jurnal Algoritma*, vol. 18, no. 1, pp. 254–265, 2021, doi: 10.33364/algoritma/v.18-1.841.

[7] R. Wulandari, R. Setiawan, and A. Mulyani, “Perancangan Sistem Informasi Manajemen Wedding Organizer Online Menggunakan Scrum,” *Jurnal Algoritma*, vol. 16, no. 2, pp. 139–150, 2020, doi: 10.33364/algoritma/v.16-2.139.

[8] D. Handoko, “Rancang Bangun Sistem Booking Online Wedding Organizer Berbasis Mobile,” *CHAIN: Journal of Computer Technology, Computer Engineering, and Informatics*, vol. 2, no. 4, pp. 193–202, 2024, doi: 10.58602/chain.v2i4.152.

[9] Nuranisyah, Yulianto, and E. R. Putra, “Web-Based Information System for Rental and Asset Data Collection on Wedding Organizer using Laravel Framework,” *Tepian*, vol. 3, no. 3, pp. 132–138, 2022, doi: 10.51967/tepian.v3i3.741.

[10] P. N. Marasabessy, K. Falgenti, and A. T.W, “Perancangan Sistem Informasi Penyewaan Paket Pernikahan dan Resepsi di Yulizal Wedding Berbasis Java Netbeans,” *JUST IT: Jurnal Sistem Informasi, Teknologi Informasi dan Komputer*, vol. 11, no. 2, pp. 56–62, 2021, doi: 10.24853/justit.11.2.56-62.

[11] I. B. Marlina, D. H. N. I., and A. B. Syahputra, “Perancangan Sistem Informasi Pemesanan Wedding Organizer pada Sanggar Kemanten Berbasis Web,” *JURSIMA*, 2022.

[12] A. Choerudin, J. Windarta, and Sumardi, “Perancangan Sistem Informasi Peminjaman Alat dan Peralatan Laboratorium Berbasis RFID,” *Journal of Telecommunication, Electronics, and Control Engineering (JTECE)*, vol. 3, no. 1, pp. 41–47, 2021, doi: 10.20895/jtece.v3i1.251.

[13] S. Suwartiningsih and M. Mujito, “Rancangan Sistem Informasi Peminjaman Barang Pada Lipi Pusat Penelitian Ekonomi,” *Jurnal Mahasiswa Sistem Informasi (JMSI)*, vol. 3, no. 2, pp. 84–93, 2022, doi: 10.24127/jmsi.v3i2.2154.

[14] Syarli, M. Assidiq, and A. Mulya, “Sistem Informasi Peminjaman Kendaraan Dinas Berbasis Web,” in *Journal Peqguruang: Conference Series*, vol. 2, no. 1, p. 43, 2020, doi: 10.35329/jp.v2i1.1369.

[15] S. Z. Sunata and W. C. Wibowo, “Implementasi Automated Conflict Testing Untuk Mencegah Double Booking Pada Sistem Penjadwalan Klinik Gigi,” *Jurnal Media Computer Science*, vol. 5, no. 3, pp. 1139–1148, 2026, doi: 10.37676/jmcs.v5i3.11809.

[16] M. F. A. Arguelles, K. Z. Arsolon, K. M. Daban, A. Lualhati, J. V. Baustista, and E. Pineda, “FGM Track: A Web-Based Appointment and Payment System for Faye Gumabay-Magalona Dental Clinic using Rule-Based Algorithms and Integrated Data Analytics,” *International Journal of Research and Innovation in Applied Science (IJRIAS)*, vol. 10, no. 10, pp. 931–941, 2025, doi: 10.51584/IJRIAS.2025.1010000076.

[17] Y. Zhang, “Development of an integrated intelligent BIM-based model for multi-objective optimization in engineering assembly processes,” *PLOS ONE*, vol. 20, no. 11, p. e0333354, 2025, doi: 10.1371/journal.pone.0333354.

[18] R. F. Syah, A. Eviyanti, A. W. Azinar, and A. S. Fitrani, “Implementasi Arsitektur Offline-First dan Sinkronisasi Asinkron pada Aplikasi Point of Sale Multi-Outlet,” *JEKIN - Jurnal Teknik Informatika*, vol. 6, no. 3, 2026, doi: 10.58794/jekin.v6i3.2683.

[19] S. Mahzarena, “Implementasi Aplikasi Pemantauan dan Reservasi Layanan Laundry Self-Service Berbasis Mobile Menggunakan Metode Waterfall,” *Journal of Information System Research (JOSH)*, vol. 6, no. 2, 2024, doi: 10.47065/josh.v6i2.6377.

[20] M. Paramita and Y. Pernando, “Optimalisasi Pelayanan Laundry: Perancangan dan Pengembangan Aplikasi Mobile Android Easy Wash,” *Kajian Ilmiah Informatika dan Komputer (KLIK)*, vol. 4, no. 3, 2023, doi: 10.30865/klik.v4i3.1384.

[21] I. W. D. Putra, P. Satwika, and I. N. Y. Anggara, “Rancang Bangun Sistem Informasi Manajemen Laundry (Simadry),” *Jurnal Ilmiah Teknik Informatika dan Sistem Informasi (JITISI)*, vol. 12, 2023, doi: 10.36595/jitisi.v8i2.1212.

[22] A. T. Pradana, H. M. Az-Zahra, and N. H. Wardanai, “Perancangan Interaksi dan Antarmuka Pengguna Sistem Informasi Pelayanan Jasa Laundry menggunakan Pendekatan Human Centered Design,” *Jurnal Pengembangan Teknologi Informasi dan Ilmu Komputer*, vol. 6, no. 8, pp. 3864–3871, 2022. [Online]. Available: https://j-ptiik.ub.ac.id/index.php/j-ptiik/article/view/11465

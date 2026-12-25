# Discovery KKH & SK24J — AC Service

**Status:** BASELINE TERKUNCI UNTUK AUDIT  
**Persetujuan pembangunan:** BELUM DISETUJUI  
**Dokumen:** Discovery terpisah untuk aplikasi AC Service. Tidak mewarisi keputusan dari proyek ticketing lain.

> Dokumen ini mengunci keputusan Discovery yang telah dibahas sampai 25 Desember 2026. Penguncian berarti baseline tidak diubah selama Discovery Ticketing berlangsung. Perubahan hanya dilakukan jika pemilik produk mengoreksi hasil audit atau ditemukan pertentangan nyata dengan komitmen lain.

## 1. Batas proyek

- Discovery ini khusus aplikasi AC Service.
- Tidak ada ticket merging.
- Tidak ada Mobilization Batch/mobilisasi.
- Setiap tiket diklaim dan dikerjakan secara individual.
- Satu pengguna dapat mengklaim dan mengerjakan beberapa tiket secara bersamaan.
- Tidak ada batasan jumlah manpower yang dapat dicatat pada laporan/tiket.
- KKH hanya membatasi klaim tiket oleh pekerja yang bersangkutan dan pelaporan pekerjaan Unplanned Maintenance baru.
- KKH tidak membatasi penambahan manpower atau aktivitas tiket lain.
- Form KKH dan claim tiket wajib online.
- Offline hanya untuk melanjutkan/progres tiket yang sebelumnya telah di-claim secara online.

## 2. KKH dan SK24J — form dan siklus kerja

- KKH dan SK24J digabung dalam satu form lengkap.
- Setiap pekerja mengisi satu form untuk siklus kerja/shift yang berlaku.
- Label shift pertama: **Shift 1 (Nonshift)**.
- Konfigurasi jam shift bersifat global, diatur Admin pada setup awal dan tetap berlaku sampai diubah Admin.
- Tidak ada jadwal shift individual per pengguna.
- Jam shift global:
  - Shift 1 (Nonshift): 07:00–17:00.
  - Shift 2: 15:00–22:00.
  - Shift 3: 22:00–07:00.
- Form dapat diisi kapan saja sebelum shift atau selama shift, sebelum pekerja melakukan claim tiket atau melaporkan Unplanned Maintenance baru. Tidak ada batas maksimum waktu pengisian sebelum shift.
- Aturan kedaluwarsa mengikuti satu rangkaian shift kerja berkelanjutan, bukan semata-mata pergantian tanggal kalender.
- Form Shift 3 yang diisi sebelum/pada awal shift tetap berlaku sampai shift berakhir pukul 07:00 hari berikutnya; tidak wajib mengisi ulang pada pukul 00:00.
- Jika setelah batas tanggal 00:00 pekerja tidak memiliki KKH valid untuk rangkaian kerja yang berlaku, sistem menganggap pekerja tidak masuk kerja. Aturan ini tidak membatalkan validitas KKH Shift 3 yang sudah berlaku sampai pukul 07:00.
- Rekomendasi yang diadopsi sebagai default kerja: pengguna memilih shift yang sedang dijalani saat mengisi form, karena jadwal individual tidak tersedia. Perlu dikonfirmasi saat audit final.

## 3. Isi KKH

- Waktu mulai tidur diisi manual.
- Waktu terakhir bangun diisi manual.
- Lima pertanyaan kualitas tidur.
- Lima pertanyaan kondisi fisik.
- Lima pertanyaan kesiapan mental.
- Agility test selama satu menit; pola berubah pada setiap pengisian.

**Usulan teknis, belum dikonfirmasi secara eksplisit:** total durasi tidur dihitung otomatis dari waktu mulai tidur dan waktu bangun, bukan dimasukkan manual.

## 4. Isi SK24J

- Jumlah jam kerja sebelumnya diisi manual.
- Jumlah jam tidur diperoleh otomatis dari data KKH.
- Lima pertanyaan mengenai aktivitas setelah selesai bekerja sampai sebelum tidur.

## 5. Pertanyaan dan pilihan jawaban — rancangan awal

Semua pertanyaan wajib dijawab dan berbentuk pilihan; pekerja tidak mengisi jawaban bebas. Admin dapat mengatur tipe pertanyaan, teks pertanyaan, pilihan jawaban, dan bobot tanpa perubahan kode.

Rancangan pertanyaan berikut merupakan rekomendasi awal, bukan persetujuan final atas redaksi:

### Kualitas tidur
1. Kualitas tidur: sangat nyenyak / cukup / buruk / sangat buruk.
2. Terbangun saat tidur: tidak pernah / satu kali / 2–3 kali / lebih dari 3 kali.
3. Kesegaran saat bangun: sangat segar / cukup segar / kurang segar / tidak segar.
4. Kesulitan mulai tidur: tidak ada / ringan / sedang / berat.
5. Rasa kantuk saat ini: tidak ada / ringan / mengantuk / sangat mengantuk.

### Kondisi fisik
1. Kelelahan tubuh: tidak ada / ringan / sedang / berat.
2. Nyeri atau pegal: tidak ada / ringan / sedang / berat.
3. Pusing atau sakit kepala: tidak ada / ringan / sedang / berat.
4. Gangguan kesehatan saat ini: tidak ada / ringan / sedang / berat.
5. Kemampuan melakukan pekerjaan fisik: sangat mampu / mampu / kurang mampu / tidak mampu.

### Kesiapan mental
1. Fokus: sangat fokus / fokus / kurang fokus / tidak fokus.
2. Tekanan mental: tidak ada / ringan / sedang / berat.
3. Ketenangan emosi: sangat tenang / cukup tenang / kurang tenang / tidak tenang.
4. Mudah terdistraksi: tidak / sedikit / sering / sangat sering.
5. Kesiapan mengikuti prosedur keselamatan: sangat siap / siap / kurang siap / tidak siap.

### Aktivitas setelah bekerja (SK24J)
1. Pekerjaan tambahan setelah pekerjaan utama: tidak ada / kurang dari 2 jam / 2–4 jam / lebih dari 4 jam.
2. Aktivitas fisik berat: tidak ada / ringan / sedang / berat.
3. Konsumsi kafein: tidak ada / satu kali / dua kali / lebih dari dua kali.
4. Alkohol atau zat yang memengaruhi kesadaran: tidak / ya.
5. Istirahat terganggu aktivitas lain: tidak / sedikit / sering / sangat sering.

## 6. Skor kesiapan dan bobot

Bobot yang telah disetujui:
- Durasi tidur: 30%.
- Pertanyaan KKH (kualitas tidur, fisik, mental): 25%.
- Pertanyaan aktivitas SK24J: 15%.
- Agility test: 30%.
- Total: 100%.

Formula:
`S = (T × 0.30) + (K × 0.25) + (A × 0.15) + (G × 0.30)`

Setiap komponen dinormalisasi ke skala 0–100:
- T = skor durasi tidur.
- K = skor pertanyaan KKH.
- A = skor aktivitas SK24J.
- G = skor agility test.

Konfigurasi Admin dirancang dapat mengubah:
- Pertanyaan dan tipe pertanyaan.
- Pilihan jawaban.
- Bobot pertanyaan dan jawaban.
- Bobot komponen.
- Ambang batas kesiapan.
- Pola agility dan ambang kelulusannya.

Validasi konfigurasi:
- Total bobot komponen harus 100%.
- Setiap perubahan konfigurasi menghasilkan versi baru.
- Riwayat hasil tetap merujuk versi konfigurasi yang digunakan ketika penilaian dilakukan.
- Perubahan mencatat pelaku, waktu, dan alasan.

**Belum disetujui sebagai angka final:** rekomendasi awal skor 80–100 = Ready to Work dan di bawah 80 = Not Ready to Work. Ambang dapat diatur Admin.

## 7. Agility test

Keputusan:
- Wajib setiap pengisian KKH.
- Durasi satu menit.
- Pola berubah pada setiap pengisian.
- Jika tes pertama lulus, lanjut ke pertanyaan KKH tanpa retest.
- Jika tes pertama gagal, boleh satu kali retest.
- Tidak ada pengulangan setelah tes kedua.
- Jika retest dilakukan, hasil terakhir menjadi hasil yang digunakan.
- Hasil pertama tidak disimpan sebagai hasil penilaian final; diperlukan state sementara untuk menentukan apakah retest diperlukan.

Rancangan awal yang direkomendasikan:
- Tes respons visual sederhana dengan 20 stimulus acak.
- Pengguna memilih simbol/arah yang cocok dari pilihan.
- Setiap jawaban benar bernilai 5 poin, maksimum 100.
- Ambang awal lulus 80.
- Pola diacak dari bank soal dengan tingkat kesulitan setara.

Angka 20 stimulus, 5 poin per jawaban, dan ambang 80 adalah rekomendasi awal, belum disetujui sebagai parameter final. Tes ini mengukur respons visual dan pemilihan simbol, bukan seluruh aspek kelincahan fisik.

## 8. Validasi KKH

Setiap pengiriman KKH wajib divalidasi, termasuk jika skor menyatakan Ready to Work.

Validator:
- Tidak wajib memiliki akun resmi sistem.
- Nama validator diisi manual.
- Hubungan dengan pekerja: keluarga atau kerabat.
- Wajib memberikan pernyataan tertulis, foto live, dan tanda tangan digital.
- Satu validator dapat memvalidasi beberapa pekerja.
- Validasi dapat dilakukan dengan menyerahkan ponsel pekerja kepada validator atau melalui tautan validasi yang terkait dengan satu pengiriman KKH.
- Admin dapat mengambil alih proses validasi.
- Identitas validator dan Admin yang mengambil alih dicatat terpisah.

Keputusan:
- Ketiga bukti (pernyataan, foto live, tanda tangan digital) tetap wajib.
- Jika validasi belum selesai sampai akhir rangkaian shift, status menjadi **Overdue Validation**.
- Overdue hanya dicatat; tidak ada pemblokiran atau tindakan otomatis lanjutan. Tindak lanjut dilakukan perusahaan secara offline dan dicatat Admin di sistem.

Rekomendasi teknis yang belum dikonfirmasi:
- Tautan validasi hanya dapat digunakan sekali dan kedaluwarsa pada akhir rangkaian shift.
- Penerbitan tautan baru membatalkan tautan lama yang belum digunakan.
- Admin mencatat bukti yang benar-benar tersedia dan tidak mengatasnamakan validator.
- Validator hanya melihat informasi minimum yang diperlukan, bukan seluruh jawaban KKH.

## 9. Follow-up status belum siap

- Sistem mengevaluasi hasil KKH dan agility secara otomatis.
- Jika memenuhi ambang: Ready to Work.
- Jika tidak memenuhi ambang: Not Ready to Work.
- Admin atau Supervisor melakukan follow-up secara offline.
- Aplikasi hanya mencatat hasil follow-up offline dan status baru; bukan melakukan asesmen follow-up online.
- Follow-up mencatat catatan, status terbaru, pelaku, waktu, dan alasan.
- Beberapa follow-up dapat dicatat; catatan lama tidak ditimpa.
- Alur status:
  1. Not Ready to Work.
  2. Admin/Supervisor mencatat follow-up dan memilih Ready to Work atau Must Rest.
  3. Jika Must Rest, dapat dilakukan follow-up berikutnya dan status dipilih Ready to Work atau Prohibited from Working.
- Hanya Admin yang boleh mengubah status dari Prohibited from Working.
- Admin boleh mengubah Prohibited from Working menjadi Ready to Work dengan catatan wajib.
- Tidak diperlukan field durasi istirahat.
- Jika status diubah menjadi Ready to Work, pekerja dapat claim tiket tanpa mengulang KKH selama KKH masih valid untuk rangkaian shift yang sama.
- Jika ada konflik antara follow-up Admin di perangkat lain dan data perangkat pengguna, keputusan/status Admin menjadi otoritatif. Data konflik lama tidak boleh menimpa hasil Admin; jejak audit tetap disimpan.

## 10. Dampak status kesiapan terhadap ticketing

Keputusan eksplisit:
- Tiket yang sudah di-claim tetap dapat dikerjakan walaupun pekerja kemudian dinyatakan belum siap; kecuali Admin melepaskan tiket tersebut.
- Pekerja tetap boleh dicatat sebagai manpower pada tiket lain tanpa pembatasan.
- Pekerjaan Unplanned Maintenance yang sedang berlangsung tetap dapat diselesaikan.
- Pekerja yang belum siap tidak boleh melaporkan pekerjaan Unplanned Maintenance baru.
- Status belum siap/tidak boleh bekerja tidak otomatis membatalkan tiket, menghentikan pekerjaan berjalan, atau melarang pencatatan manpower.
- Admin dapat melepaskan tiket yang sudah di-claim.

## 11. Audit dan riwayat

- Setiap pengiriman KKH disimpan permanen.
- Jawaban asli KKH tidak dapat diubah.
- Koreksi hanya dapat ditambahkan sebagai catatan manual tambahan.
- Perubahan status dan follow-up mencatat pelaku, waktu, dan alasan.
- Riwayat lama mempertahankan versi konfigurasi yang digunakan saat penilaian.
- Rekomendasi yang telah diterima: pekerja melihat riwayat sendiri; Supervisor melihat pekerja dalam tanggung jawabnya; Admin melihat seluruh data.

## 12. Dashboard utama

Tidak ada dashboard KKH khusus. KKH & SK24J ditampilkan sebagai bagian dashboard utama aplikasi.

Indikator:
1. Jumlah pengisian KKH & SK24J: Ready to Work vs Not Ready / Prohibited from Working.
2. Jumlah tiket keseluruhan: Closed vs Open.
3. Mean Time to Repair (MTTR): rata-rata waktu pengerjaan tiket.
4. Mean Time Between Failure (MTBF): rata-rata waktu dari unit selesai diperbaiki sampai breakdown kembali.
5. Jumlah penggunaan part.
6. Filter periode.

Kebutuhan data untuk perhitungan:
- MTTR: waktu mulai pengerjaan dan waktu pekerjaan selesai/closed. Definisi yang ditetapkan adalah rata-rata durasi pengerjaan, bukan waktu antre/menunggu.
- MTBF: identitas unit, waktu penyelesaian perbaikan, dan waktu breakdown berikutnya pada unit yang sama. Interval belum lengkap tidak dihitung sebagai interval MTBF.
- Part: nama/kode part, jumlah, dan relasi ke tiket/pekerjaan.

## 13. Hal yang masih perlu audit/konfirmasi

Item berikut bukan keputusan final dan tidak boleh dianggap telah disetujui:
- Apakah pekerja memilih shift saat mengisi KKH.
- Apakah durasi tidur dihitung otomatis dari waktu mulai tidur dan waktu bangun.
- Ambang Ready to Work dan pemetaan skor jawaban.
- Detail jumlah stimulus, skor, dan ambang agility test.
- Masa berlaku, penggunaan ulang, dan pembatalan tautan validasi.
- Cara Admin merekam bukti ketika mengambil alih validasi.
- Batas informasi KKH yang dapat dilihat validator.
- Redaksi final pertanyaan dan pilihan jawaban.
- Rekomendasi dashboard/akses riwayat yang belum dikonfirmasi secara eksplisit.

## 14. Gerbang persetujuan

- Dokumen ini adalah baseline Discovery yang dikunci untuk audit.
- Dokumen ini bukan persetujuan final untuk mulai membangun arsitektur atau aplikasi.
- Arsitektur belum boleh dimulai sebelum audit dan persetujuan pemilik produk.
- Discovery Ticketing dikelola dalam dokumen terpisah.
- Perubahan pada baseline ini harus dicatat sebagai revisi, bukan diam-diam mengubah keputusan terdahulu.

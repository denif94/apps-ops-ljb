# PRD — Aplikasi AC Service

**Versi:** 0.1.0  
**Tanggal:** 26 Desember 2026  
**Status:** DRAFT — BELUM DISETUJUI  
**Tahap:** Discovery & Requirements  
**Repository:** denif94/apps-ops-ljb  
**Ruang lingkup:** Aplikasi AC Service saja

> Dokumen ini merangkum keputusan Discovery yang telah disampaikan pemilik produk. Dokumen sudah disimpan untuk audit, tetapi belum merupakan persetujuan final untuk memulai Architecture atau Development. Item berlabel NEEDS CONFIRMATION tidak boleh diperlakukan sebagai keputusan yang sudah disetujui.

---

## 1. Problem Statement

Operasional layanan AC membutuhkan pencatatan terpusat untuk Planned Maintenance dan Unplanned Maintenance, mulai dari antrean pekerjaan, pelaksanaan, dokumentasi, penggunaan suku cadang, status Pending, hingga penutupan tiket.

Pencatatan perlu terhubung dengan Master Data Unit agar riwayat perbaikan, HM, MTTR, MTBF berbasis HM, dan penggunaan suku cadang dapat dianalisis. Sistem juga perlu menyediakan konfigurasi checklist dan alasan Pending yang dapat dikelola Admin tanpa perubahan kode.

Proses saat ini dan masalah terukur belum didokumentasikan secara rinci. Karena itu, PRD ini menetapkan proses target berdasarkan keputusan pemilik produk, bukan mengasumsikan kondisi operasional yang belum dijelaskan.

## 2. Goals

1. Menyatukan pencatatan Planned Maintenance dan Unplanned Maintenance dalam satu alur formulir pekerjaan.
2. Menyediakan antrean tiket Planned Maintenance yang dapat di-claim oleh semua role.
3. Menyediakan pembuatan dan pengerjaan Unplanned Maintenance secara langsung tanpa claim awal.
4. Menyimpan riwayat tiket Closed per unit sebagai sumber perhitungan MTTR, MTBF berbasis HM, dan penggunaan part.
5. Menyediakan dokumentasi wajib sebelum, selama, dan setelah pekerjaan.
6. Memungkinkan Admin mengelola checklist, item wajib/opsional, alasan Pending, dan konfigurasi terkait.
7. Menyediakan dashboard dan laporan yang dapat difilter berdasarkan periode serta diekspor ke Excel dan PDF.
8. Menyediakan riwayat perubahan untuk audit operasional, dengan pengecualian penghapusan permanen tiket sesuai kebijakan pemilik produk.

## 3. Non-Goals

Fitur berikut tidak termasuk dalam ruang lingkup Discovery AC Service ini:

- Ticket merging.
- Mobilization Batch atau proses mobilisasi.
- Penggabungan beberapa tiket menjadi satu pekerjaan.
- Akun Customer/PIC untuk membuat atau memantau tiket.
- Pembatasan akses tiket berdasarkan lokasi.
- Penjadwalan pekerjaan dan tanggal rencana pekerjaan.
- Prioritas tiket dan SLA.
- Proses verifikasi Supervisor sebelum penutupan.
- Pembukaan kembali tiket Closed.
- Master Data AC terpisah dari Master Data Unit.
- Penetapan teknologi, database, hosting, atau penyedia layanan sebelum tahap Architecture.

## 4. Users and Roles

### 4.1 Role

| Role | Hak utama yang telah ditetapkan |
|---|---|
| Admin | Membuat Planned Maintenance dan Unplanned Maintenance; claim tiket; mengelola konfigurasi, checklist, alasan Pending, Master Data Unit dan suku cadang; membatalkan tiket; mengoreksi data tiket/pekerjaan; mengubah manpower setelah tiket Closed; menghapus tiket secara permanen setelah pencatatan offline; memiliki hak mutlak untuk menutup seluruh tiket. |
| Supervisor | Membuat Unplanned Maintenance; claim tiket Planned; mengerjakan tiket; menerima notifikasi; wajib mengisi KKH. |
| Technician | Membuat Unplanned Maintenance; claim tiket Planned; mengerjakan tiket; menerima notifikasi; wajib mengisi KKH. |

Semua role dapat mengakses tiket lintas lokasi. Tidak ada pembatasan data berdasarkan lokasi.

### 4.2 Customer/User

- Tidak ada akun Customer/PIC.
- Field bernama **User** diisi manual pada tiket.
- Nilai User tidak harus dicocokkan dengan Customer pada Master Data Unit.
- Pelapor merupakan field terpisah dan diisi manual.

## 5. Proposed Workflow

### 5.1 Planned Maintenance

1. Admin membuat tiket Planned Maintenance.
2. Sistem membuat nomor tiket otomatis.
3. Admin memilih nomor unit dari Master Data Unit.
4. Tiket masuk ke daftar antrean.
5. Admin, Supervisor, atau Technician dapat claim tiket dari antrean.
6. Pekerjaan dilakukan menggunakan formulir pekerjaan bersama.
7. Foto wajib diunggah pada tahap sebelum, selama, dan setelah pekerjaan.
8. Pada tahap akhir sebelum Close, claimer mencatat daftar manpower yang benar-benar mengerjakan tiket. Tidak ada pencatatan manpower saat mulai atau di tengah pekerjaan.
9. Claimer melengkapi catatan akhir, checklist, part, dan dokumentasi tambahan jika diperlukan.
10. Admin menutup tiket. Hak penutupan tiket merupakan kewenangan mutlak Admin. Tidak ada tahap verifikasi Supervisor.

### 5.2 Unplanned Maintenance

1. Admin, Supervisor, atau Technician memilih tombol **Unplanned Maintenance** yang tersedia di atas daftar antrean tiket.
2. Pengguna langsung mengisi formulir pekerjaan yang sama dengan Planned Maintenance.
3. Tidak ada claim awal dan tidak perlu mengambil tiket dari antrean.
4. Tiket memiliki atribut jenis Unplanned Maintenance.
5. Pelaksanaan, checklist, foto, part, dan catatan mengikuti aturan formulir pekerjaan bersama.
6. Manpower dicatat pada tahap akhir sebelum tiket ditutup oleh Admin.

Unplanned Maintenance tidak melalui claim awal. Pengguna yang memulai pekerjaan mencatat daftar manpower pada tahap akhir. Hak menutup tiket tetap mutlak pada Admin.

### 5.3 Pending

1. Tiket dapat diubah menjadi Pending dengan memilih alasan dari daftar yang dikelola Admin; pilihan Other tersedia.
2. Tiket Pending kembali ke antrean dan tetap memiliki atribut Pending serta alasan Pending.
3. Setiap tiket hanya boleh berstatus Pending satu kali.
4. Setelah di-claim kembali, pekerjaan harus dimulai ulang dari awal.
5. Tiket yang sudah pernah Pending tidak boleh kembali Pending.
6. Riwayat pengerjaan sebelumnya tetap menjadi riwayat tiket yang sama.

### 5.4 Closed dan Cancelled

- Tiket Closed tampil pada daftar Closed dan menampilkan atribut Planned atau Unplanned.
- Tiket Closed tidak dapat dibuka kembali.
- Hak menutup Planned maupun Unplanned Maintenance hanya dimiliki Admin.
- Pembatalan hanya dapat dilakukan Admin dan wajib disertai catatan alasan.
- Pembatalan berbeda dari penghapusan permanen.
- Penghapusan permanen hanya dilakukan Admin setelah Admin membuat pencatatan manual secara offline. Tidak ada soft delete dan tidak ada pemulihan dari aplikasi setelah penghapusan permanen.
- Tiket yang dihapus secara permanen tidak lagi menjadi sumber perhitungan dashboard, MTTR, MTBF, atau laporan operasional.

## 6. Functional Requirements

### 6.1 Ticket creation and identity

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Sistem menghasilkan nomor tiket secara otomatis. | Must |
| FR-002 | Satu tiket hanya terkait dengan satu nomor unit. | Must |
| FR-003 | Nomor unit dipilih dari Master Data Unit yang dikelola Admin. | Must |
| FR-004 | Field User diisi manual. | Must |
| FR-005 | Field lokasi kerja diisi manual dan bukan pilihan dari daftar lokasi tetap. | Must |
| FR-006 | Tanggal tiket dibuat otomatis oleh sistem. | Must |
| FR-007 | Field Pelapor diisi manual. | Must |
| FR-008 | Nomor WO bersifat opsional dan diisi manual. | Should |
| FR-009 | Tidak ada field tanggal rencana pekerjaan. | Must |
| FR-010 | Sistem menyimpan atribut jenis tiket Planned atau Unplanned untuk kebutuhan daftar Closed, laporan, dan analitik. | Must |
| FR-011 | Tidak ada field identitas AC terpisah; tiket terhubung ke Master Data Unit. | Must |

### 6.2 Claim and work execution

| ID | Requirement | Priority |
|---|---|---|
| FR-012 | Semua role (Admin, Supervisor, Technician) dapat claim tiket Planned dari antrean. | Must |
| FR-013 | Unplanned Maintenance dibuat melalui tombol khusus di atas daftar antrean dan tidak memerlukan claim awal. | Must |
| FR-014 | Planned dan Unplanned menggunakan formulir pekerjaan yang sama. | Must |
| FR-015 | Semua role dapat mengerjakan tiket sendiri atau bersama role lain. | Must |
| FR-016 | Tidak ada pencatatan manpower pada saat mulai atau di tengah pekerjaan. | Must |
| FR-017 | Pada tahap akhir sebelum Close, claimer mencatat siapa saja yang mengerjakan tiket. | Must |
| FR-018 | Setelah tiket Closed, perubahan manpower hanya dapat dilakukan Admin. | Must |
| FR-019 | Sistem tidak mewajibkan persetujuan Supervisor untuk memulai atau menyelesaikan pekerjaan. | Must |
| FR-020 | Tidak ada tahap verifikasi Supervisor sebelum tiket Closed. | Must |

### 6.3 Forms, checklist, notes, and photos

| ID | Requirement | Priority |
|---|---|---|
| FR-021 | Admin mengelola daftar checklist pada konfigurasi awal dan dapat mengubahnya kapan saja melalui sistem. | Must |
| FR-022 | Admin menentukan setiap item checklist sebagai wajib atau opsional. | Must |
| FR-023 | Item checklist wajib harus dipenuhi untuk menyelesaikan tiket; item opsional boleh tidak dicentang. | Must |
| FR-024 | Technician/Supervisor/Admin dapat menambahkan catatan pekerjaan bebas secara opsional di luar checklist. | Should |
| FR-025 | Catatan informasi tiket (catatan awal) dan catatan pekerjaan (informasi tambahan sebelum submit/Close) disimpan sebagai bagian yang berbeda. | Must |
| FR-026 | Tepat satu foto wajib diunggah pada tahap sebelum pekerjaan. | Must |
| FR-027 | Tepat satu foto wajib diunggah pada tahap selama pekerjaan. | Must |
| FR-028 | Tepat satu foto wajib diunggah pada tahap setelah pekerjaan. | Must |
| FR-029 | Maksimal tiga foto dokumentasi tambahan opsional dapat ditambahkan pada tahap akhir sebelum Close. | Must |
| FR-030 | Catatan troubleshooting wajib tersedia pada penyelesaian tiket. | Must |
| FR-031 | Catatan action wajib tersedia pada penyelesaian tiket. | Must |
| FR-032 | Keterangan Pending wajib tersedia apabila tiket berstatus Pending. | Must |

### 6.4 Parts and inventory

| ID | Requirement | Priority |
|---|---|---|
| FR-033 | Semua penggunaan suku cadang wajib dicatat pada tiket. | Must |
| FR-034 | Nama dan kode suku cadang dipilih dari Master Data Suku Cadang; opsi Other tersedia. | Must |
| FR-035 | Jumlah diinput manual. | Must |
| FR-036 | Satuan mengikuti item suku cadang yang dipilih. | Must |
| FR-037 | Kondisi suku cadang diinput manual. | Must |
| FR-038 | Foto diperlukan jika terjadi penggantian suku cadang. | Must |
| FR-039 | Sistem mengelola inventaris/stok, bukan hanya mencatat pemakaian. | Must |
| FR-040 | Catatan part yang diinput manual masuk ke daftar verifikasi Admin. | Must |
| FR-041 | Admin memutuskan apakah catatan part manual menjadi item inventaris tetap atau digunakan untuk memperbaiki keterangan part yang sudah ada. | Must |
| FR-042 | Jika checklist menyatakan terjadi penggantian suku cadang, catatan penggunaan/penggantian part wajib dilengkapi. | Must |
| FR-042A | Admin melakukan penerimaan dan penyesuaian inventaris secara manual; sistem mencatat nama part, kode part, tanggal, dan jumlah perubahan stok positif/negatif. | Must |

### 6.5 Pending, closure, cancellation, and deletion

| ID | Requirement | Priority |
|---|---|---|
| FR-043 | Admin mengelola daftar alasan Pending; pilihan Other tersedia. | Must |
| FR-044 | Tiket Pending kembali ke antrean dengan atribut dan alasan Pending yang terlihat. | Must |
| FR-045 | Claim ulang tiket Pending memulai ulang proses pekerjaan dari awal. | Must |
| FR-046 | Hanya Admin yang dapat menutup tiket setelah seluruh persyaratan penyelesaian dipenuhi. | Must |
| FR-047 | Tiket Closed tidak dapat dibuka kembali. | Must |
| FR-048 | Hanya Admin yang dapat membatalkan tiket dan Admin wajib mengisi alasan pembatalan. | Must |
| FR-049 | Hanya Admin yang dapat menghapus tiket secara permanen. | Must |
| FR-050 | Sebelum penghapusan permanen, Admin wajib membuat pencatatan manual secara offline. | Must |
| FR-051 | Sistem tidak menggunakan soft delete atau fitur pemulihan tiket yang telah dihapus permanen. | Must |
| FR-052 | Tiket yang dihapus permanen dikeluarkan dari sumber data operasional dan perhitungan laporan/MTBF. | Must |

### 6.6 Editing, audit, and configuration

| ID | Requirement | Priority |
|---|---|---|
| FR-053 | Pembuat tiket dapat mengedit informasi tiket yang dibuatnya sesuai hak akses. | Must |
| FR-054 | Admin dapat mengoreksi seluruh informasi tiket dan pekerjaan melalui sistem/database. | Must |
| FR-055 | Perubahan tiket, status, manpower, catatan, checklist, dan penggunaan part memiliki riwayat perubahan. | Must |
| FR-056 | Admin dapat mengelola checklist, item wajib/opsional, alasan Pending, dan konfigurasi terkait tanpa perubahan kode. | Must |
| FR-057 | Setiap perubahan konfigurasi memiliki versi dan riwayat perubahan. | Must |
| FR-058 | Riwayat perubahan konfigurasi mencatat pelaku, waktu, dan alasan perubahan. | Must |

### 6.7 Notifications and reports

| ID | Requirement | Priority |
|---|---|---|
| FR-059 | Sistem mengirim notifikasi in-app ketika tiket baru dibuat. | Must |
| FR-060 | Sistem mengirim notifikasi in-app ketika tiket menjadi Pending. | Must |
| FR-061 | Sistem mengirim notifikasi in-app ketika tiket Closed. | Must |
| FR-062 | Notifikasi untuk ketiga peristiwa tersebut dikirim kepada semua role: Admin, Supervisor, dan Technician. | Must |
| FR-063 | Tidak ada notifikasi email atau WhatsApp pada ruang lingkup saat ini. | Must |
| FR-064 | Laporan dapat diekspor ke Excel dan PDF. | Must |
| FR-065 | Filter laporan menggunakan periode. | Must |
| FR-066 | Dashboard tidak memiliki halaman khusus KKH; metrik KKH/SK24J menjadi bagian dashboard utama. | Must |

### 6.8 Dashboard and operational metrics

| ID | Requirement | Priority |
|---|---|---|
| FR-067 | Dashboard menampilkan jumlah KKH/SK24J berdasarkan Ready to Work, Not Ready, dan Prohibited from Working. | Must |
| FR-068 | Dashboard menampilkan jumlah tiket Closed dan Open. | Must |
| FR-069 | Dashboard menampilkan MTTR sebagai rata-rata durasi pengerjaan, bukan waktu antre/menunggu. | Must |
| FR-070 | Dashboard menampilkan MTBF berbasis HM per unit. | Must |
| FR-071 | Dashboard menampilkan jumlah penggunaan suku cadang. | Must |
| FR-072 | Dashboard menyediakan filter periode. | Must |
| FR-073 | Sistem menyimpan riwayat seluruh tiket Closed sebagai sumber data analitik per unit. | Must |
| FR-074 | HM saat tiket dibuat dan saat tiket diselesaikan diinput serta divalidasi secara manual oleh Admin; sistem tidak menghitung HM otomatis. | Must |

## 7. Business Rules

### 7.1 Ticket type

- Hanya ada dua atribut jenis tiket: Planned Maintenance dan Unplanned Maintenance.
- Planned Maintenance dibuat oleh Admin.
- Unplanned Maintenance dapat dibuat oleh semua role.
- Planned Maintenance harus di-claim dari antrean sebelum pekerjaan.
- Unplanned Maintenance langsung masuk ke alur pekerjaan tanpa claim awal.
- Istilah Urgent bukan jenis pekerjaan dan tidak digunakan sebagai kategori tiket.

### 7.2 Work and manpower

- Semua role dapat claim Planned Maintenance.
- Tidak ada pembatasan akses berdasarkan lokasi.
- Tidak ada pencatatan manpower saat mulai atau di tengah pekerjaan.
- Manpower dicatat satu kali pada tahap akhir sebagai daftar siapa saja yang mengerjakan tiket.
- Untuk Planned Maintenance, pencatatan manpower dilakukan oleh claimer.
- Untuk Unplanned Maintenance, pengguna yang memulai pekerjaan mencatat manpower pada tahap akhir.
- Setelah Closed, hanya Admin dapat mengubah daftar manpower.
- Hak penutupan seluruh tiket merupakan kewenangan mutlak Admin.

### 7.3 Checklist and completion

- Admin mengelola checklist dan menentukan item wajib atau opsional.
- Item wajib harus dipenuhi sebelum tiket dapat ditutup.
- Item opsional tidak menghalangi penutupan jika tidak dicentang.
- Tepat satu foto wajib pada masing-masing tahap: sebelum, selama, dan setelah pekerjaan.
- Maksimal tiga foto tambahan opsional hanya tersedia pada tahap akhir sebelum Close.
- Catatan troubleshooting dan action wajib diisi sebelum penutupan.
- Jika Pending, alasan Pending wajib dipilih/diisi.

### 7.4 MTBF based on HM

Definisi yang ditetapkan pemilik produk:

- Perhitungan MTBF menggunakan HM, bukan selang waktu kalender.
- Setiap unit memiliki HM terakhir pada Master Data Unit.
- Tiket baru (Planned atau Unplanned) mencatat HM unit saat tiket dibuat.
- Database tiket Closed menyimpan riwayat pekerjaan per unit.
- Setiap tiket Closed yang masih valid menjadi titik referensi pekerjaan selesai untuk interval berikutnya.
- Interval dihitung dari HM pekerjaan selesai sebelumnya sampai HM pada tiket baru berikutnya untuk unit yang sama.
- MTBF unit merupakan rata-rata interval HM valid pada unit tersebut.
- Tiket yang dihapus permanen tidak boleh masuk perhitungan.

Rumus interval:
MTBF interval (HM) = HM saat tiket baru dibuat − HM saat tiket sebelumnya selesai.

Rumus rata-rata per unit:
MTBF unit = jumlah seluruh interval HM valid unit tersebut ÷ jumlah interval valid.

**Confirmed — HM saat selesai:** HM wajib dicatat saat menyelesaikan tiket. Nilai HM saat tiket dibuat dan HM saat tiket diselesaikan disimpan sebagai peristiwa terpisah untuk perhitungan interval MTBF. Validasi nilai HM dilakukan secara manual oleh Admin. Sistem tidak menghitung, memperkirakan, atau memvalidasi kewajaran HM secara otomatis. Sistem tetap dapat menghitung interval dan metrik MTBF dari nilai HM yang telah dimasukkan dan divalidasi.

**Rekomendasi yang ditetapkan dalam PRD:** MTBF per unit dihitung sebagai rata-rata interval HM valid pada unit tersebut. MTBF gabungan armada dihitung dengan pooled mean: total seluruh interval HM valid dari seluruh unit dibagi jumlah interval valid. Tampilkan juga MTBF per unit agar nilai gabungan tidak menyembunyikan unit dengan frekuensi perbaikan tinggi. Interval valid = HM saat tiket berikutnya dibuat dikurangi HM saat tiket sebelumnya selesai, untuk unit yang sama.

### 7.5 MTTR

- MTTR berarti rata-rata durasi pengerjaan tiket.
- Waktu antre dan waktu menunggu tidak dihitung sebagai durasi pengerjaan.
- Tiket hanya boleh Pending satu kali. Setelah kembali dikerjakan, tiket tidak dapat Pending lagi.
- MTTR menjumlahkan durasi kerja aktif sebelum Pending dan durasi kerja aktif setelah tiket di-claim kembali sampai selesai; waktu antre/menunggu selama Pending tidak dihitung.

**Business rule:** Tiket hanya boleh Pending satu kali. Setelah kembali dikerjakan, tiket tidak dapat Pending lagi. MTTR menghitung durasi kerja aktif sebelum Pending ditambah durasi kerja aktif setelah dilanjutkan sampai selesai; waktu antre/menunggu selama Pending tidak dihitung.

### 7.6 Permanent deletion

- Admin mencatat penghapusan secara manual di luar aplikasi sebelum menghapus tiket.
- Penghapusan adalah penghapusan permanen, bukan soft delete.
- Data tiket yang telah dihapus tidak dapat dipulihkan melalui aplikasi.
- Aplikasi tidak memiliki bukti audit internal setelah data tiket dihapus.
- Pencatatan offline menjadi tanggung jawab proses operasional Admin.

## 8. Data Requirements (Conceptual)

### 8.1 Master Data Unit

Field yang telah ditetapkan:
- Nomor unit.
- Merek unit.
- Tipe unit.
- Jenis unit.
- HM terakhir.
- Catatan perbaikan terakhir.

Master Data Unit dikelola Admin. Tiket memilih nomor unit dari daftar ini. Tidak dibuat Master Data AC terpisah.

### 8.2 Ticket

Field yang telah ditetapkan:
- Nomor tiket (otomatis).
- Jenis tiket (Planned/Unplanned).
- Nomor unit (referensi Master Data Unit).
- User (manual).
- Lokasi kerja (manual).
- Tanggal tiket (otomatis).
- Pelapor (manual).
- Nomor WO (opsional, manual).
- Catatan informasi tiket/catatan awal.
- Catatan pekerjaan.
- HM saat tiket dibuat (diinput dan divalidasi manual oleh Admin).
- HM saat tiket diselesaikan (diinput dan divalidasi manual oleh Admin).
- Status dan alasan Pending bila berlaku.
- Tepat satu foto wajib sebelum, selama, dan sesudah pekerjaan.
- Maksimal tiga foto tambahan opsional pada tahap akhir.
- Checklist dan hasil checklist.
- Troubleshooting dan action.
- Penggunaan suku cadang.
- Daftar manpower pada tahap akhir.
- Tanggal/waktu mulai dan selesai yang dibutuhkan untuk metrik durasi.

### 8.3 Closed Ticket History

- Seluruh tiket Closed disimpan sebagai riwayat per unit.
- Riwayat menjadi sumber MTTR, MTBF, part usage, dan laporan.
- Tiket yang dihapus permanen tidak tersedia lagi sebagai data operasional.
- HM saat tiket dibuat dan HM saat tiket diselesaikan wajib disimpan sebagai nilai terpisah.
- Penghapusan tiket tidak mengubah catatan inventaris maupun riwayat transaksi inventaris.

### 8.4 Master Data Suku Cadang and inventory

Data yang ditetapkan untuk pemakaian:
- Nama part.
- Kode part.
- Jumlah.
- Satuan mengikuti master part.
- Kondisi.
- Foto jika terjadi penggantian.

Penerimaan dan penyesuaian inventaris dilakukan secara manual oleh Admin. Sistem mencatat setiap transaksi penambahan atau pengurangan stok dengan nama part, kode part, tanggal transaksi, dan jumlah perubahan. Penambahan dicatat sebagai nilai positif dan pengurangan sebagai nilai negatif. Pencatatan pemakaian part pada tiket tetap terhubung dengan riwayat inventaris.

### 8.5 Configuration

Konfigurasi yang dikelola Admin:
- Checklist.
- Penanda wajib/opsional per item checklist.
- Alasan Pending dan pilihan Other.
- Konfigurasi terkait formulir pekerjaan.
- Riwayat versi dan perubahan konfigurasi.

## 9. Non-Functional Requirements

| ID | Requirement | Status |
|---|---|---|
| NFR-001 | Hak akses harus mengikuti role Admin, Supervisor, dan Technician. | Confirmed |
| NFR-002 | Tidak ada pembatasan data berdasarkan lokasi. | Confirmed |
| NFR-003 | Perubahan konfigurasi harus memiliki version history. | Confirmed |
| NFR-004 | Riwayat perubahan data tiket harus dapat ditelusuri selama data masih tersimpan. | Confirmed |
| NFR-005 | Penghapusan tiket permanen tidak menyediakan pemulihan melalui aplikasi. | Confirmed |
| NFR-006 | Tepat satu foto wajib pada masing-masing tahap sebelum, selama, dan setelah pekerjaan; maksimal tiga foto tambahan opsional pada tahap akhir. | Confirmed |
| NFR-007 | Format ekspor laporan harus mendukung Excel dan PDF. | Confirmed |
| NFR-008 | Sistem menerapkan kontrol akses berbasis role, koneksi terenkripsi, perlindungan kredensial, dan audit log untuk perubahan data. | Recommended |
| NFR-009 | Backup otomatis harian; salinan backup terenkripsi dan disimpan terpisah dari sistem utama; retensi awal 30 hari; uji pemulihan minimal setiap tiga bulan. | Recommended |
| NFR-010 | Keamanan mencakup HTTPS, hashing password yang kuat, pembatasan percobaan login, session management yang aman, validasi tipe dan ukuran file, serta pembatasan akses foto. | Recommended |
| NFR-011 | Bahasa antarmuka, target performa, target ketersediaan, batas ukuran file, dan retensi data operasional belum ditentukan. | Needs confirmation |
| NFR-012 | Teknologi, database, hosting, dan integrasi belum ditentukan pada tahap PRD. | Not selected |
## 10. Integrations and Dependencies

- KKH/SK24J merupakan bagian dari aplikasi AC Service dan ditampilkan pada dashboard utama, bukan dashboard terpisah.
- KKH wajib bagi Supervisor dan Technician; Admin tidak diwajibkan mengisi KKH.
- Baseline KKH/SK24J berada pada dokumen Discovery terpisah: docs/01-discovery/kkh-sk24j.md.
- Aturan KKH terkait kelayakan pekerja harus diselaraskan dengan hak claim semua role dan pembuatan Unplanned Maintenance oleh semua role sebelum Architecture.
- Tidak ada integrasi eksternal yang telah disetujui.
- Tidak ada akun Customer/PIC.

## 11. Constraints and Assumptions

### Confirmed constraints

- Dokumen dan pekerjaan ini khusus aplikasi AC Service.
- Jangan mengimpor aturan dari proyek ticketing lain.
- Repository yang digunakan hanya denif94/apps-ops-ljb.
- Tidak ada ticket merging atau mobilisasi.
- Tidak ada prioritas dan SLA.
- Tidak ada penjadwalan.
- Tidak ada verifikasi Supervisor.
- Tidak ada soft delete.
- Semua lokasi dapat diakses oleh semua role.

### Assumptions requiring confirmation

- Pengguna yang memulai Unplanned Maintenance menjadi pihak yang menutup tiket dan mencatat manpower.
- HM saat tiket dibuat dan selesai diinput serta divalidasi secara manual oleh Admin; sistem tidak menghitung nilai HM otomatis.
- Penghitungan MTTR akan menggunakan durasi sesi kerja aktif agar waktu antre/Pending tidak dihitung.
- Penghapusan permanen dilakukan melalui fungsi yang dibatasi khusus untuk Admin.

## 12. Risks and Open Questions

Item berikut tidak menghalangi penyimpanan PRD draft, tetapi harus diselesaikan sebelum Architecture yang bergantung padanya:

1. **Inventory movements:** Proses penerimaan dan penyesuaian stok telah ditetapkan manual oleh Admin; detail pengeluaran stok otomatis dari penggunaan part pada tiket dan aturan koreksi stok masih perlu dipastikan.
2. **Other part handling:** Bagaimana pencatatan pemakaian part Other memengaruhi stok sebelum Admin memutuskan apakah part menjadi item inventaris tetap?
3. **Ticket edit boundary:** Hak edit Admin sudah ditetapkan tanpa batasan tahap/status. Hak edit pembuat tiket dan pengguna lain tetap mengikuti hak akses yang telah ditentukan.
4. **NFR:** Bahasa UI, target performa, ketersediaan, batas ukuran file foto, dan retensi data masih perlu ditetapkan. Rekomendasi backup dan keamanan dicantumkan pada bagian NFR.
5. **KKH baseline audit:** Beberapa parameter KKH/SK24J masih berstatus perlu audit pada dokumen baseline dan tidak boleh dianggap final hanya karena PRD ini dibuat.

## 13. MVP Scope and Priorities

### MVP — Must have

1. Login dan role Admin, Supervisor, Technician.
2. Master Data Unit.
3. Master Data Suku Cadang dan pengelolaan inventaris.
4. Pembuatan Planned Maintenance oleh Admin.
5. Pembuatan Unplanned Maintenance oleh semua role tanpa claim awal.
6. Antrean Planned Maintenance dan claim semua role.
7. Form pekerjaan bersama untuk Planned dan Unplanned.
8. Checklist dinamis dengan item wajib/opsional.
9. Dokumentasi foto sebelum, selama, sesudah, dan foto tambahan tahap akhir.
10. Catatan awal, catatan pekerjaan, troubleshooting, dan action.
11. Penggunaan suku cadang.
12. Status Pending, antrean ulang, dan pengerjaan ulang dari awal.
13. Pencatatan manpower hanya pada tahap akhir.
14. Close tiket oleh Admin.
15. Pembatalan oleh Admin.
16. Koreksi Admin dan riwayat perubahan.
17. Penghapusan permanen oleh Admin dengan pencatatan offline sebelumnya.
18. Notifikasi in-app tiket baru, Pending, dan Closed untuk semua role.
19. Dashboard dan laporan periode, termasuk MTTR, MTBF berbasis HM, dan part usage.
20. Ekspor Excel dan PDF.

### Prioritas berikutnya

- Penyempurnaan analitik tren kerusakan.
- Pengembangan indikator tambahan setelah data operasional MVP tervalidasi.
- Integrasi eksternal, jika kelak disetujui.

### Belum diputuskan

Urutan implementasi teknis, stack, dan pembagian vertical slice ditentukan pada tahap Architecture setelah PRD disetujui.

## 14. Acceptance Criteria

1. Admin dapat membuat tiket Planned Maintenance dan nomor tiket terbentuk otomatis.
2. Planned Maintenance tampil di antrean dan dapat di-claim oleh ketiga role.
3. Ketiga role dapat membuat Unplanned Maintenance melalui tombol khusus tanpa claim awal.
4. Setiap tiket hanya mengacu pada satu nomor unit dari Master Data Unit.
5. Form Planned dan Unplanned menggunakan struktur checklist dan catatan pekerjaan yang sama.
6. Admin dapat mengubah checklist dan menentukan item wajib/opsional tanpa perubahan kode.
7. Sistem menolak penutupan jika item wajib belum dipenuhi.
8. Sistem menolak penutupan jika foto tepat satu pada salah satu dari tiga tahap belum tersedia.
9. Sistem membatasi foto tambahan opsional maksimal tiga dan hanya pada tahap akhir.
10. Semua penggunaan part tercatat pada tiket dan terhubung ke inventaris.
11. Tiket Pending kembali ke antrean dengan alasan Pending yang terlihat.
12. Setelah claim ulang, tiket Pending memulai proses pekerjaan dari awal.
13. Tidak ada pencatatan manpower selama pekerjaan; daftar manpower dicatat pada tahap akhir.
14. Tidak ada proses verifikasi Supervisor sebelum Close; hanya Admin yang dapat melakukan Close.
15. Hanya Admin dapat membatalkan tiket, mengoreksi seluruh data, dan menghapus tiket permanen.
16. Sebelum penghapusan permanen, Admin wajib menyatakan bahwa pencatatan offline telah dilakukan.
17. Notifikasi in-app untuk tiket baru, Pending, dan Closed diterima oleh semua role.
18. Dashboard menampilkan indikator KKH/SK24J, Closed/Open, MTTR, MTBF berbasis HM, part usage, dan filter periode.
19. Laporan dapat diekspor ke Excel dan PDF.
20. Perubahan konfigurasi memiliki versi, pelaku, waktu, dan alasan.

Acceptance criteria yang bergantung pada open questions harus dilengkapi setelah keputusan terkait dikonfirmasi.

## 15. Out of Scope

- Implementasi arsitektur, skema database fisik, API, atau pemilihan stack.
- Pembuatan aplikasi dan deployment.
- Integrasi WhatsApp, email, atau sistem eksternal.
- Akun Customer/PIC.
- Penjadwalan, SLA, prioritas, dan kalender preventive maintenance.
- Ticket merging, batching, dan mobilisasi.
- Soft delete dan pemulihan tiket.
- Persetujuan/verifikasi pekerjaan oleh Supervisor.
- Fitur reopen tiket Closed.

## 16. Approval Gate

| Gate | Status |
|---|---|
| Discovery Ticketing | Jawaban 60 pertanyaan telah diberikan dan diperbarui melalui klarifikasi lanjutan. |
| PRD draft | Disusun dan disimpan untuk audit. |
| Review pemilik produk | Belum selesai. |
| Persetujuan PRD | BELUM DISETUJUI. |
| Architecture | BELUM BOLEH DIMULAI. |
| Development | BELUM BOLEH DIMULAI. |

PRD ini menjadi dokumen kerja untuk audit dan koreksi. Persetujuan eksplisit pemilik produk diperlukan sebelum berpindah ke Architecture.
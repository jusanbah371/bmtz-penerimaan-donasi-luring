# DOKUMEN REQUIREMENT

## Subsistem Penerimaan Donasi Luring
### Baitulmaal Tazkia (BMTZ)

---

## INFORMASI DOKUMEN

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Dokumen Requirement Subsistem Penerimaan Donasi Luring |
| Sistem | Baitulmaal Tazkia (BMTZ) |
| Referensi Utama | SRS BMTZ-SRS-OFFLINE-001 |
| Versi Referensi | 1.1.0 |
| Tanggal Referensi | 12 November 2026 |
| Status | Draft Review / Baseline Candidate |

---

# BAB I — PENDAHULUAN

## 1.1 Tujuan Dokumen

Dokumen ini disusun untuk mendefinisikan kebutuhan fungsional (*Functional Requirements*) pada Subsistem Penerimaan Donasi Luring Baitulmaal Tazkia (BMTZ).

Dokumen ini menjadi acuan bagi anggota tim dalam memahami fungsi, alur proses, kebutuhan masukan dan keluaran, serta kriteria penerimaan dari setiap fitur yang dikembangkan. Dokumen ini juga digunakan sebagai dasar dalam proses pengembangan, pengujian, dan evaluasi sistem.

## 1.2 Ruang Lingkup

Subsistem Penerimaan Donasi Luring merupakan bagian dari sistem BMTZ yang digunakan untuk mendukung proses penerimaan donasi di booth ketika perangkat tidak memiliki koneksi internet.

Ruang lingkup sistem meliputi:

1. Pencatatan transaksi donasi ketika perangkat dalam kondisi offline.
2. Pengelolaan formulir pencatatan donasi.
3. Validasi data transaksi donasi.
4. Pencatatan ID referensi eksternal untuk transaksi QRIS dan EDC.
5. Pengelolaan sesi booth.
6. Penyimpanan antrean transaksi offline dan sinkronisasi ke sistem pusat ketika koneksi internet tersedia.
7. Pemantauan status jaringan dan antrean sinkronisasi.
8. Penanganan kegagalan sinkronisasi dan percobaan ulang.
9. Penanganan transaksi duplikat.
10. Pengelolaan serah terima kas secara berjenjang.
11. Pencatatan selisih kas dan jejak audit.
12. Pembuatan bukti donasi elektronik.
13. Pembuatan laporan penutupan booth.
14. Perlindungan data donatur yang tersimpan secara lokal.

## 1.3 Referensi Dokumen

Dokumen ini mengacu pada:

1. Software Requirements Specification (SRS) BMTZ-SRS-OFFLINE-001 versi 1.1.0 tanggal 12 November 2026.
2. Dokumen Functional Requirements Subsistem Penerimaan Donasi Luring yang menjadi referensi kebutuhan sistem.

## 1.4 Definisi dan Istilah

| Istilah | Definisi |
|---|---|
| BMTZ | Baitulmaal Tazkia. |
| SRS | Software Requirements Specification, yaitu dokumen spesifikasi kebutuhan perangkat lunak. |
| FR | Functional Requirement, yaitu kebutuhan fungsional sistem. |
| Petugas Booth | Petugas yang melakukan pencatatan dan penerimaan donasi di booth. |
| Offline | Kondisi ketika perangkat tidak memiliki koneksi internet. |
| Online | Kondisi ketika perangkat memiliki koneksi internet. |
| IndexedDB | Penyimpanan data pada browser yang dapat digunakan untuk menyimpan data secara lokal. |
| UUID v7 | Identitas unik yang digunakan untuk membedakan setiap transaksi. |
| PENDING | Status transaksi yang tersimpan secara lokal dan belum berhasil disinkronisasikan. |
| SYNCED | Status transaksi yang telah berhasil disinkronisasikan. |
| QRIS | Metode pembayaran menggunakan kode QR standar pembayaran Indonesia. |
| EDC | Electronic Data Capture, yaitu perangkat untuk memproses pembayaran menggunakan kartu. |
| Idempotency | Mekanisme untuk mencegah transaksi yang sama diproses lebih dari satu kali. |
| TBD | *To Be Determined*, yaitu informasi yang masih memerlukan konfirmasi. |
| USULAN | Ketentuan yang masih berupa usulan dan belum ditetapkan sebagai kebutuhan final. |
| BASELINE | Ketentuan yang mengacu pada kebutuhan dalam dokumen referensi. |

---

# BAB II — DAFTAR FUNCTIONAL REQUIREMENTS

Bagian ini berisi daftar kebutuhan fungsional pada Subsistem Penerimaan Donasi Luring BMTZ.

| ID | Nama Functional Requirement | Modul |
|---|---|---|
| FR-001 | Pencatatan Donasi Saat Perangkat Luring | M2 — Offline Donation Recording |
| FR-002 | Form Pencatatan Donasi | M2 — Offline Donation Recording |
| FR-003 | Validasi Input Donasi | M2 — Offline Donation Recording |
| FR-004 | ID Referensi Eksternal untuk QRIS dan EDC | M2 — Offline Donation Recording |
| FR-005 | Pengelolaan Sesi Booth | M1 — Booth Session |
| FR-006 | Sinkronisasi Otomatis Antrean Luring | M3 — Sync/Queue |
| FR-007 | Status Jaringan, Antrean Sinkronisasi, dan Sinkronisasi Manual | M3 — Sync/Queue |
| FR-008 | Retry Sinkronisasi yang Gagal | M3 — Sync/Queue |
| FR-009 | Penolakan Duplikasi (Idempotency) | M3 — Sync/Queue |
| FR-010 | Serah Terima Kas Berjenjang | M4 — Tiered Cash Handover |
| FR-011 | Selisih Kas dan Jejak Audit | M4 — Tiered Cash Handover |
| FR-012 | Bukti Donasi Elektronik (E-Receipt) | M5 — Donation Proof and Closing Report |
| FR-013 | Laporan Penutupan Booth | M5 — Donation Proof and Closing Report |
| FR-014 | Enkripsi dan Penghapusan Data Donatur Lokal | M6 — Local Data Security |

---

# BAB III — DETAIL FUNCTIONAL REQUIREMENTS

## 3.1 FR-001 — Pencatatan Donasi Saat Perangkat Luring

### A. Identitas Kebutuhan

| Informasi | Keterangan |
|---|---|
| ID Requirement | FR-001 |
| Nama Requirement | Pencatatan Donasi Saat Perangkat Luring |
| Modul | M2 — Offline Donation Recording |
| Aktor | Petugas Booth |
| Prioritas | Must |
| Status | Mengacu pada SRS versi 1.1.0 |

### B. Deskripsi

Sistem harus dapat menyimpan transaksi donasi secara lokal ketika perangkat Petugas Booth tidak memiliki koneksi internet. Data transaksi yang berhasil disimpan secara lokal diberikan identitas unik menggunakan UUID v7 dan memiliki status `PENDING`.

Pencatatan secara lokal memungkinkan Petugas Booth tetap melakukan penerimaan donasi meskipun koneksi internet tidak tersedia.

### C. Aktor yang Terlibat

- **Petugas Booth:** Melakukan pencatatan dan menyimpan transaksi donasi ketika perangkat dalam kondisi offline.

### D. Prakondisi (Precondition)

1. Petugas Booth telah mengakses sistem.
2. Perangkat berada dalam kondisi tidak memiliki koneksi internet.
3. Petugas Booth telah mengisi data transaksi donasi melalui formulir pencatatan.
4. Fitur penyimpanan lokal tersedia pada perangkat.

### E. Alur Utama (Main Flow)

1. Petugas Booth membuka fitur pencatatan donasi.
2. Petugas Booth mengisi informasi transaksi donasi.
3. Petugas Booth menekan tombol **Simpan Donasi**.
4. Sistem memproses permintaan penyimpanan transaksi.
5. Sistem menyimpan data transaksi ke dalam IndexedDB.
6. Sistem memberikan identitas unik berupa UUID v7 pada transaksi.
7. Sistem menetapkan status transaksi menjadi `PENDING`.
8. Sistem memberikan informasi bahwa transaksi telah berhasil disimpan secara lokal.

### F. Alur Alternatif (Alternative Flow)

1. Apabila koneksi internet tidak tersedia, sistem tetap memproses penyimpanan transaksi secara lokal.
2. Apabila koneksi internet kembali tersedia, transaksi yang berstatus `PENDING` dapat diproses melalui mekanisme sinkronisasi sesuai FR-006.

### G. Alur Pengecualian (Exception Flow)

1. Apabila penyimpanan lokal mengalami kegagalan, sistem perlu memberikan informasi bahwa transaksi belum berhasil disimpan.
2. Penanganan lebih lanjut ketika penyimpanan lokal gagal masih memerlukan konfirmasi.

**Catatan:** Penanganan kegagalan penyimpanan lokal belum dijelaskan secara rinci dalam SRS dan perlu dikonfirmasi.

### H. Input

| Input | Keterangan |
|---|---|
| Data transaksi donasi | Data yang telah diisi melalui formulir pencatatan donasi pada FR-002. |
| Perintah Simpan Donasi | Tindakan Petugas Booth untuk menyimpan transaksi. |

### I. Output

| Output | Keterangan |
|---|---|
| Data transaksi lokal | Data transaksi yang tersimpan di IndexedDB. |
| UUID v7 | Identitas unik transaksi. |
| Status transaksi | Status `PENDING`. |
| Informasi penyimpanan | Informasi bahwa transaksi berhasil disimpan secara lokal. |

### J. Aturan Bisnis (Business Rules)

1. Sistem harus tetap dapat menyimpan transaksi ketika perangkat tidak memiliki koneksi internet.
2. Penyimpanan transaksi dilakukan pada IndexedDB.
3. Setiap transaksi memiliki identitas unik berupa UUID v7.
4. Transaksi yang disimpan secara lokal memiliki status `PENDING`.
5. Proses sinkronisasi transaksi mengikuti ketentuan pada FR-006.

### K. Kriteria Penerimaan (Acceptance Criteria)

| ID | Kriteria Penerimaan | Status |
|---|---|---|
| AC-001 | Ketika perangkat tidak memiliki koneksi internet dan Petugas Booth menekan tombol "Simpan Donasi", data transaksi tersimpan di IndexedDB dengan UUID v7 dan status `PENDING`. | BASELINE |
| AC-002 | Transaksi hanya dapat disimpan ketika sesi booth berstatus `OPEN`. | USULAN |
| AC-003 | Proses penyimpanan lokal memiliki waktu respons kurang dari 100 ms. | USULAN |

### L. Skenario Pengujian (Test Scenario)

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-001 | Perangkat dalam kondisi offline dan Petugas Booth menyimpan transaksi donasi. | Data transaksi tersimpan di IndexedDB. |
| TC-002 | Sistem menyimpan transaksi donasi secara lokal. | Transaksi memiliki UUID v7. |
| TC-003 | Sistem berhasil menyimpan transaksi secara lokal. | Status transaksi menjadi `PENDING`. |
| TC-004 | Perangkat kembali mendapatkan koneksi internet. | Transaksi dapat diproses melalui mekanisme sinkronisasi sesuai FR-006. |

### M. Catatan dan Hal yang Memerlukan Konfirmasi

1. Kriteria penerimaan terkait sesi booth berstatus `OPEN` masih berstatus `[USULAN]`.
2. Kriteria waktu penyimpanan kurang dari 100 ms pada FR-001 ditandai `[USULAN]`. Perlu diselaraskan dengan ketentuan performa pada bagian NFR di SRS.
3. Penanganan kegagalan penyimpanan lokal belum dijelaskan secara rinci.
4. Detail proses sinkronisasi tidak dijelaskan kembali pada FR-001 karena menjadi ruang lingkup FR-006.

---

## 3.2 FR-002 — Form Pencatatan Donasi

### A. Identitas Kebutuhan

| Informasi | Keterangan |
|---|---|
| ID Requirement | FR-002 |
| Nama Requirement | Form Pencatatan Donasi |
| Modul | M2 — Offline Donation Recording |
| Aktor | Petugas Booth |
| Prioritas | Must* |
| Status | Mengacu pada SRS versi 1.1.0 |

### B. Deskripsi

Sistem harus menyediakan formulir pencatatan donasi yang digunakan Petugas Booth untuk memasukkan informasi transaksi donasi.

Formulir mencakup nominal donasi, metode pembayaran, nama donatur, nomor WhatsApp, dan alokasi program. Formulir digunakan sebagai sarana memasukkan data sebelum transaksi diproses untuk disimpan oleh sistem.

### C. Aktor yang Terlibat

- **Petugas Booth:** Mengisi informasi donasi melalui formulir pencatatan donasi.

### D. Prakondisi (Precondition)

1. Petugas Booth telah mengakses sistem.
2. Petugas Booth membuka fitur pencatatan donasi.
3. Formulir pencatatan donasi tersedia untuk digunakan.

### E. Alur Utama (Main Flow)

1. Petugas Booth membuka formulir pencatatan donasi.
2. Sistem menampilkan kolom pengisian data donasi.
3. Petugas Booth mengisi nominal donasi.
4. Petugas Booth memilih metode pembayaran.
5. Petugas Booth mengisi nama donatur apabila tersedia.
6. Petugas Booth mengisi nomor WhatsApp apabila tersedia.
7. Petugas Booth memilih alokasi program donasi.
8. Petugas Booth mengirimkan data formulir untuk diproses oleh sistem.
9. Sistem meneruskan data untuk diproses sesuai mekanisme pencatatan donasi pada FR-001.

### F. Alur Alternatif (Alternative Flow)

1. Petugas Booth dapat mengosongkan nama donatur apabila informasi nama tidak tersedia.
2. Petugas Booth dapat mengosongkan nomor WhatsApp apabila informasi nomor WhatsApp tidak tersedia.
3. Ketentuan pengisian nama donatur secara otomatis menjadi "Hamba Allah" masih berupa usulan dan belum ditetapkan sebagai kebutuhan final.
4. Penggunaan pilihan cepat nominal "100k" masih berupa usulan.

### G. Alur Pengecualian (Exception Flow)

1. Apabila terdapat data yang tidak sesuai ketentuan, proses validasi mengikuti FR-003.
2. Apabila data belum dapat diproses karena ketentuan tertentu belum terpenuhi, sistem perlu memberikan informasi kepada Petugas Booth sesuai mekanisme validasi yang ditetapkan.

### H. Input

| Input | Keterangan |
|---|---|
| Nominal Donasi | Jumlah uang yang didonasikan. |
| Metode Pembayaran | Pilihan metode pembayaran: Cash, QRIS, atau EDC/Card. |
| Nama Donatur | Nama donatur, bersifat opsional. |
| Nomor WhatsApp | Nomor WhatsApp donatur, bersifat opsional. |
| Alokasi Program | Program tujuan alokasi donasi. |

### I. Output

| Output | Keterangan |
|---|---|
| Data formulir donasi | Informasi donasi yang telah dimasukkan Petugas Booth. |
| Data untuk proses pencatatan | Data yang diteruskan untuk diproses sesuai FR-001. |

### J. Aturan Bisnis (Business Rules)

1. Formulir harus menyediakan kolom nominal donasi.
2. Formulir harus menyediakan pilihan metode pembayaran berupa Cash, QRIS, dan EDC/Card.
3. Formulir harus menyediakan kolom nama donatur.
4. Formulir harus menyediakan kolom nomor WhatsApp.
5. Formulir harus menyediakan pilihan alokasi program.
6. Nama donatur dan nomor WhatsApp ditandai sebagai informasi opsional dalam deskripsi kebutuhan FR-002.
7. Validasi terhadap data yang dimasukkan mengikuti FR-003.

### K. Kriteria Penerimaan (Acceptance Criteria)

| ID | Kriteria Penerimaan | Status |
|---|---|---|
| AC-001 | Formulir menampilkan seluruh kolom yang dibutuhkan, yaitu nominal donasi, metode pembayaran, nama donatur, nomor WhatsApp, dan alokasi program. | USULAN |
| AC-002 | Donasi tunai sebesar Rp100.000 tanpa data donatur dapat disimpan dan nama donatur secara otomatis diisi menjadi "Hamba Allah". | USULAN |
| AC-003 | Sistem menyediakan pilihan cepat "100k" yang dapat mengisi nominal donasi sebesar Rp100.000. | USULAN |

### L. Skenario Pengujian (Test Scenario)

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-001 | Petugas Booth membuka formulir pencatatan donasi. | Seluruh kolom formulir ditampilkan. |
| TC-002 | Petugas Booth mengisi nominal donasi dan memilih metode pembayaran. | Data yang dipilih tercantum pada formulir. |
| TC-003 | Petugas Booth mengisi nama dan nomor WhatsApp donatur. | Informasi donatur tercantum pada formulir. |
| TC-004 | Petugas Booth mengosongkan nama dan nomor WhatsApp. | Formulir tetap mengikuti ketentuan bahwa kedua informasi tersebut bersifat opsional. |
| TC-005 | Petugas Booth menggunakan pilihan cepat "100k". | Nominal donasi terisi Rp100.000 apabila usulan tersebut disetujui. |

### M. Catatan dan Hal yang Memerlukan Konfirmasi

1. Seluruh acceptance criteria FR-002 pada SRS masih berstatus `[USULAN]`.
2. Prioritas `Must*` masih berupa usulan dan perlu dikonfirmasi.
3. Ketentuan nama donatur otomatis menjadi "Hamba Allah" belum menjadi ketentuan final.
4. Pilihan cepat nominal "100k" belum menjadi ketentuan final.
5. Alokasi program telah dicantumkan sebagai bagian dari formulir, tetapi terdapat catatan OI-06 mengenai belum adanya field yang sesuai pada entitas `donations`. Hal ini perlu dikonfirmasi sebelum implementasi.
6. Detail validasi data dibahas pada FR-003 dan tidak ditetapkan ulang dalam FR-002.

---

## 3.3 FR-003 — Validasi Input Donasi

### A. Identitas Kebutuhan
- **ID Requirement:** FR-003
- **Nama Requirement:** Validasi Input Donasi
- **Modul:** M2 — Offline Donation Recording
- **Aktor:** Petugas Booth

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-003 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.4 FR-004 — ID Referensi Eksternal untuk QRIS dan EDC

### A. Identitas Kebutuhan
- **ID Requirement:** FR-004
- **Nama Requirement:** ID Referensi Eksternal untuk QRIS dan EDC
- **Modul:** M2 — Offline Donation Recording
- **Aktor:** Petugas Booth

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-004 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.5 FR-005 — Pengelolaan Sesi Booth

### A. Identitas Kebutuhan
- **ID Requirement:** FR-005
- **Nama Requirement:** Pengelolaan Sesi Booth
- **Modul:** M1 — Booth Session
- **Aktor:** Petugas Booth

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-005 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.6 FR-006 — Sinkronisasi Otomatis Antrean Luring

### A. Identitas Kebutuhan
- **ID Requirement:** FR-006
- **Nama Requirement:** Sinkronisasi Otomatis Antrean Luring
- **Modul:** M3 — Sync/Queue
- **Aktor:** Sistem

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-006 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.7 FR-007 — Status Jaringan, Antrean Sinkronisasi, dan Sinkronisasi Manual

### A. Identitas Kebutuhan
- **ID Requirement:** FR-007
- **Nama Requirement:** Status Jaringan, Antrean Sinkronisasi, dan Sinkronisasi Manual
- **Modul:** M3 — Sync/Queue
- **Aktor:** Petugas Booth

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-007 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.8 FR-008 — Retry Sinkronisasi yang Gagal

### A. Identitas Kebutuhan
- **ID Requirement:** FR-008
- **Nama Requirement:** Retry Sinkronisasi yang Gagal
- **Modul:** M3 — Sync/Queue
- **Aktor:** Sistem

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-008 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.9 FR-009 — Penolakan Duplikasi (Idempotency)

### A. Identitas Kebutuhan
- **ID Requirement:** FR-009
- **Nama Requirement:** Penolakan Duplikasi (Idempotency)
- **Modul:** M3 — Sync/Queue
- **Aktor:** Sistem

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-009 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.10 FR-010 — Serah Terima Kas Berjenjang

### A. Identitas Kebutuhan
- **ID Requirement:** FR-010
- **Nama Requirement:** Serah Terima Kas Berjenjang
- **Modul:** M4 — Tiered Cash Handover
- **Aktor:** Petugas Booth, Koordinator, dan bagian terkait

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-010 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.11 FR-011 — Selisih Kas dan Jejak Audit

### A. Identitas Kebutuhan
- **ID Requirement:** FR-011
- **Nama Requirement:** Selisih Kas dan Jejak Audit
- **Modul:** M4 — Tiered Cash Handover
- **Aktor:** Petugas Booth dan Koordinator

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-011 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.12 FR-012 — Bukti Donasi Elektronik (E-Receipt)

### A. Identitas Kebutuhan
- **ID Requirement:** FR-012
- **Nama Requirement:** Bukti Donasi Elektronik (E-Receipt)
- **Modul:** M5 — Donation Proof and Closing Report
- **Aktor:** Petugas Booth dan Donatur

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-012 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.13 FR-013 — Laporan Penutupan Booth

### A. Identitas Kebutuhan
- **ID Requirement:** FR-013
- **Nama Requirement:** Laporan Penutupan Booth
- **Modul:** M5 — Donation Proof and Closing Report
- **Aktor:** Petugas Booth dan Koordinator

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-013 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

## 3.14 FR-014 — Enkripsi dan Penghapusan Data Donatur Lokal

### A. Identitas Kebutuhan
- **ID Requirement:** FR-014
- **Nama Requirement:** Enkripsi dan Penghapusan Data Donatur Lokal
- **Modul:** M6 — Local Data Security
- **Aktor:** Sistem

### B. Deskripsi
[Diisi oleh anggota yang bertanggung jawab atas FR-014 berdasarkan SRS Master.]

### C. Aktor yang Terlibat
[Diisi sesuai SRS Master.]

### D. Prakondisi (Precondition)
[Diisi sesuai SRS Master.]

### E. Alur Utama (Main Flow)
[Diisi sesuai SRS Master.]

### F. Alur Alternatif (Alternative Flow)
[Diisi sesuai SRS Master.]

### G. Alur Pengecualian (Exception Flow)
[Diisi sesuai SRS Master.]

### H. Input
[Diisi sesuai SRS Master.]

### I. Output
[Diisi sesuai SRS Master.]

### J. Aturan Bisnis (Business Rules)
[Diisi sesuai SRS Master.]

### K. Kriteria Penerimaan (Acceptance Criteria)
[Diisi sesuai SRS Master dan status setiap kriteria.]

### L. Skenario Pengujian (Test Scenario)
[Diisi berdasarkan kebutuhan yang telah ditetapkan.]

### M. Catatan dan Hal yang Memerlukan Konfirmasi
[Diisi apabila terdapat ketentuan yang belum jelas atau memerlukan konfirmasi.]

---

# BAB IV — PENUTUP

## 4.1 Catatan dan Hal yang Memerlukan Konfirmasi

Beberapa ketentuan dalam dokumen SRS masih memerlukan konfirmasi lebih lanjut sebelum ditetapkan sebagai kebutuhan final.

Hal-hal yang perlu diperhatikan meliputi:

1. Kriteria penerimaan yang masih berstatus `[USULAN]` perlu mendapatkan persetujuan dari pihak terkait.
2. Informasi yang ditandai `[TBD]` perlu dilengkapi setelah memperoleh konfirmasi.
3. Kesesuaian kebutuhan alokasi program pada FR-002 dengan struktur data transaksi perlu dikonfirmasi.
4. Ketentuan sesi booth, penyimpanan lokal, dan sinkronisasi perlu diselaraskan antarfungsi agar tidak terjadi perbedaan interpretasi.
5. Setiap anggota yang mengisi detail FR harus mengacu pada SRS Master versi 1.1.0 dan tidak menambahkan kebutuhan baru tanpa dasar atau konfirmasi.

## 4.2 Riwayat Perubahan Dokumen

| Versi | Tanggal | Deskripsi Perubahan | Penanggung Jawab |
|---|---|---|---|
| 0.1 | 28 November 2026 | Pembuatan kerangka awal dokumen requirement dan pengisian detail FR-001 serta FR-002. | Tim Dokumentasi |
| 0.2 | - | Pengisian detail FR-003 sampai FR-014 dan penyesuaian hasil integrasi. | Tim Dokumentasi |
| 1.0 | - | Penyelesaian dan pemeriksaan keseluruhan dokumen requirement. | Integrator |

---

**Catatan:** Dokumen ini merupakan dokumen kerja yang disusun berdasarkan SRS BMTZ-SRS-OFFLINE-001 versi 1.1.0. Setiap kebutuhan yang masih berstatus usulan atau membutuhkan konfirmasi tidak boleh dianggap sebagai ketentuan final sebelum memperoleh persetujuan pihak terkait.

# DOKUMEN REQUIREMENT
**Subsistem Penerimaan Donasi Luring**  
**Baitulmaal Tazkia (BMTZ)**

---

## INFORMASI DOKUMEN

| Informasi | Keterangan |
| :--- | :--- |
| **Nama Dokumen** | Dokumen Requirement Subsistem Penerimaan Donasi Luring |
| **Sistem** | Baitulmaal Tazkia (BMTZ) |
| **Referensi Utama** | SRS `BMTZ-SRS-OFFLINE-001` |
| **Versi Referensi** | 1.1.0 |
| **Tanggal Referensi** | 12 November 2026 |
| **Versi Dokumen** | 0.1 |
| **Status Dokumen** | Draft Kerangka |
| **Tanggal Penyusunan** | 28 November 2026 |
| **Penyusun** | Tim Subsistem Penerimaan Donasi Luring |

---

## BAB I — PENDAHULUAN

### 1.1 Latar Belakang
Baitulmaal Tazkia (BMTZ) membutuhkan sistem yang dapat mendukung proses penerimaan donasi secara luring, khususnya pada kegiatan penerimaan donasi di booth. Proses tersebut perlu tetap dapat dilakukan ketika perangkat petugas tidak memiliki koneksi internet.

Subsistem Penerimaan Donasi Luring disusun untuk mendukung pencatatan donasi pada perangkat petugas, pengelolaan sesi booth, sinkronisasi data ke sistem pusat ketika koneksi tersedia, penerbitan tanda terima sementara, serta penyediaan ringkasan penutupan sesi.

Dokumen requirement ini digunakan sebagai acuan dalam mengidentifikasi, mendeskripsikan, dan mendokumentasikan kebutuhan sistem berdasarkan ruang lingkup proyek dan hasil konfirmasi dengan pihak terkait.

### 1.2 Tujuan Dokumen
Dokumen ini bertujuan untuk:
1. Mendokumentasikan kebutuhan fungsional dan nonfungsional Subsistem Penerimaan Donasi Luring.
2. Menjadi acuan bagi tim dalam memahami kebutuhan sistem yang akan dikembangkan.
3. Menjelaskan batasan dan ruang lingkup kebutuhan subsistem.
4. Menjadi dasar dalam proses perancangan, implementasi, dan pengujian sistem.
5. Memastikan kebutuhan yang dikembangkan sesuai dengan SRS Master dan hasil konfirmasi pihak terkait.

### 1.3 Ruang Lingkup Sistem
Ruang lingkup Subsistem Penerimaan Donasi Luring mengacu pada workbook proyek, yaitu:
1. Pencatatan donasi pada perangkat petugas booth tanpa bergantung pada koneksi internet.
2. Sinkronisasi data ke sistem pusat ketika koneksi tersedia, termasuk penanganan data yang terkirim dua kali.
3. Pembukaan dan penutupan sesi booth beserta petugas yang bertugas pada sesi tersebut.
4. Penerbitan tanda terima sementara yang memuat nomor rujukan donasi bagi donatur yang memintanya.
5. Penyediaan ringkasan penutupan sesi yang memuat jumlah donasi berdasarkan metode pembayaran sebagai dasar serah terima uang tunai.

Kelima ruang lingkup tersebut dikelompokkan menjadi enam *Functional Requirements* utama yang dijelaskan pada BAB II.

### 1.4 Batasan Sistem
Batasan sistem yang digunakan dalam penyusunan dokumen ini adalah:
1. Sistem berfokus pada proses penerimaan donasi secara luring di booth.
2. Pencatatan donasi dilakukan melalui perangkat petugas booth.
3. Data donasi perlu dapat disinkronkan ke sistem pusat ketika koneksi internet tersedia.
4. Tanda terima yang dibahas dalam subsistem ini merupakan tanda terima sementara, bukan bukti donasi resmi.
5. Penerbitan bukti donasi resmi menjadi tanggung jawab kelompok atau subsistem Akun Donatur dan Bukti Donasi.
6. Ringkasan penutupan sesi digunakan sebagai dasar serah terima uang tunai. Cakupan proses serah terima dan pengelolaan selisih kas masih memerlukan konfirmasi.
7. Detail teknis implementasi dan aturan operasional akan mengikuti hasil analisis serta konfirmasi kebutuhan.

### 1.5 Referensi Dokumen

| No. | Dokumen | Keterangan |
| :---: | :--- | :--- |
| 1 | SRS `BMTZ-SRS-OFFLINE-001` versi 1.1.0 | Dokumen SRS Master Subsistem Penerimaan Donasi Luring |
| 2 | Workbook Proyek BMTZ | Acuan ruang lingkup dan pembagian subsistem |
| 3 | Dokumen *Functional Requirements* | Referensi kebutuhan fungsional yang berkaitan dengan subsistem |
| 4 | Hasil Diskusi dan Konfirmasi | Acuan untuk kebutuhan yang belum ditetapkan |

### 1.6 Definisi dan Istilah

| Istilah | Definisi |
| :--- | :--- |
| **BMTZ** | Baitulmaal Tazkia |
| **SRS** | *Software Requirements Specification* |
| **FR** | *Functional Requirement*, yaitu kebutuhan yang menjelaskan fungsi atau layanan yang harus disediakan sistem |
| **NFR** | *Non-Functional Requirement*, yaitu kebutuhan yang menjelaskan kualitas atau batasan sistem |
| **Donatur** | Pihak yang memberikan donasi |
| **Booth** | Lokasi atau tempat penerimaan donasi secara langsung |
| **Sesi Booth** | Periode operasional booth yang melibatkan petugas tertentu |
| **Sinkronisasi** | Proses pengiriman atau penyelarasan data dari perangkat petugas ke sistem pusat |
| **Tanda Terima Sementara** | Bukti sementara yang memuat nomor rujukan donasi |
| **SRS Master** | Dokumen SRS utama yang menjadi acuan kebutuhan sistem |
| **TBD** | *To Be Determined*, informasi yang belum ditentukan |
| **USULAN** | Kebutuhan atau ketentuan yang masih berupa usulan |
| **BASELINE** | Kebutuhan yang telah ditetapkan sebagai acuan |

---

## BAB II — DAFTAR FUNCTIONAL REQUIREMENTS

### 2.1 Daftar Kebutuhan Fungsional
*Functional Requirements* pada Subsistem Penerimaan Donasi Luring dikelompokkan menjadi enam kebutuhan utama berdasarkan ruang lingkup pada workbook proyek.

| ID | Nama Functional Requirement | Prioritas | Status |
| :--- | :--- | :---: | :---: |
| **FR-001** | Pencatatan Donasi Secara Offline | TBD | Draft |
| **FR-002** | Pengelolaan Sesi Booth dan Petugas | TBD | Draft |
| **FR-003** | Sinkronisasi Data Donasi ke Sistem Pusat | TBD | Draft |
| **FR-004** | Penanganan Pengiriman Data Duplikat | TBD | Draft |
| **FR-005** | Penerbitan Tanda Terima Sementara | TBD | Draft |
| **FR-006** | Ringkasan Penutupan Sesi Booth | TBD | Draft |

### 2.2 Keterangan Functional Requirements

| ID | Fokus Kebutuhan |
| :--- | :--- |
| **FR-001** | Pencatatan donasi pada perangkat petugas ketika tidak tersedia koneksi internet. |
| **FR-002** | Pengelolaan pembukaan dan penutupan sesi booth beserta petugas yang bertugas. |
| **FR-003** | Pengiriman data donasi dari perangkat petugas ke sistem pusat ketika koneksi tersedia. |
| **FR-004** | Penanganan data donasi yang terkirim lebih dari satu kali. |
| **FR-005** | Penerbitan tanda terima sementara yang memuat nomor rujukan donasi apabila diminta donatur. |
| **FR-006** | Penyediaan ringkasan penutupan sesi yang memuat jumlah donasi berdasarkan metode pembayaran. |

> **Catatan:** Enam FR tersebut merupakan pengelompokan awal berdasarkan ruang lingkup workbook. Prioritas, detail kebutuhan, dan pemetaan modul masih perlu dikonfirmasi.

---

## BAB III — DETAIL FUNCTIONAL REQUIREMENTS

Bagian ini digunakan untuk mendokumentasikan detail setiap *Functional Requirement*. Pengisian dilakukan berdasarkan pembagian tanggung jawab anggota tim, SRS Master, dan hasil konfirmasi pihak terkait.

### 3.1 FR-001 — Pencatatan Donasi Secara Offline

#### A. Identitas Kebutuhan
| Informasi | Keterangan |
| :--- | :--- |
| **ID Requirement** | FR-001 |
| **Nama Requirement** | Pencatatan Donasi Secara Offline |
| **Modul** | TBD |
| **Aktor** | TBD |
| **Prioritas** | TBD |
| **Status** | Draft |

#### B. Deskripsi
`[Diisi oleh anggota yang bertanggung jawab.]`

#### C. Aktor yang Terlibat
`[Diisi oleh anggota yang bertanggung jawab.]`

#### D. Prakondisi (*Precondition*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### E. Alur Utama (*Main Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### F. Alur Alternatif (*Alternative Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### G. Alur Pengecualian (*Exception Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### H. Input
`[Diisi oleh anggota yang bertanggung jawab.]`

#### I. Output
`[Diisi oleh anggota yang bertanggung jawab.]`

#### J. Aturan Bisnis (*Business Rules*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### K. Kriteria Penerimaan (*Acceptance Criteria*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### L. Skenario Pengujian (*Test Scenario*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### M. Catatan dan Hal yang Memerlukan Konfirmasi
`[Diisi oleh anggota yang bertanggung jawab.]`

---

### 3.2 FR-002 — Pengelolaan Sesi Booth dan Petugas

#### A. Identitas Kebutuhan
| Informasi | Keterangan |
| :--- | :--- |
| **ID Requirement** | FR-002 |
| **Nama Requirement** | Pengelolaan Sesi Booth dan Petugas |
| **Modul** | TBD |
| **Aktor** | TBD |
| **Prioritas** | TBD |
| **Status** | Draft |

#### B. Deskripsi
`[Diisi oleh anggota yang bertanggung jawab.]`

#### C. Aktor yang Terlibat
`[Diisi oleh anggota yang bertanggung jawab.]`

#### D. Prakondisi (*Precondition*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### E. Alur Utama (*Main Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### F. Alur Alternatif (*Alternative Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### G. Alur Pengecualian (*Exception Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### H. Input
`[Diisi oleh anggota yang bertanggung jawab.]`

#### I. Output
`[Diisi oleh anggota yang bertanggung jawab.]`

#### J. Aturan Bisnis (*Business Rules*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### K. Kriteria Penerimaan (*Acceptance Criteria*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### L. Skenario Pengujian (*Test Scenario*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### M. Catatan dan Hal yang Memerlukan Konfirmasi
`[Diisi oleh anggota yang bertanggung jawab.]`

---

### 3.3 FR-003 — Sinkronisasi Data Donasi ke Sistem Pusat

#### A. Identitas Kebutuhan
| Informasi | Keterangan |
| :--- | :--- |
| **ID Requirement** | FR-003 |
| **Nama Requirement** | Sinkronisasi Data Donasi ke Sistem Pusat |
| **Modul** | TBD |
| **Aktor** | TBD |
| **Prioritas** | TBD |
| **Status** | Draft |

#### B. Deskripsi
`[Diisi oleh anggota yang bertanggung jawab.]`

#### C. Aktor yang Terlibat
`[Diisi oleh anggota yang bertanggung jawab.]`

#### D. Prakondisi (*Precondition*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### E. Alur Utama (*Main Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### F. Alur Alternatif (*Alternative Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### G. Alur Pengecualian (*Exception Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### H. Input
`[Diisi oleh anggota yang bertanggung jawab.]`

#### I. Output
`[Diisi oleh anggota yang bertanggung jawab.]`

#### J. Aturan Bisnis (*Business Rules*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### K. Kriteria Penerimaan (*Acceptance Criteria*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### L. Skenario Pengujian (*Test Scenario*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### M. Catatan dan Hal yang Memerlukan Konfirmasi
`[Diisi oleh anggota yang bertanggung jawab.]`

---

### 3.4 FR-004 — Penanganan Pengiriman Data Duplikat

#### A. Identitas Kebutuhan
| Informasi | Keterangan |
| :--- | :--- |
| **ID Requirement** | FR-004 |
| **Nama Requirement** | Penanganan Pengiriman Data Duplikat |
| **Modul** | TBD |
| **Aktor** | TBD |
| **Prioritas** | TBD |
| **Status** | Draft |

#### B. Deskripsi
`[Diisi oleh anggota yang bertanggung jawab.]`

#### C. Aktor yang Terlibat
`[Diisi oleh anggota yang bertanggung jawab.]`

#### D. Prakondisi (*Precondition*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### E. Alur Utama (*Main Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### F. Alur Alternatif (*Alternative Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### G. Alur Pengecualian (*Exception Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### H. Input
`[Diisi oleh anggota yang bertanggung jawab.]`

#### I. Output
`[Diisi oleh anggota yang bertanggung jawab.]`

#### J. Aturan Bisnis (*Business Rules*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### K. Kriteria Penerimaan (*Acceptance Criteria*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### L. Skenario Pengujian (*Test Scenario*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### M. Catatan dan Hal yang Memerlukan Konfirmasi
`[Diisi oleh anggota yang bertanggung jawab.]`

---

### 3.5 FR-005 — Penerbitan Tanda Terima Sementara

#### A. Identitas Kebutuhan
| Informasi | Keterangan |
| :--- | :--- |
| **ID Requirement** | FR-005 |
| **Nama Requirement** | Penerbitan Tanda Terima Sementara |
| **Modul** | TBD |
| **Aktor** | TBD |
| **Prioritas** | TBD |
| **Status** | Draft |

#### B. Deskripsi
`[Diisi oleh anggota yang bertanggung jawab.]`

#### C. Aktor yang Terlibat
`[Diisi oleh anggota yang bertanggung jawab.]`

#### D. Prakondisi (*Precondition*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### E. Alur Utama (*Main Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### F. Alur Alternatif (*Alternative Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### G. Alur Pengecualian (*Exception Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### H. Input
`[Diisi oleh anggota yang bertanggung jawab.]`

#### I. Output
`[Diisi oleh anggota yang bertanggung jawab.]`

#### J. Aturan Bisnis (*Business Rules*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### K. Kriteria Penerimaan (*Acceptance Criteria*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### L. Skenario Pengujian (*Test Scenario*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### M. Catatan dan Hal yang Memerlukan Konfirmasi
`[Diisi oleh anggota yang bertanggung jawab.]`

---

### 3.6 FR-006 — Ringkasan Penutupan Sesi Booth

#### A. Identitas Kebutuhan
| Informasi | Keterangan |
| :--- | :--- |
| **ID Requirement** | FR-006 |
| **Nama Requirement** | Ringkasan Penutupan Sesi Booth |
| **Modul** | TBD |
| **Aktor** | TBD |
| **Prioritas** | TBD |
| **Status** | Draft |

#### B. Deskripsi
`[Diisi oleh anggota yang bertanggung jawab.]`

#### C. Aktor yang Terlibat
`[Diisi oleh anggota yang bertanggung jawab.]`

#### D. Prakondisi (*Precondition*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### E. Alur Utama (*Main Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### F. Alur Alternatif (*Alternative Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### G. Alur Pengecualian (*Exception Flow*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### H. Input
`[Diisi oleh anggota yang bertanggung jawab.]`

#### I. Output
`[Diisi oleh anggota yang bertanggung jawab.]`

#### J. Aturan Bisnis (*Business Rules*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### K. Kriteria Penerimaan (*Acceptance Criteria*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### L. Skenario Pengujian (*Test Scenario*)
`[Diisi oleh anggota yang bertanggung jawab.]`

#### M. Catatan dan Hal yang Memerlukan Konfirmasi
`[Diisi oleh anggota yang bertanggung jawab.]`

---

## BAB IV — KANDIDAT KEBUTUHAN PENDUKUNG

Bagian ini memuat kebutuhan pendukung yang ditemukan dari penelaahan SRS Master. Kebutuhan tersebut belum otomatis menjadi *Functional Requirement* utama dan perlu ditinjau kembali sebelum dimasukkan ke dalam dokumen.

| ID | Kandidat Kebutuhan Pendukung | FR Terkait | Keterangan |
| :--- | :--- | :---: | :--- |
| **KP-01** | Validasi Data Donasi | FR-001 | Perlu ditinjau apakah menjadi bagian dari pencatatan donasi atau kebutuhan terpisah. |
| **KP-02** | Form Pencatatan Donasi | FR-001 | Perlu ditinjau sebagai bagian dari proses pencatatan donasi. |
| **KP-03** | Pengelolaan ID Referensi Eksternal QRIS dan EDC | FR-001 | Perlu dikonfirmasi kebutuhan pencatatan referensi transaksi dari metode pembayaran terkait. |
| **KP-04** | Pemantauan Status Jaringan dan Antrean Sinkronisasi | FR-003 | Perlu ditinjau sebagai bagian dari proses sinkronisasi. |
| **KP-05** | Penanganan Kegagalan dan Percobaan Ulang Sinkronisasi | FR-003 | Perlu dikonfirmasi mekanisme penanganan kegagalan sinkronisasi. |
| **KP-06** | Pengelolaan Riwayat Transaksi | FR-001 / FR-003 | Perlu dikonfirmasi kebutuhan pencatatan dan penelusuran riwayat transaksi. |
| **KP-07** | Pengelolaan Hak Akses Petugas | FR-002 | Perlu dikonfirmasi pembagian hak akses dan kewenangan petugas. |

> **Catatan:** Daftar ini merupakan hasil identifikasi awal, bukan daftar kebutuhan yang telah disetujui. Sebagian kandidat dapat menjadi subfungsi atau bagian dari alur FR utama, bukan FR tersendiri.

---

## BAB V — KEBUTUHAN NONFUNGSIONAL

### 5.1 Kategori Kebutuhan Nonfungsional
Kebutuhan nonfungsional digunakan untuk mendokumentasikan kualitas dan batasan sistem yang mendukung pelaksanaan proses penerimaan donasi luring.

Kategori yang perlu ditinjau meliputi:

| No. | Kategori | Fokus Pembahasan |
| :---: | :--- | :--- |
| 1 | Keamanan (*Security*) | Perlindungan data dan keamanan akses sistem. |
| 2 | Keandalan (*Reliability*) | Kemampuan sistem menjalankan proses pencatatan dan sinkronisasi secara andal. |
| 3 | Kinerja (*Performance*) | Waktu respons dan kemampuan sistem memproses data. |
| 4 | Kompatibilitas (*Compatibility*) | Kesesuaian sistem dengan perangkat dan lingkungan operasional. |
| 5 | Kemudahan Penggunaan (*Usability*) | Kemudahan petugas dalam menggunakan sistem. |
| 6 | Integritas Data (*Data Integrity*) | Konsistensi dan keutuhan data donasi. |
| 7 | Privasi (*Privacy*) | Perlindungan informasi donatur. |

### 5.2 Daftar Kebutuhan Nonfungsional

| ID | Kategori | Deskripsi Kebutuhan | Prioritas | Status |
| :--- | :--- | :--- | :---: | :---: |
| **NFR-001** | Security | `[Diisi berdasarkan hasil analisis dan konfirmasi]` | TBD | Draft |
| **NFR-002** | Reliability | `[Diisi berdasarkan hasil analisis dan konfirmasi]` | TBD | Draft |
| **NFR-003** | Performance | `[Diisi berdasarkan hasil analisis dan konfirmasi]` | TBD | Draft |
| **NFR-004** | Compatibility | `[Diisi berdasarkan hasil analisis dan konfirmasi]` | TBD | Draft |
| **NFR-005** | Usability | `[Diisi berdasarkan hasil analisis dan konfirmasi]` | TBD | Draft |
| **NFR-006** | Data Integrity | `[Diisi berdasarkan hasil analisis dan konfirmasi]` | TBD | Draft |
| **NFR-007** | Privacy | `[Diisi berdasarkan hasil analisis dan konfirmasi]` | TBD | Draft |

---

## BAB VI — ATURAN BISNIS

### 6.1 Identifikasi Aturan Bisnis
Aturan bisnis merupakan ketentuan yang perlu diperhatikan dalam pelaksanaan proses penerimaan donasi luring.

Aturan bisnis akan ditentukan berdasarkan:
1. Kebijakan operasional BMTZ.
2. Prosedur penerimaan donasi di booth.
3. Ketentuan pencatatan dan pengelolaan data donasi.
4. Ketentuan pengelolaan sesi booth.
5. Ketentuan sinkronisasi data ke sistem pusat.
6. Ketentuan penerbitan tanda terima sementara.
7. Ketentuan penutupan sesi dan penyusunan ringkasan donasi.

### 6.2 Daftar Aturan Bisnis

| ID | Aturan Bisnis | FR Terkait | Status |
| :--- | :--- | :---: | :---: |
| **BR-001** | `[Diisi berdasarkan hasil konfirmasi]` | TBD | Draft |
| **BR-002** | `[Diisi berdasarkan hasil konfirmasi]` | TBD | Draft |
| **BR-003** | `[Diisi berdasarkan hasil konfirmasi]` | TBD | Draft |
| **BR-004** | `[Diisi berdasarkan hasil konfirmasi]` | TBD | Draft |

---

## BAB VII — KEBUTUHAN DATA

### 7.1 Identifikasi Kebutuhan Data
Bagian ini digunakan untuk mengidentifikasi data yang dibutuhkan dalam pelaksanaan setiap fungsi pada Subsistem Penerimaan Donasi Luring.

Identifikasi kebutuhan data perlu memperhatikan:
1. Data donasi.
2. Data donatur.
3. Data metode pembayaran.
4. Data referensi transaksi.
5. Data sesi booth.
6. Data petugas.
7. Data sinkronisasi.
8. Data ringkasan penutupan sesi.

### 7.2 Daftar Kebutuhan Data

| ID | Nama Data | Deskripsi | FR Terkait | Status |
| :--- | :--- | :--- | :---: | :---: |
| **DATA-001** | Data Donasi | Informasi yang berkaitan dengan transaksi donasi. | TBD | Draft |
| **DATA-002** | Data Donatur | Informasi yang berkaitan dengan pihak pemberi donasi. | TBD | Draft |
| **DATA-003** | Data Metode Pembayaran | Informasi metode pembayaran yang digunakan dalam transaksi donasi. | TBD | Draft |
| **DATA-004** | Data Referensi Transaksi | Informasi nomor atau identitas referensi transaksi. | TBD | Draft |
| **DATA-005** | Data Sesi Booth | Informasi mengenai sesi operasional booth. | TBD | Draft |
| **DATA-006** | Data Petugas | Informasi mengenai petugas yang bertugas pada sesi booth. | TBD | Draft |
| **DATA-007** | Data Sinkronisasi | Informasi mengenai proses pengiriman data ke sistem pusat. | TBD | Draft |
| **DATA-008** | Data Ringkasan Penutupan | Informasi rekapitulasi donasi berdasarkan metode pembayaran pada penutupan sesi. | TBD | Draft |

> **Catatan:** Daftar di atas merupakan identifikasi awal. Struktur atribut, relasi, dan penyimpanan data harus disesuaikan dengan rancangan sistem dan hasil konfirmasi.

---

## BAB VIII — AKTOR DAN HAK AKSES

### 8.1 Identifikasi Aktor
Aktor merupakan pihak yang berinteraksi dengan Subsistem Penerimaan Donasi Luring. Aktor dan kewenangannya perlu dikonfirmasi berdasarkan prosedur operasional BMTZ.

| ID | Aktor | Deskripsi | Status |
| :--- | :--- | :--- | :--- |
| **ACT-001** | Petugas Booth | Pihak yang menjalankan aktivitas penerimaan donasi di booth. | Perlu konfirmasi detail kewenangan |
| **ACT-002** | Penanggung Jawab Booth | Pihak yang berkaitan dengan pengelolaan atau pengawasan sesi booth. | Perlu konfirmasi keberadaan dan kewenangan |
| **ACT-003** | Sistem Pusat | Sistem tujuan sinkronisasi data donasi. | Perlu konfirmasi integrasi |

### 8.2 Matriks Hak Akses

| Aktivitas | Petugas Booth | Penanggung Jawab Booth | Sistem Pusat |
| :--- | :---: | :---: | :---: |
| Pencatatan donasi | TBD | TBD | TBD |
| Pembukaan sesi booth | TBD | TBD | TBD |
| Penutupan sesi booth | TBD | TBD | TBD |
| Sinkronisasi data | TBD | TBD | TBD |
| Penerbitan tanda terima sementara | TBD | TBD | TBD |
| Melihat ringkasan penutupan sesi | TBD | TBD | TBD |

> **Catatan:** Matriks ini masih bersifat awal. Hak akses tidak boleh ditetapkan sebelum kewenangan masing-masing aktor dikonfirmasi.

---

## BAB IX — PEMETAAN SRS MASTER

### 9.1 Tujuan Pemetaan
Pemetaan dilakukan untuk menghubungkan kebutuhan yang tercantum dalam SRS Master dengan enam *Functional Requirements* utama dalam dokumen ini. Pemetaan diperlukan agar tidak terjadi kehilangan kebutuhan, pengulangan fungsi, atau perubahan ruang lingkup yang tidak disepakati.

### 9.2 Matriks Pemetaan SRS Master

| ID FR SRS Master | Nama FR SRS Master | Pemetaan Awal | Keterangan |
| :--- | :--- | :---: | :--- |
| **FR-001** | Pencatatan Donasi Saat Perangkat Luring | FR-001 | Berkaitan dengan pencatatan donasi secara offline. |
| **FR-002** | Form Pencatatan Donasi | FR-001 | Kandidat bagian dari proses pencatatan donasi. |
| **FR-003** | Validasi Input Donasi | FR-001 | Kandidat kebutuhan pendukung pencatatan donasi. |
| **FR-004** | ID Referensi Eksternal untuk QRIS dan EDC | FR-001 | Perlu dikonfirmasi sebagai bagian dari pencatatan donasi. |
| **FR-005** | Pengelolaan Sesi Booth | FR-002 | Berkaitan dengan pengelolaan sesi booth. |
| **FR-006** | Sinkronisasi Otomatis Antrean Luring | FR-003 | Berkaitan dengan sinkronisasi data ke sistem pusat. |
| **FR-007** | Status Jaringan, Antrean Sinkronisasi, dan Sinkronisasi Manual | FR-003 | Kandidat detail pendukung proses sinkronisasi. |
| **FR-008** | Retry Sinkronisasi yang Gagal | FR-003 | Kandidat detail pendukung penanganan kegagalan sinkronisasi. |
| **FR-009** | Penolakan Duplikasi (*Idempotency*) | FR-004 | Berkaitan dengan penanganan pengiriman data duplikat. |
| **FR-010** | Serah Terima Kas Berjenjang | Belum ditetapkan | Perlu konfirmasi batas cakupan proses serah terima kas. |
| **FR-011** | Selisih Kas dan Jejak Audit | Belum ditetapkan | Perlu konfirmasi apakah pengelolaan selisih kas termasuk ruang lingkup. |
| **FR-012** | Bukti Donasi Elektronik (*E-Receipt*) | FR-005 | Perlu disesuaikan dengan cakupan tanda terima sementara, bukan bukti donasi resmi. |
| **FR-013** | Laporan Penutupan Booth | FR-006 | Berkaitan dengan ringkasan penutupan sesi berdasarkan metode pembayaran. |
| **FR-014** | Enkripsi dan Penghapusan Data Donatur Lokal | Lintas kebutuhan / NFR | Perlu ditinjau sebagai kebutuhan keamanan dan privasi. |

> **Catatan:** Pemetaan di atas merupakan pemetaan awal untuk keperluan analisis. Pemetaan final perlu disesuaikan dengan isi SRS Master, ruang lingkup workbook, dan hasil konfirmasi dosen atau pihak BMTZ.

---

## BAB X — HAL YANG MEMERLUKAN KONFIRMASI

Beberapa hal masih memerlukan konfirmasi sebelum kebutuhan ditetapkan sebagai kebutuhan final.

| No. | Hal yang Perlu Dikonfirmasi | Tujuan Konfirmasi | Status |
| :---: | :--- | :--- | :---: |
| 1 | Prioritas masing-masing FR | Menentukan tingkat kepentingan setiap kebutuhan. | Belum dikonfirmasi |
| 2 | Pembagian modul untuk enam FR utama | Memastikan pemetaan FR dengan modul pada SRS Master. | Belum dikonfirmasi |
| 3 | Validasi dan form pencatatan donasi | Memastikan apakah keduanya menjadi bagian FR-001 atau kebutuhan terpisah. | Belum dikonfirmasi |
| 4 | Pengelolaan referensi QRIS dan EDC | Memastikan kebutuhan pencatatan referensi transaksi. | Belum dikonfirmasi |
| 5 | Pemantauan antrean dan retry sinkronisasi | Memastikan detail fungsi yang termasuk dalam FR-003. | Belum dikonfirmasi |
| 6 | Serah terima kas berjenjang | Memastikan apakah proses serah terima termasuk ruang lingkup subsistem. | Belum dikonfirmasi |
| 7 | Penanganan selisih kas | Memastikan apakah pengelolaan selisih kas termasuk ruang lingkup subsistem. | Belum dikonfirmasi |
| 8 | Tanda terima sementara dan bukti donasi resmi | Memastikan batas tanggung jawab dengan subsistem Akun Donatur dan Bukti Donasi. | Belum dikonfirmasi |
| 9 | Kebutuhan keamanan dan penghapusan data lokal | Memastikan ketentuan keamanan dan privasi yang berlaku. | Belum dikonfirmasi |
| 10 | Aktor dan hak akses | Memastikan pihak yang dapat menjalankan setiap aktivitas. | Belum dikonfirmasi |

---

## BAB XI — PENUTUP

### 11.1 Kesimpulan
Dokumen Requirement Subsistem Penerimaan Donasi Luring disusun sebagai acuan pendokumentasian kebutuhan sistem berdasarkan ruang lingkup proyek dan SRS Master BMTZ.

Dokumen ini mencakup enam kelompok *Functional Requirements* utama, kebutuhan nonfungsional, aturan bisnis, kebutuhan data, aktor, serta pemetaan terhadap SRS Master. Seluruh kebutuhan yang belum mendapatkan konfirmasi akan ditinjau dan disesuaikan sebelum dokumen ditetapkan sebagai versi final.

### 11.2 Riwayat Perubahan Dokumen

| Versi | Tanggal | Deskripsi Perubahan | Penanggung Jawab |
| :---: | :--- | :--- | :---: |
| **0.1** | 28 November 2026 | Penyusunan awal struktur Dokumen Requirement berdasarkan workbook proyek dan SRS Master. | Tim |
| **0.2** | TBD | Pengisian detail *Functional Requirements* dan penyesuaian berdasarkan hasil konfirmasi. | Tim |
| **1.0** | TBD | Finalisasi dokumen setelah proses review dan persetujuan. | Tim |

---
*Akhir Dokumen*

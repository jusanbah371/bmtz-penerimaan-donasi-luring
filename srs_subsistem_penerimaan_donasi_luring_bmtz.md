# SRS Subsistem Penerimaan Donasi Luring, Baitulmal Tazkia (BMTZ)

**Versi 1.1.0 · 12 November 2026 · Tim Analis Kelompok 6**

---

## Table of Contents

- [Informasi Dokumen](#informasi-dokumen)
- [Riwayat Revisi](#riwayat-revisi)
- [1. Pendahuluan](#1-pendahuluan)
  - [1.1 Purpose (Tujuan)](#11-purpose-tujuan)
  - [1.2 Scope (Ruang Lingkup)](#12-scope-ruang-lingkup)
  - [1.3 Product perspective (Perspektif Produk)](#13-product-perspective-perspektif-produk)
  - [1.4 Product functions (Fungsi Produk)](#14-product-functions-fungsi-produk)
  - [1.5 User characteristics (Karakteristik Pengguna)](#15-user-characteristics-karakteristik-pengguna)
  - [1.6 Limitations (Batasan)](#16-limitations-batasan)
  - [1.7 Assumptions and dependencies (Asumsi dan Ketergantungan)](#17-assumptions-and-dependencies-asumsi-dan-ketergantungan)
  - [1.8 Apportioning of requirements (Prioritas Kebutuhan)](#18-apportioning-of-requirements-prioritas-kebutuhan)
- [2. References (Referensi)](#2-references-referensi)
- [3. Specific requirements (Persyaratan Spesifik)](#3-specific-requirements-persyaratan-spesifik)
  - [3.1 External interfaces (Antarmuka Eksternal)](#31-external-interfaces-antarmuka-eksternal)
  - [3.2 Functions (Persyaratan Fungsional)](#32-functions-persyaratan-fungsional)
  - [3.3 Usability requirements (Persyaratan Kegunaan)](#33-usability-requirements-persyaratan-kegunaan)
  - [3.4 Performance requirements (Persyaratan Kinerja)](#34-performance-requirements-persyaratan-kinerja)
  - [3.5 Logical database requirements (Persyaratan Basis Data Logis)](#35-logical-database-requirements-persyaratan-basis-data-logis)
  - [3.6 Design constraints (Batasan Desain)](#36-design-constraints-batasan-desain)
  - [3.7 Standards compliance (Kepatuhan pada Standar)](#37-standards-compliance-kepatuhan-pada-standar)
  - [3.8 Software system attributes (Atribut Sistem Perangkat Lunak)](#38-software-system-attributes-atribut-sistem-perangkat-lunak)
  - [3.9 Supporting information (Informasi Pendukung)](#39-supporting-information-informasi-pendukung)
- [4. Verification (Verifikasi)](#4-verification-verifikasi)
- [5. Appendices (Lampiran)](#5-appendices-lampiran)
  - [5.1 Glosarium istilah domain](#51-glosarium-istilah-domain)
  - [5.2 Akronim dan singkatan](#52-akronim-dan-singkatan)
  - [5.3 Requirements Traceability Matrix (RTM)](#53-requirements-traceability-matrix-rtm)
  - [5.4 Isu terbuka dan kandidat change request](#54-isu-terbuka-dan-kandidat-change-request)
  - [5.5 Pemetaan ke ISO/IEC/IEEE 29148](#55-pemetaan-ke-isoiecieee-29148)
  - [5.6 Persetujuan](#56-persetujuan)
  - [5.7 Notasi BPMN 2.0 XML (as-is)](#57-notasi-bpmn-20-xml-as-is)

---

## Informasi Dokumen

| Item | Isi |
| :--- | :--- |
| **Proyek** | Subsistem Penerimaan Donasi Luring (Offline-First Donation Booth System), Baitulmal Tazkia (BMTZ) |
| **ID dokumen** | BMTZ-SRS-OFFLINE-001 |
| **Kelompok** | Kelompok 6, Klaster Kanal dan Luring |
| **Program studi** | Sistem Informasi STMIK Tazkia, Gasal 2026/2027 |
| **Standar acuan** | ISO/IEC/IEEE 29148:2018 (subklausul 8.5.2 dan 9.6); pemetaan bab di 5.5 |
| **Acuan kualitas tambahan** | ISO/IEC 25010:2023 dan Undang-Undang Nomor 27 Tahun 2022 (PDP) |
| **Versi** | 1.1.0 (gabungan SRS v1.0.0 dan dokumen Kebutuhan Fungsional) |
| **Tanggal dokumen** | 12 November 2026 |
| **Penulis** | Tim Analis Kelompok 6 |
| **Status** | Baseline candidate. Belum ada sign-off PIC BMTZ. Butir bertanda `[TBD]` menunggu walkthrough; butir bertanda `[USULAN]` ditambahkan saat penggabungan dan belum dikonfirmasi |
| **Sign-off PIC** | Belum (lihat 5.6) |

## Riwayat Revisi

| Versi | Tanggal | Perubahan | Penulis | Status |
| :--- | :--- | :--- | :--- | :--- |
| **0.1** | 21/10/2026 | Draf awal struktur ISO 29148 berbasis analisis awal workbook | Tim Analis Kelompok 6 | Draft Review |
| **0.9** | 04/11/2026 | Pelengkapan notasi BPMN XML, kamus data rinci, UI mockup, dan NFR terukur | Tim Analis Kelompok 6 | Internal Review |
| **1.0.0** | 04/11/2026 | Pembekuan baseline candidate SRS Minggu 4 untuk walkthrough PIC dan dosen | Kelompok 6 dan PIC BMTZ | Ready for Sign-Off |
| **1.1.0** | 12/11/2026 | Penggabungan SRS v1.0.0 dengan dokumen Kebutuhan Fungsional (6 FR menjadi 14 FR); penyusunan ulang bab; penambahan diagram Mermaid (proses as-is dan to-be, konteks, modul, use case, ERD, status, sekuens); RTM disusun ulang dengan ID task as-is | Tim Analis Kelompok 6 | Draft Review |

> **Catatan penggabungan:** Penomoran FR mengikuti dokumen Kebutuhan Fungsional (`FR-001` sampai `FR-014`). Enam FR pada SRS v1.0.0 dipetakan ke penomoran baru di 5.3.1. Butir yang tidak ada pada kedua sumber dan ditambahkan penyusun diberi label `[USULAN]`; isu yang ditemukan saat penggabungan dicatat di 5.4.
>
> **Data fiktif:** Seluruh nama, nomor, dan nominal pada contoh layar dan acceptance criteria adalah data fiktif untuk ilustrasi.
>
> **Label status:** `[TBD]` = menunggu konfirmasi PIC pada walkthrough. `[USULAN]` = usulan penyusun. `[BASELINE]` = berasal dari SRS v1.0.0 atau dokumen FR tanpa perubahan makna.

---

## 1. Pendahuluan

### 1.1 Purpose (Tujuan)
Dokumen ini menetapkan kebutuhan fungsional dan nonfungsional Subsistem Penerimaan Donasi Luring (*Offline-First Donation Booth System*) milik Baitulmal Tazkia (BMTZ). Subsistem ini membantu petugas booth mencatat donasi di lokasi acara tanpa bergantung pada koneksi internet, menyinkronkannya ke server pusat tanpa data ganda, mencatat serah terima kas secara berjenjang beserta jejak audit selisih, menerbitkan bukti donasi elektronik, dan menyajikan laporan penutupan booth.

**Sasaran pembaca dan bagian yang paling perlu dibaca:**

| Pembaca | Kebutuhan | Bagian utama |
| :--- | :--- | :--- |
| **Dosen penguji dan pembimbing (MISI.304 dan MISI.305)** | Verifikasi kepatuhan terhadap ISO/IEC/IEEE 29148:2018 dan bukti pemenuhan CMMI Level 3 (*Requirements Development* dan *Requirements Management*) | 1.2, 3.2, Bab 4, 5.3, 5.5 |
| **Pengembang dan tim konstruksi (MISI.302 dan MISI.303)** | Masukan untuk Class Diagram, Sequence Diagram, skema database ORM, REST API contract, dan unit test | 3.1, 3.2, 3.5, 3.6, 3.8 |
| **Tim pendamping Semester 5 (MISI.501)** | Evaluasi arsitektur (Review Checkpoint RC-1 sampai RC-6), integrasi deployment, dan audit keamanan | 1.3, 3.6, 3.8 |
| **Klien / PIC Baitulmal Tazkia** | Landasan komitmen formal (*sign-off*) atas lingkup yang akan dibangun | 1.2, 1.3, 1.4, 3.2.1, 5.6 |

### 1.2 Scope (Ruang Lingkup)
**Nama produk:** Subsistem Penerimaan Donasi Luring BMTZ.

**Dalam lingkup:**
- **Pencatatan donasi offline-first:** Donasi tunai, QRIS, dan kartu (EDC manual) dicatat pada perangkat petugas booth tanpa bergantung pada koneksi internet yang konstan.
- **Sesi booth:** Pembukaan dan penutupan sesi, serta pengaitan setiap donasi dengan sesi aktif.
- **Sinkronisasi dan penanganan antrean:** Antrean transaksi dikirim otomatis ke backend pusat saat jaringan pulih, dilengkapi *idempotency key* untuk mencegah data ganda.
- **Serah terima kas berjenjang:** Pencatatan dan verifikasi serah terima uang tunai dari Petugas Booth ke Koordinator Lapangan, lalu ke Bagian Keuangan Pusat, beserta jejak audit selisih (*discrepancy log*).
- **Bukti donasi elektronik (*e-receipt*):** Penerbitan otomatis lewat WhatsApp bagi donatur yang memberikan nomor kontak valid.
- **Laporan penutupan (*closing report*):** Rekapitulasi transaksi booth per sesi kasir dan per acara.
- **Perlindungan data donatur:** Pada penyimpanan lokal (enkripsi dan penghapusan otomatis setelah sinkron).

**Tetap manual `[USULAN, belum dikonfirmasi PIC]`:**
- Penerimaan uang tunai dan penyerahan fisik uang antarperan; sistem hanya mencatat dan membandingkan hasil hitung fisik dengan catatan sistem.
- Penghitungan uang tunai fisik oleh manusia.

**Di luar lingkup:**
- Perangkat keras EDC (*Electronic Data Capture*) fisik dan negosiasi kontrak dengan penyedia merchant kartu kredit/debit.
- Pencatatan jurnal umum akuntansi keuangan (dikelola Subsistem Balaka / Keuangan).
- Pengelolaan kampanye penggalangan dana dan target program donasi (dikelola Subsistem Manajemen Kampanye).

**Batas sistem:** Aplikasi berjalan di sisi perangkat petugas (Web/PWA Client) dengan IndexedDB lokal dan backend API mandiri. Setiap subsistem memiliki database dan deployment sendiri; komunikasi antarsubsistem hanya melalui REST API Contract tanpa *foreign key* lintas database.

#### 1.2.1 Tujuan bisnis (Business Goals)

| ID | Tujuan bisnis | Metrik keberhasilan terukur |
| :--- | :--- | :--- |
| **BG-01** | Mendukung pencatatan donasi booth luring tanpa bergantung pada jaringan internet | 100% donasi tetap tercatat di lokasi berjaringan buruk (*zero data loss* lokal) |
| **BG-02** | Menghilangkan duplikasi data donasi akibat retry jaringan saat sinkronisasi | 0% data ganda di database pusat (100% *idempotency pass*) |
| **BG-03** | Menyediakan jejak audit serah terima uang tunai yang akuntabel | 100% transaksi tunai dapat ditelusuri penyerah, penerima, dan selisihnya |
| **BG-04** | Mempercepat pencatatan donasi di lokasi acara yang ramai | Input satu donasi tunai tanpa data donatur kurang dari 5 detik |
| **BG-05** | Menyediakan transparansi laporan penutupan kasir per sesi booth | Rekap penutupan sesi tersedia begitu kasir ditutup |

### 1.3 Product perspective (Perspektif Produk)

#### 1.3.1 Proses bisnis: kondisi sekarang (as-is) dan usulan (to-be) `[DRAF]`
Proses *as-is* diturunkan dari model BPMN 2.0 yang notasi XML-nya ada di 5.7 (dapat dibuka di `demo.bpmn.io`). Diagram di bawah menyajikan model yang sama dalam Mermaid, dengan satu swimlane per peran. Nama peran dan urutan rinci belum divalidasi PIC. ID task (`T-01` sampai `T-07`) dipakai di RTM (5.3) dan dipertahankan stabil.

**Kondisi sekarang (as-is):**

```mermaid
flowchart TD
    subgraph Petugas["Petugas Booth"]
        Start(["Donatur datang ke booth"]) --> T01["T-01 Menerima uang / QRIS statis"]
        T01 --> T02["T-02 Mencatat donasi pada kertas / form nota"]
        T02 --> T03["T-03 Menyerahkan fisik uang ke koordinator di akhir sesi"]
    end
    subgraph Koordinator["Koordinator Lapangan"]
        T03 --> T04["T-04 Menghitung dan rekap total uang tunai"]
        T04 --> T05["T-05 Setor kas ke Bagian Keuangan Pusat"]
    end
    subgraph Keuangan["Bagian Keuangan"]
        T05 --> T06["T-06 Memverifikasi setoran kas"]
        T06 --> T07["T-07 Entri ulang data form kertas ke spreadsheet"]
        T07 --> End(["Donasi terbuka di spreadsheet"])
    end
```
*Gambar 1.1. Model proses as-is (setara BPMN 2.0, draf)*

**Usulan (to-be):** Diagram berikut menggambarkan alur usulan: pencatatan lokal, pengecekan jaringan, sinkronisasi dengan pengecekan *idempotency key*, *e-receipt*, dan serah terima kas dengan pemeriksaan selisih.

```mermaid
flowchart TD
    subgraph ClientApp["Petugas Booth (Client App)"]
        Start(["Mulai sesi booth"]) --> TerimaDonasi["Terima donasi dari donatur"]
        TerimaDonasi --> PilihMetode{"Pilih metode pembayaran"}
        PilihMetode -- Tunai --> InputTunai["Terima uang tunai dan input form"]
        PilihMetode -- QRIS / Kartu --> InputNonTunai["Tampilkan QRIS / catat referensi EDC"] --> InputForm["Input data transaksi"]
        InputTunai --> CekNet{"Cek jaringan internet"}
        InputForm --> CekNet
        CekNet -- Offline --> SimpanLokal["Simpan ke IndexedDB lokal dan buat UUID v7"]
        SimpanLokal --> StatusPending["Tampilkan status Pending Sync"]
        StatusPending --> OnlineKembali["Koneksi terhubung kembali"]
        OnlineKembali --> KirimAPI["Kirim API sync ke backend pusat"]
        CekNet -- Online --> KirimAPI
        
        SesiSelesai["Sesi selesai: hitung kas tunai fisik"] --> AjukanHandover["Serahkan kas dan ajukan handover"]
    end

    subgraph Backend["Subsistem Backend Luring"]
        KirimAPI --> CekIdem{"Cek idempotency key"}
        CekIdem -- Key baru --> SimpanDB["Validasi skema dan simpan ke DB pusat"]
        CekIdem -- Key sudah ada --> Return200["Kembalikan data lama 200 OK / lewati"]
        SimpanDB --> CekWA{"Ada nomor WhatsApp?"}
        CekWA -- Ya --> PicuWA["Picu notifikasi e-receipt"] --> UpdateSynced["Perbarui status SYNCED"]
        CekWA -- Tidak --> UpdateSynced
    end

    subgraph KoordKeu["Koordinator dan Keuangan"]
        AjukanHandover --> BukaHandover["Terima uang fisik dan buka menu handover"]
        BukaHandover --> BandingKas{"Bandingkan kas fisik dan sistem"}
        BandingKas -- Sesuai --> InputPIN["Input PIN otentikasi dan setujui"]
        BandingKas -- Selisih --> WajibCatatan["Wajib isi catatan alasan selisih"] --> InputPIN
        InputPIN --> SesiTerkunci(["Sesi booth terkunci dan ditutup"])
    end
```
*Gambar 1.2. Alur usulan (to-be)*

**Perbandingan task as-is dengan usulan:**

| ID | Task as-is | Pelaksana | Usulan (to-be) | Batas sistem |
| :--- | :--- | :--- | :--- | :--- |
| **T-01** | Menerima uang / QRIS statis | Petugas Booth | Donasi dicatat pada form PWA; transaksi QRIS dan EDC wajib memuat ID referensi eksternal | Penerimaan fisik tetap manual; pencatatan didukung |
| **T-02** | Mencatat donasi pada kertas / form nota | Petugas Booth | Form donasi digital tersimpan lokal dengan UUID v7 dan status `PENDING` | Didukung |
| **T-03** | Menyerahkan fisik uang ke koordinator di akhir sesi | Petugas Booth | Berita acara digital tahap `OFFICER_TO_COORD` | Penyerahan fisik tetap manual; pencatatan didukung |
| **T-04** | Menghitung dan rekap total uang tunai | Koordinator Lapangan | Sistem menghitung total kas menurut log; koordinator memasukkan kas fisik; selisih dihitung otomatis | Didukung |
| **T-05** | Setor kas ke Bagian Keuangan Pusat | Koordinator Lapangan | Berita acara digital tahap `COORD_TO_FINANCE` | Penyerahan fisik tetap manual; pencatatan didukung |
| **T-06** | Memverifikasi setoran kas | Bagian Keuangan | Verifikasi dan persetujuan dengan PIN pada berita acara | Didukung |
| **T-07** | Entri ulang data form kertas ke spreadsheet | Bagian Keuangan | Digantikan sinkronisasi otomatis dan Laporan Penutupan | Digantikan |

#### 1.3.2 Posisi di antara subsistem lain
Subsistem berjalan sebagai aplikasi mandiri dalam ekosistem BMTZ yang terdistribusi. Subsistem hanya bertukar data lewat kontrak REST API, tanpa *foreign key* lintas database.

```mermaid
flowchart TD
    PWA["Petugas Booth<br/>PWA Client + IndexedDB"] -- "HTTPS REST / JSON" --> Backend["Backend Subsistem Luring<br/>(Kelompok 6)"]
    Relawan["Subsistem Relawan dan<br/>Operasional Acara"] -- "IF-03" --> Backend
    Backend <-- "IF-02 QRIS" --> PG["Payment Gateway Artivisi"]
    Backend -- "IF-01" --> Donatur["Subsistem Donasi dan<br/>Akun Donatur"]
    Backend -- "IF-04" --> Rekon["Subsistem Rekonsiliasi<br/>dan Settlement"]
    Backend -- "IF-05 (usulan)" --> Notif["Notification Gateway<br/>WhatsApp"]
```
*Gambar 1.3. Konteks sistem*

| Pihak | Arah | Data |
| :--- | :--- | :--- |
| **Subsistem Donasi dan Akun Donatur** | Keluar | Identitas dan histori donatur pusat |
| **Payment Gateway Artivisi** | Dua arah | Kanal QRIS dan status transaksi QRIS |
| **Subsistem Relawan dan Operasional Acara** | Masuk | Penugasan petugas dan sesi booth |
| **Subsistem Rekonsiliasi dan Settlement** | Keluar | Sumber data audit setoran tunai dan QRIS |
| **Notification Gateway WhatsApp `[USULAN]`** | Keluar | Permintaan pengiriman *e-receipt* |

### 1.4 Product functions (Fungsi Produk)
Subsistem dibagi menjadi enam modul fungsional (`M1` sampai `M6`). Fungsi tiap modul dirinci lewat *use case* di 3.2.1 dan FR di 3.2.2.

```mermaid
flowchart TD
    subgraph Eksternal["Sistem eksternal"]
        RelawanExt["Relawan dan Operasional Acara"]
        DonasiExt["Donasi dan Akun Donatur"]
        RekonExt["Rekonsiliasi dan Settlement"]
        NotifExt["Notification Gateway WhatsApp"]
    end

    subgraph Peran["Peran pengguna"]
        Petugas["Petugas Booth"]
        Koord["Koordinator Lapangan"]
        Keu["Staf Keuangan Pusat"]
        Admin["System Administrator"]
    end

    subgraph Subsistem["Subsistem Penerimaan Donasi Luring"]
        M1["M1 Sesi booth"]
        M2["M2 Pencatatan donasi luring"]
        M3["M3 Sinkronisasi dan antrean"]
        M4["M4 Serah terima kas berjenjang"]
        M5["M5 Bukti donasi dan laporan penutupan"]
        M6["M6 Keamanan data lokal"]
    end

    RelawanExt --> M1
    Petugas --> M1
    Petugas --> M2
    Petugas --> M3
    Petugas --> M4
    Koord --> M4
    Koord --> M5
    Keu --> M4
    Keu --> M5
    Admin -.-> M3

    M1 --> M2
    M1 --> M4
    M6 -.-> M2
    M6 -.-> M3
    M2 --> M3
    M3 --> RekonExt
    M3 --> DonasiExt
    M3 --> M5
    M5 --> NotifExt
```
*Gambar 1.4. Peta modul*

| ID | Modul | Ringkasan fungsi | Use case | Kebutuhan |
| :--- | :--- | :--- | :--- | :--- |
| **M1** | Sesi booth | Membuka dan menutup sesi booth; mengaitkan donasi dengan sesi aktif | UC-01 | FR-005 |
| **M2** | Pencatatan donasi luring | Form donasi, validasi nominal dan kontak, ID referensi eksternal, penyimpanan lokal berstatus `PENDING` | UC-02 | FR-001, FR-002, FR-003, FR-004 |
| **M3** | Sinkronisasi dan antrean | Sinkronisasi otomatis dan manual, tampilan antrean, retry, penolakan duplikasi | UC-03, UC-04, UC-05 | FR-006, FR-007, FR-008, FR-009 |
| **M4** | Serah terima kas berjenjang | Berita acara petugas ke koordinator dan koordinator ke keuangan; selisih kas dan jejak audit | UC-06, UC-07 | FR-010, FR-011 |
| **M5** | Bukti donasi dan laporan penutupan | *e-Receipt* WhatsApp; laporan penutupan per sesi dan per acara | UC-08, UC-09 | FR-012, FR-013 |
| **M6** | Keamanan data lokal | Enkripsi data donatur di penyimpanan lokal dan penghapusan otomatis setelah `SYNCED` | UC-10 | FR-014 |

### 1.5 User characteristics (Karakteristik Pengguna)

| Peran | Keahlian teknis | Tanggung jawab utama | Akses sistem | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Petugas Booth (relawan)** | Dasar (pengguna awam) | Mencatat transaksi donasi, menjaga fisik kas, memulai penutupan sesi booth | Mobile PWA: input donasi, lihat antrean offline, permintaan tutup sesi | `[BASELINE]` |
| **Koordinator Lapangan** | Menengah | Mengawasi booth, menerima serah terima kas dari petugas, rekap per acara | Mobile/Web: setujui handover, log selisih, ringkasan acara | `[BASELINE]` |
| **Staf Keuangan Pusat** | Tinggi (akuntan) | Memverifikasi setoran akhir dari koordinator, audit selisih kasir | Web Admin: persetujuan handover keuangan, audit settlement | `[BASELINE]` |
| **System Administrator** | Sangat tinggi (IT Ops) | Pengelolaan penugasan booth, konfigurasi API key, monitoring error log sinkronisasi | Portal Admin akses penuh | `[BASELINE]`; belum ada FR (lihat OI-05) |
| **Donatur** | Beragam | Menerima *e-receipt* bila memberikan nomor kontak; bukan pengguna sistem | Tidak ada | `[USULAN]` |

### 1.6 Limitations (Batasan)
- Subsistem harus tetap berfungsi pada koneksi tidak stabil (3G/4G buruk) atau sepenuhnya *offline* selama acara berlangsung.
- Data donatur (nama dan kontak) termasuk data pribadi menurut Undang-Undang Nomor 27 Tahun 2022; kontak donatur bersifat opsional (prinsip minimisasi data).
- Kredensial, token, dan *secret key* tidak boleh disimpan di repository Git.
- Data subsistem lain hanya boleh diakses lewat REST API, bukan lewat database langsung.
- Perangkat EDC fisik dan kontrak merchant berada di luar tanggung jawab proyek ini.
- Platform backend (Node.js atau Java Spring Boot) belum ditetapkan `[TBD]`; lihat `DC-05`.

### 1.7 Assumptions and dependencies (Asumsi dan Ketergantungan)

| ID | Asumsi atau ketergantungan | Status | Tindakan bila tidak terpenuhi `[USULAN]` |
| :--- | :--- | :--- | :--- |
| **DEP-01** | Kontrak API Donasi dan Akun Donatur siap dikonsumsi untuk sinkronisasi donatur pusat | Dependency (Minggu 5) | `IF-01` ditunda; sinkronisasi donatur pusat dijadwalkan ulang lewat *change control* |
| **DEP-02** | Payment Gateway Artivisi menyediakan endpoint validasi status QRIS | Dependency | Verifikasi QRIS memakai ID referensi yang dicatat manual |
| **DEP-03** | Data penugasan petugas booth diambil dari Subsistem Relawan dan Operasional Acara | Dependency | Penugasan petugas diinput manual oleh System Administrator |
| **ASM-01** | Perangkat petugas memiliki kapasitas penyimpanan lokal IndexedDB minimal 50 MB | Assumption validated | Kapasitas `NFR-PER-02` ditinjau ulang |
| **ASM-02** | Petugas menyinkronkan data selambat-lambatnya 12 jam setelah acara selesai | Operational rule | Koordinator menindaklanjuti antrean yang belum sinkron sebelum handover |

### 1.8 Apportioning of requirements (Prioritas Kebutuhan)
Prioritas memakai MoSCoW. Nilai bertanda `*` adalah usulan penyusun karena sumber tidak memberi prioritas eksplisit.

| Prioritas | Kebutuhan |
| :--- | :--- |
| **Must** | `FR-001`, `FR-006`, `FR-009`, `FR-010`, `FR-011`, `FR-013` (dari SRS v1.0.0); `FR-002*`, `FR-003*`, `FR-004*`, `FR-005*`, `FR-008*`, `FR-014*` |
| **Should** | `FR-012` (dari SRS v1.0.0); `FR-007*` |
| **Could** | `CR-CAND-01` (QRIS dinamis) dan `CR-CAND-02` (cetak struk Bluetooth), setelah disetujui lewat *change control* |
| **Won’t (semester ini)** | Perangkat EDC fisik; jurnal umum akuntansi; pengelolaan kampanye |

> **Kebutuhan yang mengubah proses:** Kebutuhan yang menambah, menghapus, atau mengubah urutan, pelaksana, atau aturan keputusan sebuah task tidak dimasukkan sebagai kebutuhan; dicatat sebagai kandidat *change request* di 5.4.

---

## 2. References (Referensi)

| No. | Rujukan | Keterangan |
| :--- | :--- | :--- |
| **1** | SRS Subsistem Penerimaan Donasi Luring BMTZ, ID BMTZ-SRS-OFFLINE-001, versi 1.0.0, 4 November 2026 | Sumber utama penggabungan |
| **2** | Dokumen Kebutuhan Fungsional Subsistem Penerimaan Donasi Luring BMTZ (`FR-001` sampai `FR-014`) | Sumber penomoran dan rumusan FR |
| **3** | ISO/IEC/IEEE 29148:2018, *Systems and software engineering, Life cycle processes, Requirements engineering* | Kerangka isi SRS (pemetaan di 5.5) |
| **4** | ISO/IEC 25010:2023, *Systems and software Quality Requirements and Evaluation (SQuaRE)* | Acuan atribut kualitas (3.3, 3.4, 3.8) |
| **5** | Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi | Kepatuhan 3.7 |
| **6** | Workbook Proyek Kelompok 6, Penerimaan Donasi Luring, STMIK Tazkia, Gasal 2026/2027 | Struktur dan aturan proyek |
| **7** | BPMN 2.0.2 Specification, Object Management Group (OMG) | Notasi proses *as-is* (5.7) |
| **8** | Kontrak API Donasi dan Akun Donatur | `[TBD]` Belum tersedia (`DEP-01`, Minggu 5) |
| **9** | Hasil walkthrough PIC BMTZ dan wawancara Minggu 2 | `[TBD]` Belum tersedia (`OI-01` sampai `OI-04`) |

---

## 3. Specific requirements (Persyaratan Spesifik)
Status tiap butir mengikuti label pada Informasi Dokumen: `[BASELINE]`, `[USULAN]`, atau `[TBD]`.

### 3.1 External interfaces (Antarmuka Eksternal)

#### 3.1.1 Antarmuka pengguna
Aplikasi berupa web progresif (PWA) responsif yang dipakai pada ponsel, tablet, dan laptop. Layar utama per peran:

| Peran | Layar utama | Isi |
| :--- | :--- | :--- |
| **Petugas Booth** | Form donasi offline; dashboard antrean sinkronisasi; buka dan tutup sesi booth; pengajuan handover | Nominal, metode pembayaran, data donatur opsional, status jaringan, antrean lokal |
| **Koordinator Lapangan** | Berita acara serah terima kas; ringkasan acara; laporan penutupan | Total kas sistem, kas fisik, selisih, PIN konfirmasi |
| **Staf Keuangan Pusat** | Berita acara serah terima dari koordinator; laporan penutupan; audit selisih | Total kas, selisih, jejak audit |
| **System Administrator** | Portal admin: penugasan booth, konfigurasi API key, monitoring error log sinkronisasi | Belum ada FR (lihat `OI-05`) |

##### 3.1.1.1 Wireframe layar konseptual
Wireframe berikut adalah usulan tata letak dengan data fiktif dan belum disetujui PIC.

**Layar 1. Form Donasi Offline (Petugas Booth, PWA)**

```text
+--------------------------------------------------+
| [=] Baitulmal Tazkia Luring     [ANTREAN LOKAL: 3]|
+--------------------------------------------------+
| Sesi: Halal Fair - Booth 02 | Petugas: Ahmad R.  |
+--------------------------------------------------+
| FORM PENCATATAN DONASI LURING                    |
|                                                  |
| Nominal Donasi (Rp)*                             |
| [ Rp 100.000 ]                                   |
| Pilihan cepat: [50k] [100k] [200k] [500k]        |
|                                                  |
| Metode Pembayaran*                               |
| (o) TUNAI   ( ) QRIS   ( ) EDC / KARTU           |
|                                                  |
| Data Donatur (opsional, minimisasi data PDP)     |
| Nama Donatur                                     |
| [ Hamba Allah ]                                  |
| No. WhatsApp / HP (untuk e-receipt)              |
| [ 081234567890 ]                                 |
| Program Peruntukan                               |
| [ Infaq Ummat / Pendidikan / Disaster ]          |
|                                                  |
| STATUS JARINGAN: [MERAH - TERPUTUS, DISIMPAN     |
|                   LOKAL]                         |
|                                                  |
| [ BATAL ]              [ SIMPAN DONASI (Enter) ] |
+--------------------------------------------------+
```

| Elemen | Jenis | Perilaku |
| :--- | :--- | :--- |
| **Bar atas** | Penanda | Menampilkan nama aplikasi dan jumlah antrean lokal secara persisten (`NFR-USE-02`) |
| **Sesi dan petugas** | Teks | Menampilkan sesi booth aktif dan petugas; donasi hanya dapat disimpan bila ada sesi aktif (`FR-005`) |
| **Nominal Donasi** | Kolom angka | Wajib; minimal Rp 1.000 dan maksimal Rp 100.000.000 (`FR-003`) |
| **Pilihan cepat** | Tombol | Mengisi nominal 50.000, 100.000, 200.000, atau 500.000 |
| **Metode Pembayaran** | Pilihan | Tunai, QRIS, atau EDC/Kartu; QRIS dan EDC memunculkan kolom ID referensi eksternal wajib (`FR-004`) |
| **Nama Donatur** | Kolom teks | Opsional; bila kosong disimpan sebagai `Hamba Allah` |
| **No. WhatsApp / HP** | Kolom teks | Opsional; format divalidasi (`FR-003`); bila terisi, *e-receipt* diterbitkan setelah sinkron (`FR-012`) |
| **Program Peruntukan** | Pilihan | Memilih program tujuan donasi (lihat `OI-06`) |
| **Status Jaringan** | Penanda | Online atau offline; saat offline data disimpan lokal |
| **Batal, Simpan Donasi** | Tombol | Simpan memvalidasi masukan lalu menulis ke IndexedDB dengan status `PENDING` (`FR-001`) |

**Layar 2. Dashboard Antrean Sinkronisasi**

```text
+--------------------------------------------------+
| < Kembali      STATUS ANTREAN SINKRONISASI PUSAT |
+--------------------------------------------------+
| Status Jaringan: [HIJAU - TERHUBUNG INTERNET]    |
| Antrean Tertunda: 2 Transaksi                    |
|                                                  |
| [1] ID: 0192ab3c-4d5e (Rp 100.000 - Tunai)       |
|     Waktu: 04/11/2026 10:15 | Status: [PENDING]  |
| [2] ID: 0192ab3c-9f8e (Rp 50.000 - QRIS)         |
|     Waktu: 04/11/2026 10:18 | Status: [FAILED -  |
|     RETRY]                                       |
|                                                  |
| [ SINKRONKAN SEKARANG ]                          |
+--------------------------------------------------+
```

| Elemen | Jenis | Perilaku |
| :--- | :--- | :--- |
| **Status Jaringan** | Penanda | Online atau offline (`FR-007`) |
| **Antrean Tertunda** | Penghitung | Jumlah transaksi berstatus `PENDING` atau `FAILED` |
| **Daftar antrean** | Daftar | ID transaksi, nominal, metode, waktu, status |
| **Sinkronkan Sekarang** | Tombol | Memicu sinkronisasi manual (`FR-007`) |

**Layar 3. Berita Acara Serah Terima Kas (Handover Berjenjang)**

```text
+--------------------------------------------------+
| SERAH TERIMA KAS BOOTH (BERITA ACARA DIGITAL)    |
+--------------------------------------------------+
| Penyerah (Petugas) : Ahmad Relawan               |
| Penerima (Koord)   : Budi Koordinator            |
| Sesi Booth         : Booth 02 - Sesi Pagi        |
|                                                  |
| Ringkasan Log Sistem:                            |
| - Total Kas Tunai Sistem (15 Tx) : Rp 1.500.000  |
|                                                  |
| Verifikasi Fisik Uang Tunai:                     |
| Nominal Fisik Diterima (Rp)*                     |
| [ Rp 1.500.000 ]                                 |
|                                                  |
| Status Selisih Fisik vs Sistem : Rp 0 (SESUAI)   |
| Catatan Selisih (wajib bila ada selisih)         |
| [ Tidak ada selisih ]                            |
|                                                  |
| PIN Konfirmasi Penerima (Koordinator)*           |
| [ **** ]                                         |
|                                                  |
| [ PROSES DAN TANDATANGANI SERAH TERIMA DIGITAL ] |
+--------------------------------------------------+
```

| Elemen | Jenis | Perilaku |
| :--- | :--- | :--- |
| **Penyerah, Penerima, Sesi** | Teks | Terisi otomatis dari sesi dan akun (`FR-010`) |
| **Total Kas Tunai Sistem** | Teks | Jumlah donasi `CASH` pada sesi menurut sistem (`FR-011`) |
| **Nominal Fisik Diterima** | Kolom angka | Wajib; tidak boleh negatif |
| **Status Selisih** | Penanda | Selisih = kas fisik dikurangi kas sistem; nol berarti sesuai (`FR-011`) |
| **Catatan Selisih** | Kolom teks | Wajib bila selisih tidak nol |
| **PIN Konfirmasi Penerima** | Kolom tersembunyi | Wajib; disimpan sebagai hash |
| **Proses dan Tandatangani** | Tombol | Menyimpan berita acara dan mengunci sesi (`FR-010`) |

##### 3.1.1.2 Kamus data formulir `[USULAN]`
Panjang, rentang, dan format diambil dari kamus data di 3.5 dan dari `FR-003` serta `FR-004`. Pesan galat selain contoh pada `NFR-USE-03` adalah usulan. Bagian ini mendeskripsikan masukan pengguna, bukan skema basis data.

| Formulir | Field | Tipe data | Rentang / panjang | Wajib | Format dan validasi | Pesan galat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Donasi** | Nominal | Bilangan (rupiah) | 1.000 sampai 100.000.000 | Ya | Hanya angka | Nominal minimum donasi adalah Rp 1.000 |
| **Donasi** | Metode pembayaran | Pilihan | `CASH`, `QRIS`, `CARD_EDC` | Ya | Salah satu pilihan | Pilih metode pembayaran |
| **Donasi** | ID referensi eksternal | Teks | Maksimal 100 karakter | Bila QRIS atau EDC | Tidak kosong | ID referensi wajib diisi untuk QRIS atau kartu |
| **Donasi** | Nama donatur | Teks | Maksimal 150 karakter | Tidak | Default `Hamba Allah`; sanitasi HTML | - |
| **Donasi** | No. WhatsApp / HP | Teks | Maksimal 30 karakter | Tidak | Format E.164, contoh `+6281234567890` | Format nomor kontak tidak valid |
| **Donasi** | Program peruntukan | Pilihan | Daftar program BMTZ | Tidak (`TBD`) | Salah satu pilihan | - |
| **Sesi booth** | Nama booth | Teks | Maksimal 100 karakter | Ya | Tidak kosong | Nama booth wajib diisi |
| **Serah terima** | Nominal fisik diterima | Bilangan (rupiah) | Minimal 0 | Ya | Hanya angka | Nominal fisik wajib diisi |
| **Serah terima** | Catatan selisih | Teks | Bebas | Bila selisih tidak nol | Tidak kosong | Catatan selisih wajib diisi |
| **Serah terima** | PIN konfirmasi | Teks tersembunyi | `TBD` | Ya | Disimpan sebagai hash | PIN tidak sesuai |

#### 3.1.2 Antarmuka perangkat keras
- Tidak ada perangkat keras khusus yang dikembangkan proyek ini.
- **Perangkat client:** Ponsel (Android atau iOS), tablet, atau laptop petugas booth dengan peramban modern (Google Chrome versi 100 atau lebih baru, Safari versi 15 atau lebih baru) dan penyimpanan lokal IndexedDB minimal 50 MB (`ASM-01`).
- Transaksi kartu dicatat manual dari perangkat EDC fisik yang berada di luar lingkup proyek.
- **Server backend:** Lingkungan terkontainerisasi dengan PostgreSQL 15 atau lebih baru (`DC-05`).

#### 3.1.3 Antarmuka perangkat lunak (antarsubsistem)
Kontrak rinci (jalur, parameter, kode status, contoh response) ditetapkan di dokumen OpenAPI dan tidak disalin ke SRS.

| ID | Sistem terhubung | Arah | Data | Format | Timeout | Mekanisme retry | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **IF-01** | Subsistem Donatur Pusat | Keluar | Identitas dan histori donatur pusat | JSON / REST API | 3000 ms | Exponential backoff (3 kali) | `[BASELINE]`; kontrak menunggu `DEP-01` |
| **IF-02** | Artivisi QRIS Engine | Masuk dan keluar | Kanal QRIS, status transaksi QRIS | JSON / Webhook | 5000 ms | Auto callback handler | `[BASELINE]`; QRIS statis atau dinamis belum pasti (`OI-04`) |
| **IF-03** | Subsistem Relawan dan Operasional Acara | Masuk | Penugasan petugas dan sesi booth | JSON / REST API | 2000 ms | Cache lokal 24 jam | `[BASELINE]` |
| **IF-04** | Subsistem Rekonsiliasi dan Settlement | Keluar | Sumber data audit setoran tunai dan QRIS | JSON Batch API | 10000 ms | Manual retry log | `[BASELINE]` |
| **IF-05** | Notification Gateway (WhatsApp) | Keluar | Permintaan pengiriman *e-receipt* (`FR-012`) | JSON / REST API | `[TBD]` | `[TBD]` | `[USULAN]`; tidak ada pada SRS v1.0.0 (lihat `OI-07`) |

#### 3.1.4 Antarmuka komunikasi
Seluruh komunikasi klien-server dan antarsubsistem memakai HTTPS dengan TLS 1.3. Format pertukaran data API adalah JSON; notifikasi QRIS dari Artivisi memakai webhook.

---

### 3.2 Functions (Persyaratan Fungsional)

#### 3.2.1 Model use case

```mermaid
flowchart LR
    Sistem["Sistem"]
    NotifGW["Notification Gateway"]
    Petugas["Petugas Booth"]
    Koord["Koordinator Lapangan"]
    Keu["Staf Keuangan Pusat"]

    subgraph SystemBoundary["Subsistem Penerimaan Donasi Luring"]
        UC01(["UC-01 Membuka dan menutup sesi booth"])
        UC02(["UC-02 Mencatat donasi luring"])
        UC03(["UC-03 Memantau antrean dan sinkron manual"])
        UC04(["UC-04 Menyinkronkan antrean otomatis"])
        UC05(["UC-05 Menolak duplikasi (idempotensi)"])
        UC06(["UC-06 Serah terima kas petugas ke koordinator"])
        UC07(["UC-07 Serah terima kas koordinator ke keuangan"])
        UC08(["UC-08 Menerbitkan e-receipt"])
        UC09(["UC-09 Melihat laporan penutupan"])
        UC10(["UC-10 Mengenkripsi dan membersihkan data lokal"])
    end

    Sistem --- UC04
    Sistem --- UC08
    NotifGW --- UC08

    Petugas --- UC01
    Petugas --- UC02
    Petugas --- UC03
    Petugas --- UC06

    Koord --- UC06
    Koord --- UC07
    Koord --- UC09

    Keu --- UC07
    Keu --- UC09

    UC04 -. "<<include>>" .-> UC05
    UC04 -. "<<include>>" .-> UC10
    UC02 -. "<<include>>" .-> UC10
    UC08 -. "<<extend>>" .-> UC04
```
*Gambar 3.1. Use case diagram*

| ID | Use case | Aktor | FR | Task |
| :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Membuka dan menutup sesi booth | Petugas Booth | FR-005 | T-01 |
| **UC-02** | Mencatat donasi luring | Petugas Booth | FR-001, FR-002, FR-003, FR-004 | T-01, T-02 |
| **UC-03** | Memantau antrean dan sinkron manual | Petugas Booth | FR-007 | T-07 |
| **UC-04** | Menyinkronkan antrean otomatis | Sistem | FR-006, FR-008 | T-07 |
| **UC-05** | Menolak duplikasi (idempotensi) | Sistem | FR-009 | T-07 |
| **UC-06** | Serah terima kas petugas ke koordinator | Petugas Booth, Koordinator Lapangan | FR-010, FR-011 | T-03, T-04 |
| **UC-07** | Serah terima kas koordinator ke keuangan | Koordinator Lapangan, Staf Keuangan Pusat | FR-010, FR-011 | T-05, T-06 |
| **UC-08** | Menerbitkan *e-receipt* | Sistem, Notification Gateway | FR-012 | Baru (tanpa padanan *as-is*) |
| **UC-09** | Melihat laporan penutupan | Koordinator Lapangan, Staf Keuangan Pusat | FR-013 | T-04, T-07 |
| **UC-10** | Mengenkripsi dan membersihkan data lokal | Sistem | FR-014 | Tidak ada (kebutuhan PDP) |

> Aktor pada `UC-09` adalah usulan penyusun karena SRS v1.0.0 hanya menyebut “Admin Booth” pada user story `FR-006` (lihat `OI-09`).

#### 3.2.2 Kebutuhan fungsional per modul
Penomoran FR mengikuti dokumen Kebutuhan Fungsional. Setiap FR memuat atribut, *acceptance criteria* dalam format *Given-When-Then*, dan, bila perlu, skenario uji ringkas. *Acceptance criteria* yang berasal dari SRS v1.0.0 ditandai `[BASELINE]`; yang disusun saat penggabungan ditandai `[USULAN]`.

##### Modul M1: Sesi booth

**FR-005 Pengelolaan sesi booth**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must* |
| **Sumber** | Dokumen FR (`FR-005`); entitas `booth_sessions` pada SRS v1.0.0 |
| **Aktor** | Petugas Booth |
| **Deskripsi** | Sistem mengelola sesi booth (buka dan tutup sesi) serta mengaitkan setiap donasi dengan sesi booth yang aktif |
| **Use case / Task** | UC-01 / T-01 |
| **Entitas** | `booth_sessions` |

*Acceptance criteria `[USULAN]`*
- **Given** petugas sudah login dan memiliki penugasan booth, **When** petugas membuka sesi “Booth 02 - Halal Fair”, **Then** sistem membuat sesi berstatus `OPEN` dengan waktu buka terisi.
- **Given** tidak ada sesi berstatus `OPEN` pada perangkat, **When** petugas menyimpan donasi, **Then** sistem menolak dan meminta petugas membuka sesi terlebih dahulu.
- **Given** sesi `OPEN`, **When** petugas menyimpan donasi, **Then** donasi tersimpan dengan `booth_session_id` sesi tersebut.
- **Given** sesi `OPEN`, **When** petugas menutup sesi, **Then** status menjadi `CLOSED` dan waktu tutup tidak lebih awal dari waktu buka.

##### Modul M2: Pencatatan donasi luring

**FR-001 Pencatatan donasi saat perangkat luring**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must |
| **Sumber** | SRS v1.0.0 (`FR-001`); dokumen FR (`FR-001`) |
| **Aktor** | Petugas Booth |
| **Deskripsi** | Sistem mencatat transaksi donasi saat perangkat dalam kondisi luring dan menyimpannya di penyimpanan lokal dengan status `PENDING` |
| **Use case / Task** | UC-02 / T-02 |
| **Tujuan bisnis** | BG-01, BG-04 |

*Acceptance criteria*
- `[BASELINE]` **Given** perangkat tidak terhubung internet, **When** petugas menekan “Simpan Donasi”, **Then** data tersimpan di IndexedDB lokal dengan UUID v7 dan status `PENDING`.
- `[USULAN]` **Given** perangkat offline dan sesi `OPEN`, **When** donasi disimpan, **Then** penyimpanan selesai dalam kurang dari 100 ms (`NFR-PER-01`) dan penghitung antrean lokal pada bar atas bertambah satu.

**FR-002 Form pencatatan donasi**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must* |
| **Sumber** | Dokumen FR (`FR-002`); Layar 1 pada SRS v1.0.0 |
| **Aktor** | Petugas Booth |
| **Deskripsi** | Sistem menyediakan form pencatatan donasi berisi nominal, metode pembayaran (tunai, QRIS, EDC/kartu), data donatur opsional (nama dan nomor WhatsApp), dan program peruntukan |
| **Use case / Task** | UC-02 / T-02 |
| **Layar** | Layar 1 (3.1.1.1) |

*Acceptance criteria `[USULAN]`*
- **Given** petugas membuka form donasi, **When** layar tampil, **Then** form memuat kolom nominal, pilihan metode (tunai, QRIS, EDC/kartu), nama donatur, nomor WhatsApp, dan program peruntukan.
- **Given** nominal Rp 100.000 dengan metode tunai tanpa data donatur, **When** petugas menyimpan, **Then** donasi tersimpan tanpa kolom wajib lain dan nama donatur terisi “Hamba Allah”.
- **Given** petugas mengetuk pilihan cepat “100k”, **When** kolom nominal dibaca, **Then** nilainya 100.000.

**FR-003 Validasi input donasi**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must* |
| **Sumber** | Dokumen FR (`FR-003`); kamus data `donations` |
| **Aktor** | Petugas Booth |
| **Deskripsi** | Sistem memvalidasi input donasi: nominal minimal Rp 1.000 dan maksimal Rp 100.000.000, serta format nomor kontak donatur |
| **Use case / Task** | UC-02 / T-02 |

*Acceptance criteria*
- `[BASELINE]` **Given** nominal Rp 999, **When** petugas menyimpan, **Then** sistem menolak dengan pesan “Nominal minimum donasi adalah Rp 1.000” dan tidak menyimpan data (`NFR-USE-03`).
- `[USULAN]` **Given** nominal Rp 100.000.001, **When** petugas menyimpan, **Then** sistem menolak karena melebihi batas maksimal.
- `[USULAN]` **Given** nomor kontak yang tidak sesuai format E.164, **When** petugas menyimpan, **Then** sistem menolak dengan pesan format nomor tidak valid.

*Skenario uji ringkas `[USULAN]`*

| Teknik | Skenario | Hasil diharapkan |
| :--- | :--- | :--- |
| **Batas (Boundary)** | Nominal Rp 999 | Ditolak |
| **Batas (Boundary)** | Nominal Rp 1.000 | Diterima |
| **Batas (Boundary)** | Nominal Rp 100.000.000 | Diterima |
| **Batas (Boundary)** | Nominal Rp 100.000.001 | Ditolak |
| **Benar (Right)** | Kontak +6281234567890 | Diterima |

**FR-004 ID referensi eksternal untuk QRIS dan EDC**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must* |
| **Sumber** | Dokumen FR (`FR-004`); kamus data `donations` (`external_reference`) |
| **Aktor** | Petugas Booth |
| **Deskripsi** | Sistem mewajibkan ID referensi eksternal untuk transaksi dengan metode QRIS atau EDC/kartu |
| **Use case / Task** | UC-02 / T-01 |

*Acceptance criteria `[USULAN]`*
- **Given** metode QRIS tanpa ID referensi, **When** petugas menyimpan, **Then** sistem menolak dan meminta ID referensi.
- **Given** metode EDC/kartu dengan ID referensi “REF-0001” (fiktif), **When** petugas menyimpan, **Then** donasi tersimpan dengan `external_reference` tersebut.
- **Given** metode tunai tanpa ID referensi, **When** petugas menyimpan, **Then** donasi tersimpan.

##### Modul M3: Sinkronisasi dan antrean

Alur sinkronisasi, penolakan duplikasi, dan *e-receipt*:

```mermaid
sequenceDiagram
    autonumber
    actor Petugas as Petugas Booth (PWA)
    participant IDB as IndexedDB lokal
    participant Backend as Backend Luring
    participant Notif as Notification Gateway

    Petugas->>IDB: Simpan donasi (UUID v7, idempotency key, status PENDING)
    Note over Petugas,Backend: Jaringan pulih
    Petugas->>Backend: Kirim donasi (idempotency key)
    alt Key belum terdaftar
        Backend->>Backend: Validasi dan simpan ke DB pusat
        Backend-->>Petugas: Sukses
        Petugas->>IDB: Ubah status menjadi SYNCED lalu hapus data donatur lokal
        opt Nomor WhatsApp terisi
            Backend->>Notif: Minta kirim e-receipt
        end
    else Key sudah terdaftar
        Backend-->>Petugas: 200 OK, data transaksi awal
    else Pengiriman gagal
        Petugas->>IDB: Kembalikan status ke PENDING untuk dicoba ulang
    end
```
*Gambar 3.2. Sekuens sinkronisasi*

**FR-006 Sinkronisasi otomatis antrean luring**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must |
| **Sumber** | SRS v1.0.0 (`FR-002`); dokumen FR (`FR-006`) |
| **Aktor** | Sistem (background sync) |
| **Deskripsi** | Sistem menyinkronkan antrean donasi luring ke server pusat secara otomatis saat koneksi internet pulih |
| **Use case / Task** | UC-04 / T-07 |
| **Tujuan bisnis** | BG-01 |

*Acceptance criteria*
- `[BASELINE]` **Given** antrean luring lebih dari 0 dan jaringan pulih, **When** background sync berjalan, **Then** data terkirim ke backend dan status lokal berubah menjadi `SYNCED`.

**FR-007 Status jaringan, antrean sinkronisasi, dan sinkronisasi manual**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Should* |
| **Sumber** | Dokumen FR (`FR-007`); Layar 2 pada SRS v1.0.0 |
| **Aktor** | Petugas Booth |
| **Deskripsi** | Sistem menampilkan status jaringan dan daftar antrean sinkronisasi, serta menyediakan fitur sinkronisasi manual |
| **Use case / Task** | UC-03 / T-07 |
| **Layar** | Layar 2 (3.1.1.1) |

*Acceptance criteria `[USULAN]`*
- **Given** ada dua transaksi tertunda, **When** petugas membuka dashboard antrean, **Then** layar menampilkan status jaringan, jumlah antrean 2, serta ID, nominal, metode, waktu, dan status tiap transaksi.
- **Given** jaringan terhubung dan antrean tidak kosong, **When** petugas menekan “Sinkronkan Sekarang”, **Then** sistem segera memulai sinkronisasi.
- **Given** perangkat offline, **When** petugas menekan “Sinkronkan Sekarang”, **Then** sistem memberi tahu bahwa jaringan terputus dan data tetap di antrean.

**FR-008 Retry sinkronisasi yang gagal**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must* |
| **Sumber** | Dokumen FR (`FR-008`); butir 3.6.3 (Reliability dan Zero Loss) pada SRS v1.0.0 |
| **Aktor** | Sistem (background sync) |
| **Deskripsi** | Sistem mengulang pengiriman data yang gagal tersinkron dan mengembalikan statusnya ke `PENDING` tanpa merusak data lokal |
| **Use case / Task** | UC-04 / T-07 |
| **Tujuan bisnis** | BG-01 |

*Acceptance criteria*
- `[BASELINE]` **Given** sinkronisasi terputus di tengah proses, **When** proses berhenti, **Then** data lokal tidak rusak dan statusnya kembali `PENDING` untuk dicoba ulang.
- `[USULAN]` **Given** transaksi dicoba ulang, **When** dikirim kembali, **Then** pengiriman memakai *idempotency key* yang sama dengan percobaan sebelumnya.

**FR-009 Penolakan duplikasi (idempotency)**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must |
| **Sumber** | SRS v1.0.0 (`FR-003`); dokumen FR (`FR-009`) |
| **Aktor** | Sistem (backend) |
| **Deskripsi** | Sistem menolak duplikasi data donasi akibat pengiriman ulang |
| **Use case / Task** | UC-05 / T-07 |
| **Tujuan bisnis** | BG-02 |

*Acceptance criteria*
- `[BASELINE]` **Given** backend menerima payload dengan `idempotency_key` yang sudah terdaftar, **When** diproses, **Then** backend mengembalikan HTTP 200 dengan data transaksi awal tanpa membuat data baru.

*Skenario uji ringkas `[USULAN]`*

| Teknik | Skenario | Hasil diharapkan |
| :--- | :--- | :--- |
| **Benar (Right)** | Payload dengan key baru dikirim | Data tersimpan satu kali |
| **Silang (Cross-check)** | Payload yang sama dikirim dua kali | Satu record; respons kedua 200 dengan data awal |
| **Kebalikan (Inverse)** | Data tersimpan lalu dibaca lewat laporan | Isi sama dengan yang dikirim |

##### Modul M4: Serah terima kas berjenjang

**FR-010 Serah terima kas berjenjang**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must |
| **Sumber** | SRS v1.0.0 (`FR-004`); dokumen FR (`FR-010`) |
| **Aktor** | Petugas Booth, Koordinator Lapangan, Staf Keuangan Pusat |
| **Deskripsi** | Sistem mencatat serah terima kas secara berjenjang dari petugas booth ke koordinator lapangan, lalu ke bagian keuangan pusat |
| **Use case / Task** | UC-06, UC-07 / T-03, T-05, T-06 |
| **Layar** | Layar 3 (3.1.1.1) |
| **Entitas** | `cash_handovers` |
| **Tujuan bisnis** | BG-03 |

*Acceptance criteria*
- `[BASELINE]` **Given** sesi booth ditutup, **When** Koordinator memasukkan nominal kas fisik dan PIN otentikasi, **Then** sistem menghitung selisih kas fisik terhadap sistem dan mengunci sesi.
- `[USULAN]` **Given** berita acara tahap `OFFICER_TO_COORD` telah disetujui, **When** koordinator menyerahkan kas ke keuangan, **Then** sistem membuat berita acara tahap `COORD_TO_FINANCE` dengan koordinator sebagai penyerah dan staf keuangan sebagai penerima.
- `[USULAN]` **Given** PIN penerima salah, **When** penerima menekan “Proses dan Tandatangani”, **Then** sistem menolak dan berita acara tidak tersimpan.

**FR-011 Selisih kas dan jejak audit**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must |
| **Sumber** | SRS v1.0.0 (`FR-004`, kamus data `cash_handovers`); dokumen FR (`FR-011`) |
| **Aktor** | Koordinator Lapangan, Staf Keuangan Pusat |
| **Deskripsi** | Sistem menghitung selisih antara kas fisik dan kas menurut sistem, mewajibkan catatan alasan bila ada selisih, dan menyimpannya sebagai jejak audit |
| **Use case / Task** | UC-06, UC-07 / T-04, T-06 |
| **Tujuan bisnis** | BG-03 |

*Acceptance criteria `[USULAN]`*
- **Given** kas sistem Rp 1.500.000 dan kas fisik Rp 1.500.000, **When** penerima menyimpan berita acara, **Then** selisih Rp 0 dan catatan selisih tidak wajib.
- **Given** kas sistem Rp 1.500.000 dan kas fisik Rp 1.450.000, **When** penerima menyimpan tanpa catatan, **Then** sistem menolak karena catatan selisih wajib diisi.
- **Given** selisih tidak nol dan catatan terisi, **When** berita acara disimpan, **Then** selisih dan alasannya tersimpan sebagai jejak audit pada `cash_handovers`.

*Skenario uji ringkas `[USULAN]`*

| Teknik | Skenario | Hasil diharapkan |
| :--- | :--- | :--- |
| **Batas (Boundary)** | Fisik sama dengan sistem | Selisih 0; tanpa catatan diterima |
| **Batas (Boundary)** | Fisik kurang Rp 1 dari sistem | Selisih tidak nol; catatan wajib |
| **Silang (Cross-check)** | Total kas sistem dibandingkan jumlah donasi `CASH` pada sesi | Sama |

##### Modul M5: Bukti donasi dan laporan penutupan

**FR-012 Bukti donasi elektronik (e-receipt)**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Should |
| **Sumber** | SRS v1.0.0 (`FR-005`); dokumen FR (`FR-012`) |
| **Aktor** | Sistem; Notification Gateway |
| **Deskripsi** | Sistem menerbitkan bukti donasi elektronik melalui WhatsApp apabila nomor kontak donatur terisi |
| **Use case / Task** | UC-08 / baru (tanpa padanan *as-is*) |
| **Antarmuka** | `IF-05` `[USULAN]` |

*Acceptance criteria*
- `[BASELINE]` **Given** transaksi berstatus `SYNCED` dan nomor WhatsApp terisi, **When** sinkronisasi selesai, **Then** sistem memanggil API Notification Gateway untuk mengirim *e-receipt*.
- `[USULAN]` **Given** transaksi berstatus `SYNCED` tanpa nomor kontak, **When** sinkronisasi selesai, **Then** sistem tidak memanggil Notification Gateway.

**FR-013 Laporan penutupan booth**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must |
| **Sumber** | SRS v1.0.0 (`FR-006`); dokumen FR (`FR-013`) |
| **Aktor** | Koordinator Lapangan, Staf Keuangan Pusat |
| **Deskripsi** | Sistem menyajikan laporan penutupan booth per sesi kasir dan per acara, berisi total tunai, QRIS, EDC, selisih, dan rincian transaksi |
| **Use case / Task** | UC-09 / T-04, T-07 |
| **Tujuan bisnis** | BG-05 |

*Acceptance criteria*
- `[BASELINE]` **Given** sesi booth ditutup, **When** laporan dibuka, **Then** sistem menampilkan total tunai, QRIS, EDC, total selisih, dan rincian transaksi.
- `[USULAN]` **Given** beberapa sesi pada satu acara, **When** laporan per acara dibuka, **Then** sistem menampilkan total gabungan seluruh sesi acara tersebut (lihat `OI-08`).

##### Modul M6: Keamanan data lokal

**FR-014 Enkripsi dan penghapusan data donatur lokal**

| Atribut | Isi |
| :--- | :--- |
| **Prioritas** | Must* |
| **Sumber** | Dokumen FR (`FR-014`); butir 2.5 dan 3.6.1 pada SRS v1.0.0 |
| **Aktor** | Sistem (client) |
| **Deskripsi** | Sistem mengenkripsi data donatur di penyimpanan lokal dan menghapusnya otomatis setelah transaksi berstatus `SYNCED` |
| **Use case / Task** | UC-10 / tidak ada |
| **Standar** | `STD-01` (UU PDP) |

*Acceptance criteria `[USULAN]`*
- **Given** petugas menyimpan donasi dengan nama dan nomor kontak, **When** data ditulis ke IndexedDB, **Then** field data donatur tersimpan terenkripsi AES-256-GCM.
- **Given** transaksi berubah menjadi `SYNCED`, **When** sinkronisasi selesai, **Then** data pribadi donatur pada penyimpanan lokal dihapus.
- **Given** transaksi masih `PENDING` atau `FAILED`, **When** pembersihan lokal berjalan, **Then** data donatur tidak dihapus.

---

### 3.3 Usability requirements (Persyaratan Kegunaan)

| ID | Kebutuhan | Ukuran | Status |
| :--- | :--- | :--- | :--- |
| **NFR-USE-01** | **Kecepatan input:** pencatatan donasi tunai tanpa data donatur selesai dengan cepat | Maksimal 3 ketukan dan kurang dari 5 detik (`BG-04`) | `[BASELINE]` |
| **NFR-USE-02** | **Status jaringan:** indikator koneksi (online atau offline) dan jumlah antrean lokal yang belum tersinkron tampil persisten di bar atas aplikasi | Tampil pada seluruh layar petugas | `[BASELINE]` |
| **NFR-USE-03** | **Pesan galat kontekstual:** form menampilkan pesan validasi yang jelas | Contoh: “Nominal minimum donasi adalah Rp 1.000” | `[BASELINE]` |

### 3.4 Performance requirements (Persyaratan Kinerja)

| ID | Kebutuhan | Ukuran | Status |
| :--- | :--- | :--- | :--- |
| **NFR-PER-01** | **Kecepatan tulis lokal:** waktu simpan transaksi donasi ke IndexedDB client | Kurang dari 100 ms | `[BASELINE]` |
| **NFR-PER-02** | **Kapasitas penyimpanan luring:** penyimpanan lokal browser | Minimal 5.000 transaksi luring tanpa crash | `[BASELINE]` |
| **NFR-PER-03** | **Throughput sinkronisasi batch:** backend memproses sinkronisasi massal serentak | 100 transaksi per detik | `[BASELINE]` |
| **NFR-PER-04** | **Latensi API:** respons backend untuk transaksi tunggal | Kurang dari 500 ms pada persentil 95 (P95) | `[BASELINE]` |

### 3.5 Logical database requirements (Persyaratan Basis Data Logis)
Entitas utama dan relasinya ditunjukkan pada ERD berikut. Rujukan ke pengguna (petugas, koordinator, keuangan) mengacu ke data Subsistem Relawan lewat API dan digambarkan dengan garis putus-putus karena tidak boleh menjadi *foreign key* lintas database (lihat `OI-10`).

```mermaid
erDiagram
    BOOTH_SESSIONS ||--o{ DONATIONS : "mencatat"
    BOOTH_SESSIONS ||--o{ CASH_HANDOVERS : "diserahterimakan"
    USER_RELAWAN ||..o{ BOOTH_SESSIONS : "assigned_officer_id (rujukan API)"
    USER_RELAWAN ||..o{ CASH_HANDOVERS : "from_user_id dan to_user_id (rujukan API)"

    BOOTH_SESSIONS {
        uuid session_id PK
        varchar booth_name
        uuid assigned_officer_id
        timestamptz opened_at
        timestamptz closed_at
        varchar session_status
    }

    DONATIONS {
        uuid donation_id PK
        uuid booth_session_id FK
        decimal amount
        varchar payment_method
        varchar donor_name
        varchar donor_contact
        varchar external_reference
        varchar sync_status
        timestamptz recorded_at_client
        timestamptz synced_at_server
    }

    CASH_HANDOVERS {
        uuid handover_id PK
        uuid booth_session_id FK
        varchar handover_stage
        uuid from_user_id
        uuid to_user_id
        decimal system_calculated_amount
        decimal physical_cash_amount
        decimal discrepancy_amount
        text discrepancy_reason
        varchar confirmation_pin_hash
        timestamptz created_at
    }

    USER_RELAWAN {
        uuid user_id PK
    }
```
*Gambar 3.3. ERD logis*

| Entitas | Isi utama | Memuat data pribadi | Masa simpan |
| :--- | :--- | :--- | :--- |
| **`donations`** | Nominal, metode, nama dan kontak donatur, referensi eksternal, status sinkronisasi | Ya (nama dan kontak donatur) | `[TBD]` |
| **`booth_sessions`** | Nama booth, petugas, waktu buka dan tutup, status sesi | Tidak langsung | `[TBD]` |
| **`cash_handovers`** | Tahap, penyerah, penerima, kas sistem, kas fisik, selisih, alasan, hash PIN | Tidak langsung | `[TBD]` |

> **Aturan:** Setiap *primary key* dibuat di client sebagai UUID v7 (`DC-01`); tidak ada *foreign key* lintas subsistem (`DC-04`).

#### 1. Entitas: `donations` (transaksi donasi luring)

| Field | Tipe data | Constraint | Nullable | Validasi dan aturan bisnis | Deskripsi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`donation_id`** | `UUID` | Primary key | Tidak | UUID v7 (time-ordered) | ID unik transaksi, dibuat di client luring |
| **`booth_session_id`** | `UUID` | Foreign key | Tidak | Harus ada di `booth_sessions` | ID sesi booth tempat donasi dicatat |
| **`amount`** | `DECIMAL(18,2)` | Kolom | Tidak | Minimal 1.000,00; maksimal 100.000.000,00 | Nominal donasi dalam rupiah |
| **`payment_method`** | `VARCHAR(20)` | Enum | Tidak | `CASH`, `QRIS`, `CARD_EDC` | Metode pembayaran |
| **`donor_name`** | `VARCHAR(150)` | Kolom | Ya | Default `Hamba Allah`; sanitasi HTML | Nama donatur |
| **`donor_contact`** | `VARCHAR(30)` | Kolom | Ya | Format E.164, contoh `+6281234567890` | Nomor WhatsApp/HP untuk *e-receipt* |
| **`external_reference`** | `VARCHAR(100)` | Index | Ya | Wajib bila `payment_method` `QRIS` atau `CARD_EDC` | ID referensi transaksi bank atau payment gateway |
| **`sync_status`** | `VARCHAR(20)` | Enum | Tidak | `PENDING`, `SYNCED`, `CONFLICT`, `FAILED` | Status sinkronisasi ke server pusat |
| **`recorded_at_client`** | `TIMESTAMPTZ` | Kolom | Tidak | Waktu lampau atau sekarang | Waktu transaksi dicatat di perangkat petugas |
| **`synced_at_server`** | `TIMESTAMPTZ` | Kolom | Ya | Diisi oleh proses sinkronisasi backend | Waktu data masuk ke database pusat |

#### 2. Entitas: `cash_handovers` (serah terima kas berjenjang)

| Field | Tipe data | Constraint | Nullable | Validasi dan aturan bisnis | Deskripsi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`handover_id`** | `UUID` | Primary key | Tidak | UUID v7 | ID unik berita acara serah terima |
| **`booth_session_id`** | `UUID` | Foreign key | Tidak | Harus ada di `booth_sessions` | Sesi booth yang diserahterimakan |
| **`handover_stage`** | `VARCHAR(30)` | Enum | Tidak | `OFFICER_TO_COORD`, `COORD_TO_FINANCE` | Tahap serah terima berjenjang |
| **`from_user_id`** | `UUID` | Rujukan pengguna | Tidak | ID pengguna penyerah | Petugas atau koordinator penyerah |
| **`to_user_id`** | `UUID` | Rujukan pengguna | Tidak | ID pengguna penerima | Koordinator atau keuangan penerima |
| **`system_calculated_amount`** | `DECIMAL(18,2)` | Kolom | Tidak | Jumlah donasi `CASH` pada sesi | Total kas menurut log sistem |
| **`physical_cash_amount`** | `DECIMAL(18,2)` | Kolom | Tidak | Minimal 0,00 | Total kas tunai fisik yang dihitung |
| **`discrepancy_amount`** | `DECIMAL(18,2)` | Kolom | Tidak | `physical_cash_amount` dikurangi `system_calculated_amount` | Nilai selisih kas fisik terhadap sistem |
| **`discrepancy_reason`** | `TEXT` | Kolom | Ya | Wajib bila `discrepancy_amount` tidak sama dengan 0 | Alasan atau catatan penjelas selisih |
| **`confirmation_pin_hash`** | `VARCHAR(255)` | Kolom | Tidak | Hash PIN otentikasi penerima | Bukti otentikasi penerima |
| **`created_at`** | `TIMESTAMPTZ` | Kolom | Tidak | Default `NOW()` | Waktu berita acara dibuat |

#### 3. Entitas: `booth_sessions` (sesi operasional booth)

| Field | Tipe data | Constraint | Nullable | Validasi dan aturan bisnis | Deskripsi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`session_id`** | `UUID` | Primary key | Tidak | UUID v7 | ID unik sesi booth |
| **`booth_name`** | `VARCHAR(100)` | Kolom | Tidak | Contoh: `Booth 01 - Halal Fair` | Nama lokasi atau booth |
| **`assigned_officer_id`** | `UUID` | Rujukan pengguna | Tidak | ID pengguna petugas | Petugas operasional utama |
| **`opened_at`** | `TIMESTAMPTZ` | Kolom | Tidak | Timestamp | Waktu pembukaan kasir atau booth |
| **`closed_at`** | `TIMESTAMPTZ` | Kolom | Ya | Tidak lebih awal dari `opened_at` | Waktu penutupan sesi booth |
| **`session_status`** | `VARCHAR(20)` | Enum | Tidak | `OPEN`, `CLOSED`, `RECONCILED` | Status siklus sesi booth |

### 3.6 Design constraints (Batasan Desain)

| ID | Batasan | Sumber |
| :--- | :--- | :--- |
| **DC-01** | **Pola offline-first:** client wajib membangkitkan UUID v7 sebagai primary key sebelum data dikirim ke server | SRS v1.0.0, 2.5 |
| **DC-02** | Data pribadi donatur di IndexedDB lokal dienkripsi (AES-256-GCM) dan dihapus segera setelah status `SYNCED` | SRS v1.0.0, 2.5 |
| **DC-03** | **Zero hardcoded secrets:** password, token, atau secret key tidak boleh tersimpan di repository Git | SRS v1.0.0, 2.5 |
| **DC-04** | **API isolation:** akses ke subsistem lain hanya lewat HTTP REST API Contract; tidak ada foreign key lintas database | SRS v1.0.0, 1.2 dan 2.5 |
| **DC-05** | Backend berjalan pada lingkungan terkontainerisasi (Node.js atau Java Spring Boot) dengan PostgreSQL 15 atau lebih baru; pilihan platform belum ditetapkan `[TBD]` | SRS v1.0.0, 2.4 |
| **DC-06** | Client berupa Web/PWA dengan penyimpanan lokal IndexedDB | SRS v1.0.0, 1.2 |
| **DC-07** | Setiap subsistem memiliki database dan deployment sendiri | SRS v1.0.0, 1.2 |

### 3.7 Standards compliance (Kepatuhan pada Standar)

| ID | Standar atau ketentuan | Dampak | Status |
| :--- | :--- | :--- | :--- |
| **STD-01** | Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi | Dasar `NFR-PDP-01` dan `FR-014`: minimisasi data, enkripsi lokal, penghapusan setelah sinkron | Berlaku |
| **STD-02** | ISO/IEC/IEEE 29148:2018 | Struktur dan isi SRS (pemetaan di 5.5) | Berlaku |
| **STD-03** | ISO/IEC 25010:2023 | Acuan atribut kualitas pada 3.3, 3.4, dan 3.8 | Berlaku |
| **STD-04** | BPMN 2.0.2 (OMG) | Notasi model proses *as-is* (5.7) | Berlaku |

### 3.8 Software system attributes (Atribut Sistem Perangkat Lunak)

| ID | Atribut | Kebutuhan | Ukuran | Status |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-PDP-01** | Privasi | Kontak donatur bersifat opsional; data lokal di IndexedDB dienkripsi dengan AES-256-GCM dan dibersihkan otomatis begitu transaksi `SYNCED` | Enkripsi AES-256-GCM; hapus saat `SYNCED` | `[BASELINE]` (SRS v1.0.0, 3.6.1) |
| **NFR-SEC-01** | Keamanan | Seluruh API memakai HTTPS dengan TLS 1.3; password dan PIN di-hash memakai Argon2id atau BCrypt | TLS 1.3; BCrypt cost factor minimal 10 | `[BASELINE]` (SRS v1.0.0, 3.6.2) |
| **NFR-REL-01** | Keandalan | Kegagalan koneksi saat sinkronisasi tidak merusak data lokal; sistem mengembalikan status ke `PENDING` untuk dicoba ulang | Tidak ada kehilangan data lokal (`BG-01`) | `[BASELINE]` (SRS v1.0.0, 3.6.3) |

### 3.9 Supporting information (Informasi Pendukung)

#### 3.9.1 Status transaksi dan sesi booth `[DRAF]`
Diagram status berikut menggambarkan nilai `sync_status` pada `donations` dan `session_status` pada `booth_sessions`. Aturan perpindahan ke `CONFLICT` dan makna `RECONCILED` belum ditetapkan dan dibahas pada walkthrough (`OI-11`).

```mermaid
stateDiagram-v2
    [*] --> PENDING : Donasi disimpan di IndexedDB
    PENDING --> SYNCED : Sinkronisasi berhasil
    PENDING --> FAILED : Pengiriman gagal
    FAILED --> PENDING : Percobaan ulang
    PENDING --> CONFLICT : Konflik data (aturan TBD)
    SYNCED --> [*]
```
*Gambar 3.4. Status sinkronisasi donasi (`sync_status`)*

```mermaid
stateDiagram-v2
    [*] --> OPEN : Petugas membuka sesi
    OPEN --> CLOSED : Petugas menutup sesi
    CLOSED --> RECONCILED : Handover disetujui dan sesi dikunci
    RECONCILED --> [*]
```
*Gambar 3.5. Status sesi booth (`session_status`)*

| Status | Entitas | Arti | FR terkait |
| :--- | :--- | :--- | :--- |
| **`PENDING`** | `donations` | Tersimpan lokal, belum terkirim | FR-001, FR-008 |
| **`SYNCED`** | `donations` | Sudah diterima server pusat | FR-006, FR-009 |
| **`FAILED`** | `donations` | Pengiriman gagal, menunggu percobaan ulang | FR-008 |
| **`CONFLICT`** | `donations` | Konflik data `[TBD]` | Belum ada |
| **`OPEN`** | `booth_sessions` | Sesi aktif, menerima donasi | FR-005 |
| **`CLOSED`** | `booth_sessions` | Sesi ditutup, menunggu serah terima | FR-005, FR-010 |
| **`RECONCILED`** | `booth_sessions` | Kas sudah diserahterimakan dan dicocokkan `[TBD]` | FR-010, FR-011 |

---

## 4. Verification (Verifikasi)
**Metode:** `T` = uji (*test*), `I` = inspeksi dokumen atau kode, `D` = demonstrasi bersama klien. Setiap baris terhubung ke RTM (5.3). Cara verifikasi di bawah adalah usulan penyusun; ID *test case* mengikuti SRS v1.0.0 dan sisanya `[TBD]`.

| ID | Metode | Cara verifikasi |
| :--- | :--- | :--- |
| **FR-001, FR-002** | T, D | Uji penyimpanan donasi pada perangkat dalam mode pesawat (`TC-OFF-01`); demonstrasi form ke PIC |
| **FR-003, FR-004** | T | Uji nilai batas nominal dan uji kewajiban ID referensi menurut metode pembayaran |
| **FR-005** | T | Uji buka dan tutup sesi; uji penolakan donasi bila tidak ada sesi `OPEN` |
| **FR-006, FR-008** | T | Uji integrasi sinkronisasi dengan simulasi jaringan pulih dan jaringan putus di tengah proses (`TC-SYNC-01`) |
| **FR-007** | D | Demonstrasi dashboard antrean dan sinkronisasi manual |
| **FR-009** | T | Unit test pengiriman payload ganda dengan *idempotency key* sama (`TC-IDEM-01`) |
| **FR-010, FR-011** | I, D | Inspeksi data `cash_handovers` dan jejak selisih; demonstrasi serah terima berjenjang (`TC-HO-01`) |
| **FR-012** | T | Uji integrasi dengan Notification Gateway tiruan (`TC-NOTIF-01`) |
| **FR-013** | T | Uji isi laporan penutupan terhadap data sesi (`TC-REP-01`) |
| **FR-014** | I, T | Inspeksi isi IndexedDB (terenkripsi) dan uji penghapusan setelah `SYNCED` |
| **NFR-USE-01** | T, D | Uji waktu dan jumlah ketukan oleh petugas awam |
| **NFR-USE-02, NFR-USE-03** | I, D | Inspeksi bar atas dan pesan galat; demonstrasi |
| **NFR-PER-01 sampai NFR-PER-04** | T | Pengukuran waktu tulis lokal, uji kapasitas 5.000 transaksi, dan uji beban 100 transaksi per detik |
| **NFR-PDP-01, NFR-SEC-01** | I | Inspeksi enkripsi lokal, konfigurasi TLS, dan algoritma hash |
| **NFR-REL-01** | T | Uji koneksi putus saat sinkronisasi |
| **DC-03** | I | Inspeksi repository terhadap kredensial |

---

## 5. Appendices (Lampiran)

### 5.1 Glosarium istilah domain

| Istilah | Definisi |
| :--- | :--- |
| **BMTZ** | Baitulmal Tazkia, lembaga pengelola ZISWAF berbasis di Sentul, Bogor |
| **Booth** | Titik penerimaan donasi langsung di lokasi acara |
| **Sesi booth** | Periode operasional kasir pada satu booth, dari dibuka sampai ditutup |
| **Petugas Booth** | Relawan yang mencatat donasi dan menjaga kas di booth |
| **Koordinator Lapangan** | Pihak yang mengawasi booth dan menerima serah terima kas dari petugas |
| **Handover** | Serah terima kas fisik antarperan beserta berita acaranya |
| **Selisih (discrepancy)** | Perbedaan antara kas fisik yang dihitung dan kas menurut catatan sistem |
| **Offline-first** | Pola arsitektur yang mengutamakan penyimpanan data di lokal sebelum disinkronkan ke server |
| **IndexedDB** | Database NoSQL transaksional di dalam browser untuk menyimpan data transaksi lokal |
| **UUID v7** | Universally Unique Identifier berbasis urutan waktu milidetik, dibuat di client |
| **Idempotency key** | Token unik (UUID) yang menjamin permintaan API yang diulang tidak menghasilkan record ganda |
| **e-Receipt** | Bukti donasi elektronik yang dikirim lewat WhatsApp, SMS, atau email |
| **QRIS** | Quick Response Code Indonesian Standard, standar kode QR pembayaran |
| **EDC** | Electronic Data Capture, mesin pembayaran kartu |
| **Closing report** | Laporan penutupan booth per sesi kasir dan per acara |
| **BPMN 2.0** | Business Process Model and Notation, notasi standar pemodelan alur bisnis |

### 5.2 Akronim dan singkatan

| Akronim | Kepanjangan |
| :--- | :--- |
| **SRS** | Software Requirements Specification |
| **FR** | Functional Requirement |
| **NFR** | Non-Functional Requirement |
| **PWA** | Progressive Web App |
| **RTM** | Requirements Traceability Matrix |
| **UC** | Use Case |
| **BG** | Business Goal |
| **DC** | Design Constraint |
| **IF** | Interface |
| **OI** | Open Issue |
| **CR** | Change Request |
| **MoSCoW** | Must, Should, Could, Won’t |
| **UU PDP** | Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi |
| **TBD** | To Be Determined |
| **PIC** | Person in Charge |

### 5.3 Requirements Traceability Matrix (RTM)
RTM disusun ulang dari SRS v1.0.0 dengan ID task *as-is* (`T-01` sampai `T-07`) dan penomoran FR baru. Nama kelas dan *test case* yang belum ditetapkan ditandai `[TBD]`.

| Req ID | Kebutuhan | Prioritas | Tujuan bisnis | Use case | Task as-is | Modul / kelas terkait | Metode | Test case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-001** | Pencatatan donasi saat luring | Must | BG-01, BG-04 | UC-02 | T-02 | `DonationService.saveOffline()` | T, D | TC-OFF-01 |
| **FR-002** | Form pencatatan donasi | Must* | BG-04 | UC-02 | T-02 | `[TBD]` | T, D | `[TBD]` |
| **FR-003** | Validasi input donasi | Must* | BG-04 | UC-02 | T-02 | `[TBD]` | T | `[TBD]` |
| **FR-004** | ID referensi eksternal QRIS dan EDC | Must* | BG-03 | UC-02 | T-01 | `[TBD]` | T | `[TBD]` |
| **FR-005** | Pengelolaan sesi booth | Must* | BG-05 | UC-01 | T-01 | `[TBD]` | T | `[TBD]` |
| **FR-006** | Sinkronisasi otomatis | Must | BG-01 | UC-04 | T-07 | `SyncWorker.processQueue()` | T | TC-SYNC-01 |
| **FR-007** | Status jaringan, antrean, sinkron manual | Should* | BG-01 | UC-03 | T-07 | `[TBD]` | D | `[TBD]` |
| **FR-008** | Retry sinkronisasi gagal | Must* | BG-01 | UC-04 | T-07 | `SyncWorker.processQueue()` | T | `[TBD]` |
| **FR-009** | Idempotency | Must | BG-02 | UC-05 | T-07 | `DonationController.sync()` | T | TC-IDEM-01 |
| **FR-010** | Serah terima kas berjenjang | Must | BG-03 | UC-06, UC-07 | T-03, T-05, T-06 | `HandoverService.create()` | I, D | TC-HO-01 |
| **FR-011** | Selisih kas dan jejak audit | Must | BG-03 | UC-06, UC-07 | T-04, T-06 | `HandoverService.create()` | I, D | TC-HO-01 |
| **FR-012** | e-Receipt WhatsApp | Should | - | UC-08 | Baru | `NotificationGateway.send()` | T | TC-NOTIF-01 |
| **FR-013** | Laporan penutupan | Must | BG-05 | UC-09 | T-04, T-07 | `ReportService.getClosing()` | T | TC-REP-01 |
| **FR-014** | Enkripsi dan penghapusan data donatur lokal | Must* | - | UC-10 | Tidak ada | `[TBD]` | I, T | `[TBD]` |

> Prioritas bertanda `*` adalah usulan penyusun (lihat 1.8).

#### 5.3.1 Pemetaan penomoran FR SRS v1.0.0 ke dokumen FR

| FR pada SRS v1.0.0 | Isi | FR pada dokumen ini |
| :--- | :--- | :--- |
| **FR-001** | Pencatatan donasi luring | FR-001 |
| **FR-002** | Sinkronisasi otomatis | FR-006 |
| **FR-003** | Idempotency | FR-009 |
| **FR-004** | Serah terima kas berjenjang dan audit selisih | FR-010, FR-011 |
| **FR-005** | e-Receipt WhatsApp | FR-012 |
| **FR-006** | Laporan penutupan | FR-013 |
| **Tidak ada** | Form, validasi, ID referensi, sesi booth, status antrean, retry, enkripsi lokal | FR-002, FR-003, FR-004, FR-005, FR-007, FR-008, FR-014 (dari dokumen FR) |

### 5.4 Isu terbuka dan kandidat change request

#### 5.4.1 Isu terbuka
`OI-01` sampai `OI-04` berasal dari SRS v1.0.0. `OI-05` sampai `OI-14` ditemukan saat penggabungan dan diusulkan untuk dibahas pada walkthrough PIC.

| ID | Topik | Status | Usulan penyusun |
| :--- | :--- | :--- | :--- |
| **OI-01** | Berapa rata-rata transaksi donasi per jam pada acara puncak luring? | `TBD` (wawancara Minggu 2) | Hasilnya mengisi dasar `NFR-PER-02` dan `NFR-PER-03` |
| **OI-02** | Perangkat apa yang dipakai petugas: milik BMTZ atau HP pribadi? | `TBD` (wawancara Minggu 2) | Menentukan `ASM-01` dan kebijakan enkripsi perangkat |
| **OI-03** | Bagaimana penanganan selisih uang tunai fisik dan catatan sistem saat serah terima? | `TBD` (wawancara Minggu 2) | Melengkapi aturan `FR-011` |
| **OI-04** | Apakah QRIS bersifat statis atau dinamis per transaksi? | `TBD` (wawancara Minggu 2) | Menentukan `IF-02` dan `CR-CAND-01` |
| **OI-05** | System Administrator (penugasan booth, konfigurasi API key, monitoring error log sinkronisasi) tidak memiliki FR | Terbuka | Tambahkan FR atau nyatakan di luar lingkup |
| **OI-06** | Program peruntukan ada pada form (Layar 1, `FR-002`) tetapi tidak ada field pada entitas `donations` | Terbuka | Tambahkan atribut `program_id` atau hapus dari form |
| **OI-07** | *e-Receipt* (`FR-012`) memakai Notification Gateway, tetapi tidak ada pada daftar antarmuka SRS v1.0.0 | Terbuka | `IF-05` ditambahkan sebagai usulan; timeout dan retry menunggu konfirmasi |
| **OI-08** | Laporan “per acara” (`FR-013`) tidak punya atribut acara pada `booth_sessions` | Terbuka | Tambahkan `event_ref_id` (rujukan ke Subsistem Relawan dan Operasional Acara) |
| **OI-09** | Aktor “Admin Booth” pada user story `FR-006` SRS v1.0.0 tidak ada pada daftar peran | Terbuka | Dipetakan sementara ke Koordinator Lapangan dan Staf Keuangan Pusat |
| **OI-10** | Kamus data menandai `assigned_officer_id`, `from_user_id`, dan `to_user_id` sebagai foreign key, sedangkan batas sistem melarang foreign key lintas database | Terbuka | Diperlakukan sebagai rujukan API tanpa foreign key (ERD 3.5) |
| **OI-11** | Arti dan aturan `CONFLICT` (`sync_status`) dan `RECONCILED` (`session_status`) belum didefinisikan; layar antrean memakai `FAILED` sedangkan `FR-008` mengembalikan status ke `PENDING` | Terbuka | Tetapkan diagram status final pada walkthrough |
| **OI-12** | Format kontak: kamus data memakai E.164 (`+62…`), sedangkan contoh layar memakai `081234567890` | Terbuka | Aplikasi menormalkan nomor lokal ke E.164 sebelum disimpan |
| **OI-13** | RTM SRS v1.0.0 merujuk `Task_Deduplicate` dan `Task_IssueReceipt` yang tidak ada pada BPMN *as-is* | Terselesaikan di dokumen ini | RTM memakai ID task `T-01` sampai `T-07` dan menandai `FR-012` sebagai kebutuhan baru |
| **OI-14** | Nama “Endy Muhardin” tercantum sebagai PIC BMTZ sekaligus dosen pembimbing pada tabel persetujuan | Terbuka | Konfirmasi nama dan peran sebelum *sign-off* |

#### 5.4.2 Kandidat change request

| ID | Judul | Deskripsi | Status |
| :--- | :--- | :--- | :--- |
| **CR-CAND-01** | Otomasi QRIS dinamis | Mengganti QRIS statis manual dengan QRIS dinamis lewat API Artivisi langsung di layar tablet booth | Diajukan pada perancangan Minggu 5 |
| **CR-CAND-02** | Bluetooth POS thermal printer | Cetak struk nota fisik di lokasi booth untuk donatur sepuh | Kandidat roadmap perbaikan |

### 5.5 Pemetaan ke ISO/IEC/IEEE 29148

| Klausul 29148:2018 | Isi | Bagian dokumen ini |
| :--- | :--- | :--- |
| **9.6.1** | Pendahuluan: tujuan, lingkup, perspektif produk, fungsi produk, karakteristik pengguna, batasan, asumsi dan prioritas | 1.1 sampai 1.8 |
| **9.6.2** | Referensi | Bab 2 |
| **9.6.3** | Antarmuka eksternal | 3.1 |
| **9.6.3** | Fungsi | 3.2 |
| **9.6.3** | Kegunaan | 3.3 |
| **9.6.3** | Kinerja | 3.4 |
| **9.6.3** | Basis data logis | 3.5 |
| **9.6.3** | Batasan desain | 3.6 |
| **9.6.3** | Kepatuhan pada standar | 3.7 |
| **9.6.3** | Atribut sistem perangkat lunak | 3.8 |
| **9.6.3** | Informasi pendukung | 3.9 |
| **9.6.4** | Verifikasi | Bab 4 |
| **9.6.5** | Lampiran | Bab 5 |
| **8.5.2** | Karakteristik kebutuhan individual (ID, prioritas, sumber, acceptance criteria) | 3.2.2 dan 5.3 |

### 5.6 Persetujuan

| Peran | Nama | Jabatan / pihak | Status persetujuan | Tanggal |
| :--- | :--- | :--- | :--- | :--- |
| **PIC Donasi dan Operasional** | Endy Muhardin / Staf BMTZ | Stakeholder Baitulmal Tazkia | Menunggu walkthrough | `TBD` |
| **Dosen Pembimbing / Penguji** | Endy Muhardin | STMIK Tazkia | Review dosen | 04/11/2026 |
| **Ketua Kelompok 6** | Perwakilan mahasiswa | Tim Pengembangan Luring | Disetujui | 04/11/2026 |
| **Arsitek Tim Pendamping** | Tim Semester 5 (MISI.501) | Tim Pendamping / Mentor | Review RC-1 | 04/11/2026 |

> Status persetujuan di atas berasal dari SRS v1.0.0 (4 November 2026) dan belum diperbarui untuk versi 1.1.0.

### 5.7 Notasi BPMN 2.0 XML (as-is)
Representasi proses *as-is* dalam XML BPMN 2.0 yang dapat dibuka di `demo.bpmn.io`. Diagram pada Gambar 1.1 adalah padanannya dalam Mermaid.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" id="Definitions_DonasiLuring" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:collaboration id="Collaboration_01">
    <bpmn:participant id="Participant_Baitulmal" name="Baitulmal Tazkia - Penerimaan Donasi Luring (AS-IS)" processRef="Process_ASIS_Donasi" />
  </bpmn:collaboration>
  <bpmn:process id="Process_ASIS_Donasi" isExecutable="false">
    <bpmn:laneSet id="LaneSet_01">
      <bpmn:lane id="Lane_Petugas" name="Petugas Booth">
        <bpmn:flowNodeRef>StartEvent_1</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Task_TerimaUang</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Task_CatatKertas</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Task_SerahKoordinator</bpmn:flowNodeRef>
      </bpmn:lane>
      <bpmn:lane id="Lane_Koordinator" name="Koordinator Lapangan">
        <bpmn:flowNodeRef>Task_HitungFisik</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Task_SerahKeuangan</bpmn:flowNodeRef>
      </bpmn:lane>
      <bpmn:lane id="Lane_Keuangan" name="Bagian Keuangan">
        <bpmn:flowNodeRef>Task_TerimaSetoran</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>Task_RekapManual</bpmn:flowNodeRef>
        <bpmn:flowNodeRef>EndEvent_1</bpmn:flowNodeRef>
      </bpmn:lane>
    </bpmn:laneSet>
    <bpmn:startEvent id="StartEvent_1" name="Donatur Datang ke Booth">
      <bpmn:outgoing>Flow_1</bpmn:outgoing>
    </bpmn:startEvent>
    <bpmn:task id="Task_TerimaUang" name="Menerima Uang / QRIS Statis">
      <bpmn:incoming>Flow_1</bpmn:incoming>
      <bpmn:outgoing>Flow_2</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Task_CatatKertas" name="Mencatat Donasi pada Kertas / Form Nota">
      <bpmn:incoming>Flow_2</bpmn:incoming>
      <bpmn:outgoing>Flow_3</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Task_SerahKoordinator" name="Menyerahkan Fisik Uang ke Koordinator di Akhir Sesi">
      <bpmn:incoming>Flow_3</bpmn:incoming>
      <bpmn:outgoing>Flow_4</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Task_HitungFisik" name="Menghitung &amp; Rekap Total Uang Tunai">
      <bpmn:incoming>Flow_4</bpmn:incoming>
      <bpmn:outgoing>Flow_5</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Task_SerahKeuangan" name="Setor Kas ke Bagian Keuangan Pusat">
      <bpmn:incoming>Flow_5</bpmn:incoming>
      <bpmn:outgoing>Flow_6</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Task_TerimaSetoran" name="Memverifikasi Setoran Kas">
      <bpmn:incoming>Flow_6</bpmn:incoming>
      <bpmn:outgoing>Flow_7</bpmn:outgoing>
    </bpmn:task>
    <bpmn:task id="Task_RekapManual" name="Entry Ulang Data Form Kertas ke Spreadsheet">
      <bpmn:incoming>Flow_7</bpmn:incoming>
      <bpmn:outgoing>Flow_8</bpmn:outgoing>
    </bpmn:task>
    <bpmn:endEvent id="EndEvent_1" name="Donasi Terbuka di Spreadsheet">
      <bpmn:incoming>Flow_8</bpmn:incoming>
    </bpmn:endEvent>
    <bpmn:sequenceFlow id="Flow_1" sourceRef="StartEvent_1" targetRef="Task_TerimaUang" />
    <bpmn:sequenceFlow id="Flow_2" sourceRef="Task_TerimaUang" targetRef="Task_CatatKertas" />
    <bpmn:sequenceFlow id="Flow_3" sourceRef="Task_CatatKertas" targetRef="Task_SerahKoordinator" />
    <bpmn:sequenceFlow id="Flow_4" sourceRef="Task_SerahKoordinator" targetRef="Task_HitungFisik" />
    <bpmn:sequenceFlow id="Flow_5" sourceRef="Task_HitungFisik" targetRef="Task_SerahKeuangan" />
    <bpmn:sequenceFlow id="Flow_6" sourceRef="Task_SerahKeuangan" targetRef="Task_TerimaSetoran" />
    <bpmn:sequenceFlow id="Flow_7" sourceRef="Task_TerimaSetoran" targetRef="Task_RekapManual" />
    <bpmn:sequenceFlow id="Flow_8" sourceRef="Task_RekapManual" targetRef="EndEvent_1" />
  </bpmn:process>
</bpmn:definitions>
```

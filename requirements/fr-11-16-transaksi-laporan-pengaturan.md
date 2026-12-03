# Dokumen Requirement — FR-11 s.d. FR-16
**Subsistem:** Penerimaan Donasi Luring — Baitulmaal Tazkia (BMTZ)  
**Cakupan:** Pencatatan Transaksi, Konfirmasi, Monitoring Sinkronisasi, Laporan Penutupan Sesi, dan Pengaturan Aplikasi  
**Kontributor:** `jusanbah371`  

---

## FR-11: Formulir Input Penerimaan Donasi

### 1. Penjelasan Narasi
Fitur ini menyediakan antarmuka formulir bagi **Petugas Booth** untuk menginput data transaksi penerimaan donasi secara langsung di booth, baik ketika perangkat dalam kondisi *online* maupun *offline* (tanpa koneksi internet). Petugas dapat memasukkan identitas donatur (atau menandainya sebagai donatur anonim/"Hamba Allah"), memilih kategori/program donasi, memasukkan nominal donasi, serta memilih metode pembayaran (**Tunai**, **QRIS**, atau **EDC**). Apabila metode pembayaran nontunai (QRIS/EDC) dipilih, formulir secara dinamis menampilkan kolom **ID Referensi Eksternal** untuk mencatat nomor bukti transaksi dari mesin EDC atau aplikasi QRIS.

* **Aktor:** Petugas Booth
* **Prakondisi:** Petugas telah login dan sesi operasional booth berstatus aktif (`OPEN`).
* **Alur Utama:**
  1. Petugas membuka halaman **Input Donasi**.
  2. Sistem menampilkan status koneksi (Online/Offline), ID Sesi Booth aktif, dan formulir kosong.
  3. Petugas mengisi data donatur (nama, nomor kontak/email opsional, atau mencentang "Anonim / Hamba Allah").
  4. Petugas memilih program donasi, memasukkan nominal, dan memilih metode pembayaran.
  5. Jika memilih **QRIS** atau **EDC**, sistem menampilkan kolom wajib **ID Referensi Eksternal**.
  6. Sistem melakukan validasi format secara *real-time* sebelum data siap disimpan (dilanjutkan ke FR-12).
* **Alur Alternatif / Pengecualian:**
  * Jika belum ada sesi booth yang aktif, formulir dikunci dan sistem menampilkan peringatan agar petugas membuka sesi booth terlebih dahulu.
  * Jika input tidak memenuhi aturan validasi, sistem menyorot kolom terkait dengan pesan kesalahan spesifik.

### 2. Diagram BPMN (Alur Proses)
```mermaid
flowchart TD
    subgraph Petugas["Petugas Booth"]
        A([Mulai]) --> B[Buka Menu Input Donasi]
        B --> D[Isi Data Donatur, Program & Nominal]
        D --> E[Pilih Metode Pembayaran]
        E --> G{Metode QRIS / EDC?}
        G -- Ya --> H[Input ID Referensi Eksternal]
        G -- Tidak / Tunai --> I[Lanjut ke Aksi Simpan / Reset FR-12]
        H --> I
    end

    subgraph Sistem["Sistem Perangkat Lokal"]
        B --> C{Sesi Booth Aktif?}
        C -- Tidak --> C1[Kunci Form & Tampilkan Peringatan] --> Z([Selesai])
        C -- Ya --> D
        I --> J[Validasi Format Input Real-Time]
        J --> K([Siap Diproses di FR-12])
    end
```

### 3. UI Mockup (Wireframe)
```text
+---------------------------------------------------------------+
| BMTZ Donasi Luring     [● OFFLINE]   Sesi: #BOOTH-01 (Aktif)  |
+---------------------------------------------------------------+
| FORMULIR INPUT PENERIMAAN DONASI                              |
|                                                               |
| [ ] Donatur Anonim (Hamba Allah)                              |
| Nama Donatur*       : [ fuad                               ]  |
| No. HP / WhatsApp   : [ 081234567890                       ]  |
| Email (Opsional)    : [ ahmad@email.com                    ]  |
|                                                               |
| Program Donasi*     : [ Zakat Maal                      v  ]  |
| Nominal Donasi (Rp)*: [ 500000                             ]  |
|                                                               |
| Metode Pembayaran*  : ( ) Tunai   (•) QRIS   ( ) EDC          |
| ID Ref. QRIS/EDC*   : [ QRIS-20261203-99812                ]  |
| Catatan (Opsional)  : [ Titipan infaq Jumat                ]  |
|                                                               |
|                       [ Reset Form ]     [ Simpan Donasi ]    |
+---------------------------------------------------------------+
```

### 4. Daftar Field dan Validasi

| Nama Field | Tipe Data | Wajib | Aturan Validasi | Pesan Error |
| :--- | :--- | :---: | :--- | :--- |
| `is_anonim` | Boolean | Opsional | Default `false`. Jika `true`, field `nama_donatur` otomatis terisi `"Hamba Allah"`. | - |
| `nama_donatur` | String | Ya | Min. 2 karakter, maks. 100 karakter; hanya huruf, spasi, titik, koma, atau apostrof. | "Nama donatur wajib diisi (2–100 karakter)." |
| `no_hp` | String | Opsional | Format angka 10–15 digit, diawali `08` atau `628`. | "Format nomor HP tidak valid (10–15 digit)." |
| `email_donatur` | String | Opsional | Format email standar (`nama@domain.com`), maks. 100 karakter. | "Format alamat email tidak valid." |
| `program_donasi` | Enum / String | Ya | Harus dipilih dari daftar program aktif BMTZ (Zakat, Infaq, Sedekah, Wakaf, dll.). | "Silakan pilih program donasi." |
| `nominal` | Numeric (Integer) | Ya | Bilangan bulat positif, minimal `1000` (Rp 1.000), tanpa simbol mata uang saat disimpan. | "Nominal donasi harus berupa angka minimal Rp 1.000." |
| `metode_pembayaran` | Enum | Ya | Salah satu dari: `TUNAI`, `QRIS`, `EDC`. | "Metode pembayaran wajib dipilih." |
| `id_referensi_eksternal` | String | Kondisional | **Wajib** jika metode `QRIS` atau `EDC` (min. 6, maks. 50 karakter alfanumerik/strip). Kosong jika `TUNAI`. | "ID Referensi QRIS/EDC wajib diisi untuk pembayaran nontunai." |
| `catatan` | String | Opsional | Maksimal 255 karakter. | "Catatan maksimal 255 karakter." |

---

## FR-12: Reset dan Simpan Data Transaksi Donasi

### 1. Penjelasan Narasi
Fitur ini menangani aksi akhir pada formulir donasi, yaitu **Reset Form** (mengosongkan seluruh isian dengan dialog konfirmasi agar petugas tidak kehilangan data akibat salah tekan) dan **Simpan Data Transaksi**. Saat tombol **Simpan** ditekan, sistem melakukan validasi menyeluruh, membangkitkan identitas unik lokal (*Idempotency Key* / Nomor Rujukan Donasi) untuk mencegah duplikasi saat sinkronisasi, menyimpan transaksi ke penyimpanan lokal (*offline-first*), lalu memasukkannya ke antrean sinkronisasi (*sync queue*). Jika perangkat sedang *online*, sistem langsung memicu pengiriman ke sistem pusat; jika *offline*, data tetap aman tersimpan di lokal dengan status `PENDING_SYNC`.

* **Aktor:** Petugas Booth, Sistem Pusat (jika *online*)
* **Prakondisi:** Formulir pada FR-11 telah diisi oleh Petugas Booth.
* **Alur Utama (Simpan):**
  1. Petugas menekan tombol **Simpan Donasi**.
  2. Sistem memvalidasi seluruh *field* wajib dan kondisional.
  3. Sistem membangkitkan `local_transaction_id` (UUID / *Idempotency Key*), `nomor_rujukan`, dan `timestamp_lokal`.
  4. Sistem menyimpan data ke penyimpanan lokal terenkripsi dengan status awal `PENDING_SYNC`.
  5. Sistem mengecek koneksi jaringan; jika *online*, sistem mencoba sinkronisasi otomatis di latar belakang, lalu memicu notifikasi konfirmasi (FR-13).
* **Alur Alternatif (Reset):**
  1. Petugas menekan tombol **Reset Form**.
  2. Sistem menampilkan dialog konfirmasi (*"Yakin ingin mengosongkan seluruh isian form?"*).
  3. Jika petugas memilih **Ya**, seluruh *field* dikembalikan ke kondisi awal (kosong). Jika **Batal**, data yang sudah diketik tetap dipertahankan.
* **Alur Pengecualian:**
  * Jika validasi gagal, penyimpanan dibatalkan dan kursor diarahkan ke *field* pertama yang bermasalah.
  * Jika kapasitas penyimpanan lokal perangkat penuh, sistem menampilkan pesan kesalahan penyimpanan dan meminta petugas melakukan sinkronisasi/pembersihan cache.

### 2. Diagram BPMN (Alur Proses)
```mermaid
flowchart TD
    subgraph Petugas["Petugas Booth"]
        A([Input Selesai]) --> B{Pilih Aksi}
        B -- Reset --> C[Konfirmasi Reset?]
        C -- Batal --> Z1([Kembali ke Form])
        B -- Simpan --> E[Tekan Simpan Donasi]
    end

    subgraph Sistem["Sistem Perangkat Lokal"]
        C -- Ya --> D[Kosongkan Seluruh Field Form] --> Z2([Form Kosong])
        E --> F{Semua Field Valid?}
        F -- Tidak --> F1[Tampilkan Pesan Error Validasi] --> Z1
        F -- Ya --> G[Generate Idempotency Key & Nomor Rujukan]
        G --> H[Simpan ke Database Lokal Status: PENDING_SYNC]
        H --> I{Perangkat Online?}
        I -- Ya --> J[Kirim ke Antrean Sinkronisasi Otomatis]
        I -- Tidak --> K[Tahan di Antrean Lokal]
        J --> L([Panggil Notifikasi Konfirmasi FR-13])
        K --> L
    end
```

### 3. UI Mockup (Wireframe)
```text
+--------------------------------------------------+
|  KONFIRMASI RESET FORMULIR                  [X]  |
+--------------------------------------------------+
|  Apakah Anda yakin ingin menghapus seluruh       |
|  data yang sudah diketik pada formulir ini?      |
|                                                  |
|                 [ Batal ]    [ Ya, Kosongkan ]   |
+--------------------------------------------------+

Status Tombol Saat Proses Simpan:
+--------------------------------------------------+
|   [ Reset Form ]     [ ⏳ Menyimpan Lokal... ]   |
+--------------------------------------------------+
```

### 4. Daftar Field dan Validasi (Metadata Sistem Saat Simpan)

| Nama Field | Tipe Data | Wajib | Aturan Validasi | Keterangan / Pesan Error |
| :--- | :--- | :---: | :--- | :--- |
| `idempotency_key` | String (UUID v4) | Ya (Auto) | Unik secara global per transaksi, dibangkitkan otomatis oleh sistem saat simpan. | Digunakan sistem pusat untuk menolak data duplikat. |
| `nomor_rujukan` | String | Ya (Auto) | Format baku: `BMTZ-YYYYMMDD-BOOTHID-XXXX` (unik lokal). | Dicetak/ditampilkan pada tanda terima sementara. |
| `sesi_booth_id` | String | Ya (Auto) | Harus merujuk ke sesi booth berstatus `OPEN`. | "Sesi booth tidak valid atau sudah ditutup." |
| `petugas_id` | String | Ya (Auto) | Diambil dari akun petugas yang sedang login. | "Sesi login petugas berakhir, silakan login ulang." |
| `waktu_transaksi` | DateTime (ISO-8601) | Ya (Auto) | Timestamp perangkat saat tombol simpan dikonfirmasi. | Tidak boleh kosong/null. |
| `status_sinkronisasi` | Enum | Ya (Auto) | Nilai awal wajib `PENDING_SYNC`; berubah ke `SYNCED` atau `FAILED`. | Mencegah data hilang saat offline. |
| `konfirmasi_reset` | Boolean | Kondisional | Wajib bernilai `true` dari dialog konfirmasi sebelum form direset. | Mencegah penghapusan isian tidak sengaja. |

---

## FR-13: Notifikasi Konfirmasi Penyimpanan Donasi

### 1. Penjelasan Narasi
Fitur ini memberikan umpan balik visual yang jelas segera setelah transaksi donasi berhasil disimpan (FR-12). Notifikasi menampilkan ringkasan transaksi, **Nomor Rujukan Donasi**, dan status penyimpanan (tersimpan lokal / sudah tersinkronisasi ke pusat). Dari modal konfirmasi ini, petugas dapat langsung menerbitkan **Tanda Terima Sementara** (tampil di layar, cetak printer termal, atau simpan/kirim ringkasan) apabila donatur memintanya. Tanda terima ini secara eksplisit diberi keterangan bahwa dokumen merupakan **Tanda Terima Sementara**, bukan bukti donasi resmi (karena bukti resmi diterbitkan oleh subsistem *Akun Donatur dan Bukti Donasi*).

* **Aktor:** Petugas Booth, Donatur (penerima informasi tanda terima sementara)
* **Prakondisi:** Transaksi pada FR-12 berhasil tersimpan di penyimpanan lokal perangkat.
* **Alur Utama:**
  1. Sistem menampilkan modal/notifikasi konfirmasi keberhasilan penyimpanan.
  2. Notifikasi memuat Nomor Rujukan Donasi, nama donatur, nominal, metode pembayaran, waktu, dan status sinkronisasi.
  3. Jika donatur meminta bukti, petugas menekan tombol **Tampilkan / Cetak Tanda Terima Sementara**.
  4. Sistem menampilkan pratinjau tanda terima sementara yang memuat nomor rujukan dan label *"Tanda Terima Sementara — Bukan Bukti Donasi Resmi"*.
  5. Petugas menekan **Transaksi Baru** untuk menutup notifikasi dan kembali ke formulir kosong (FR-11).
* **Alur Alternatif / Pengecualian:**
  * Jika donatur tidak meminta tanda terima sementara, petugas langsung menekan **Transaksi Baru** untuk melanjutkan antrean donatur berikutnya.
  * Jika printer termal tidak terhubung saat tombol cetak ditekan, sistem menampilkan pesan peringatan dan menyediakan tampilan layar (untuk difoto donatur) sebagai alternatif.

### 2. Diagram BPMN (Alur Proses)
```mermaid
flowchart TD
    subgraph Sistem["Sistem Perangkat Lokal"]
        A([Data Tersimpan FR-12]) --> B[Tampilkan Modal Konfirmasi & Nomor Rujukan]
        D --> E[Render Tanda Terima Sementara]
        E --> F{Cetak ke Printer?}
        F -- Ya --> G{Printer Terhubung?}
        G -- Ya --> H[Cetak Struk Sementara]
        G -- Tidak --> I[Tampilkan Peringatan & Pratinjau Layar]
        F -- Tidak --> I
    end

    subgraph Petugas["Petugas Booth"]
        B --> C{Donatur Minta Tanda Terima?}
        C -- Ya --> D[Klik Terbitkan Tanda Terima Sementara]
        C -- Tidak --> J[Klik Transaksi Baru]
        H --> J
        I --> J
        J --> K([Kembali ke Form Kosong FR-11])
    end
```

### 3. UI Mockup (Wireframe)
```text
+-------------------------------------------------------+
|             [ ✓ ] DONASI BERHASIL DISIMPAN            |
+-------------------------------------------------------+
|  Status        : Tersimpan Lokal (Menunggu Sinkron)   |
|  No. Rujukan   : BMTZ-20261203-B01-0014               |
|  Nama Donatur  : Ahmad Fauzi                          |
|  Program       : Zakat Maal                           |
|  Nominal       : Rp 500.000                           |
|  Metode        : QRIS (Ref: QRIS-20261203-99812)      |
|                                                       |
|  *Catatan: Bukti sementara ini bukan bukti donasi     |
|   resmi. Bukti resmi diterbitkan oleh sistem pusat.   |
|                                                       |
|  [ Terbitkan Tanda Terima Sementara ]  [ Input Baru ] |
+-------------------------------------------------------+
```

### 4. Daftar Field dan Validasi

| Nama Field | Tipe Data | Wajib | Aturan Validasi | Keterangan / Pesan Error |
| :--- | :--- | :---: | :--- | :--- |
| `nomor_rujukan` | String | Ya (Read-Only) | Tidak boleh kosong; berasal dari data tersimpan FR-12. | Identitas acuan donatur untuk klaim/pelacakan. |
| `status_simpan` | Enum | Ya (Read-Only) | Salah satu dari: `Tersimpan Lokal (Offline)` atau `Tersinkronisasi`. | Memberi kepastian kondisi data kepada petugas. |
| `label_disclaimer` | String (Static) | Ya (Read-Only) | Wajib tampil teks *"Tanda Terima Sementara — Bukan Bukti Donasi Resmi"*. | Memenuhi batasan sistem BMTZ. |
| `opsi_tanda_terima` | Boolean | Opsional | Default `false`; diaktifkan jika petugas klik tombol terbitkan. | Tanda terima hanya diterbitkan bila diminta donatur. |
| `status_printer` | Boolean | Kondisional | Dicek saat aksi cetak dipilih. | "Printer tidak terdeteksi. Gunakan tampilan layar sebagai alternatif." |

---

## FR-14: Riwayat Transaksi dan Monitoring Donasi

### 1. Penjelasan Narasi
Fitur ini memungkinkan **Petugas Booth** dan **Penanggung Jawab Booth** menelusuri daftar seluruh transaksi donasi yang tercatat pada perangkat, memantau kondisi jaringan (*Online/Offline*), melihat jumlah antrean data yang belum terkirim ke sistem pusat, serta melakukan **Sinkronisasi Manual** atau **Percobaan Ulang (*Retry*)** terhadap transaksi yang gagal terkirim. Apabila suatu transaksi terkirim ulang akibat gangguan koneksi, sistem mengirimkan `idempotency_key` yang sama sehingga sistem pusat menolak duplikasi secara otomatis.

* **Aktor:** Petugas Booth, Penanggung Jawab Booth, Sistem Pusat
* **Prakondisi:** Petugas telah login; terdapat data transaksi di penyimpanan lokal atau sesi berjalan.
* **Alur Utama:**
  1. Petugas membuka menu **Riwayat & Monitoring Donasi**.
  2. Sistem menampilkan bar status jaringan (`Online`/`Offline`), ringkasan jumlah antrean (`Menunggu`, `Tersinkronisasi`, `Gagal`), serta tabel riwayat transaksi.
  3. Petugas dapat mencari transaksi berdasarkan nama donatur/nomor rujukan, atau memfilter berdasarkan metode pembayaran dan status sinkronisasi.
  4. Jika ada transaksi berstatus `PENDING_SYNC` atau `FAILED` dan perangkat sedang *online*, petugas dapat menekan tombol **Sinkronisasi Sekarang** atau **Coba Lagi (Retry)**.
  5. Sistem mengirim data beserta `idempotency_key` ke sistem pusat dan memperbarui status menjadi `SYNCED` setelah mendapat konfirmasi sukses (atau status duplikat yang sudah tercatat di pusat).
* **Alur Alternatif / Pengecualian:**
  * Jika perangkat sedang *offline*, tombol **Sinkronisasi Sekarang** dinonaktifkan (*disabled*) dengan informasi *"Koneksi internet tidak tersedia"*.
  * Jika pengiriman gagal karena *timeout* atau *server error*, status berubah menjadi `FAILED`, jumlah percobaan (`retry_count`) bertambah, dan alasan kegagalan dicatat untuk percobaan ulang.

### 2. Diagram BPMN (Alur Proses)
```mermaid
flowchart TD
    subgraph Petugas["Petugas / PJ Booth"]
        A([Mulai]) --> B[Buka Menu Riwayat & Monitoring]
        B --> C[Cari / Filter Transaksi]
        C --> D{Ada Data Belum Tersinkron?}
        D -- Tidak --> Z([Selesai])
        D -- Ya --> E[Klik Sinkronisasi Manual / Retry]
    end

    subgraph Lokal["Sistem Perangkat Lokal"]
        E --> F{Jaringan Online?}
        F -- Tidak --> F1[Tampilkan Info Offline & Tahan Antrean] --> Z
        F -- Ya --> G[Kirim Payload + Idempotency Key ke Pusat]
        J --> K[Update Status Lokal Menjadi SYNCED] --> Z
        L --> M[Update Status FAILED & Catat Error Log] --> Z
    end

    subgraph Pusat["Sistem Pusat BMTZ"]
        G --> H{Idempotency Key Sudah Ada?}
        H -- Ya --> I1[Tolak Duplikasi & Kembalikan Status Sudah Tercatat] --> J[Kirim Respons Sukses]
        H -- Tidak --> I2[Simpan Transaksi Baru ke DB Pusat] --> J
        G -. Timeout / Error .-> L[Kirim Respons Gagal]
    end
```

### 3. UI Mockup (Wireframe)
```text
+-------------------------------------------------------------------+
| RIWAYAT TRANSAKSI & MONITORING SINKRONISASI        [● ONLINE]     |
+-------------------------------------------------------------------+
| Antrean Sinkronisasi:                                             |
| [ Tersinkron: 12 ]  [ Menunggu: 2 ]  [ Gagal: 1 ]  [ ↻ Sinkron ]  |
+-------------------------------------------------------------------+
| Cari: [ No. Rujukan / Nama... ]  Metode: [Semua v] Status: [All v]|
+-------------------------------------------------------------------+
| No. Rujukan   | Donatur     | Nominal   | Metode | Status  | Aksi |
|---------------+-------------+-----------+--------+---------+------|
| ...-B01-0015  | Hamba Allah | Rp 100rb  | Tunai  | PENDING | [↻]  |
| ...-B01-0014  | Ahmad Fauzi | Rp 500rb  | QRIS   | FAILED  | [↻]  |
| ...-B01-0013  | Siti Aminah | Rp 250rb  | EDC    | SYNCED  | [👁] |
+-------------------------------------------------------------------+
```

### 4. Daftar Field dan Validasi

| Nama Field | Tipe Data | Wajib | Aturan Validasi | Pesan Error |
| :--- | :--- | :---: | :--- | :--- |
| `kata_kunci_cari` | String | Opsional | Maks. 50 karakter; pencarian *case-insensitive* pada `nomor_rujukan` atau `nama_donatur`. | "Kata kunci pencarian maksimal 50 karakter." |
| `filter_metode` | Enum | Opsional | `SEMUA`, `TUNAI`, `QRIS`, `EDC`. Default `SEMUA`. | "Pilihan filter metode tidak valid." |
| `filter_status_sync` | Enum | Opsional | `SEMUA`, `PENDING_SYNC`, `SYNCED`, `FAILED`. Default `SEMUA`. | "Pilihan filter status sinkronisasi tidak valid." |
| `filter_tanggal_mulai` | Date | Opsional | Format `YYYY-MM-DD`; tidak boleh lebih besar dari `filter_tanggal_selesai`. | "Tanggal mulai tidak boleh melebihi tanggal akhir." |
| `filter_tanggal_selesai` | Date | Opsional | Format `YYYY-MM-DD`; tidak boleh melebihi tanggal hari ini. | "Tanggal akhir tidak valid." |
| `retry_count` | Integer | Ya (Auto) | Minimal `0`; bertambah +1 setiap kali percobaan sinkronisasi gagal. | Ditampilkan di detail log jika gagal berulang. |

---

## FR-15: Pembuatan dan Tampilan Laporan Donasi (Ringkasan Penutupan Sesi)

### 1. Penjelasan Narasi
Fitur ini menyajikan laporan dan **Ringkasan Penutupan Sesi Booth** yang mengelompokkan jumlah transaksi serta total nominal donasi berdasarkan **metode pembayaran** (**Tunai**, **QRIS**, dan **EDC**). Laporan ini berfungsi utama sebagai dasar **serah terima uang tunai** antara Petugas Booth dan Penanggung Jawab Booth pada akhir sesi operasional. Sistem juga menampilkan status kelengkapan sinkronisasi pada sesi tersebut (berapa transaksi sudah tersinkron dan berapa yang masih tertunda), serta menyediakan opsi untuk mengunduh atau mencetak ringkasan penutupan sesi.

* **Aktor:** Petugas Booth, Penanggung Jawab Booth
* **Prakondisi:** Terdapat minimal satu sesi booth (aktif maupun yang baru ditutup) beserta data transaksi di dalamnya.
* **Alur Utama:**
  1. Petugas atau Penanggung Jawab Booth membuka menu **Laporan / Ringkasan Sesi**.
  2. Sistem menampilkan daftar sesi booth; pengguna memilih sesi yang ingin dilihat (default: sesi aktif/terakhir).
  3. Sistem mengagregasi seluruh transaksi valid pada sesi tersebut berdasarkan metode pembayaran (Tunai, QRIS, EDC) dan menampilkan total keseluruhan.
  4. Sistem menampilkan ringkasan total uang tunai yang harus diserahterimakan serta indikator transaksi yang belum tersinkronisasi (jika ada).
  5. Pengguna dapat memilih tombol **Cetak Ringkasan** atau **Ekspor (PDF/CSV)** untuk arsip serah terima.
* **Alur Alternatif / Pengecualian:**
  * Jika pada sesi terpilih belum ada transaksi sama sekali, sistem menampilkan nilai `0` untuk setiap metode pembayaran dengan keterangan *"Belum ada transaksi pada sesi ini"*.
  * Jika masih ada transaksi berstatus `PENDING_SYNC` atau `FAILED` saat penutupan sesi, sistem menampilkan banner peringatan agar petugas segera melakukan sinkronisasi saat koneksi tersedia.

### 2. Diagram BPMN (Alur Proses)
```mermaid
flowchart TD
    subgraph Aktor["Petugas / Penanggung Jawab Booth"]
        A([Mulai]) --> B[Buka Menu Laporan & Ringkasan Sesi]
        B --> C[Pilih Sesi Booth / Rentang Tanggal]
        F --> G{Ekspor / Cetak Laporan?}
        G -- Ya --> H[Pilih Format PDF / CSV / Cetak]
        G -- Tidak --> Z([Selesai])
    end

    subgraph Sistem["Sistem Perangkat Lokal"]
        C --> D[Hitung Rekapitulasi Transaksi per Metode Pembayaran]
        D --> E[Cek Sisa Transaksi Belum Tersinkron]
        E --> F[Tampilkan Ringkasan Penutupan & Total Tunai Serah Terima]
        H --> I[Generate File Laporan Ringkasan Sesi] --> Z
    end
```

### 3. UI Mockup (Wireframe)
```text
+-------------------------------------------------------------------+
| LAPORAN & RINGKASAN PENUTUPAN SESI BOOTH                          |
+-------------------------------------------------------------------+
| Pilih Sesi : [ #BOOTH-01 | 03 Des 2026 | Petugas: jusan      v ]  |
| Status Sesi: DITUTUP   |  Sinkronisasi: 14/15 Tersinkron (!)      |
+-------------------------------------------------------------------+
| REKAPITULASI PER METODE PEMBAYARAN                                |
| +------------------+-------------------+------------------------+ |
| | Metode           | Jumlah Transaksi  | Total Nominal          | |
| +------------------+-------------------+------------------------+ |
| | Tunai            | 8                 | Rp 2.450.000           | |
| | QRIS             | 5                 | Rp 1.800.000           | |
| | EDC              | 2                 | Rp 1.250.000           | |
| +------------------+-------------------+------------------------+ |
| | TOTAL KESELURUHAN| 15                | Rp 5.500.000           | |
| +------------------+-------------------+------------------------+ |
|                                                                   |
| Dasar Serah Terima Uang Tunai : Rp 2.450.000                      |
| [!] Peringatan: 1 transaksi belum tersinkron ke sistem pusat.     |
|                                                                   |
|                              [ Ekspor CSV ]  [ Cetak Ringkasan ]  |
+-------------------------------------------------------------------+
```

### 4. Daftar Field dan Validasi

| Nama Field | Tipe Data | Wajib | Aturan Validasi | Pesan Error |
| :--- | :--- | :---: | :--- | :--- |
| `sesi_booth_id` | String | Ya | Harus merujuk pada ID sesi booth yang valid di perangkat/sistem. | "Sesi booth tidak ditemukan." |
| `total_tunai` | Numeric (Integer) | Ya (Auto) | Hasil penjumlahan `nominal` dengan `metode_pembayaran = TUNAI`; nilai `>= 0`. | - |
| `total_qris` | Numeric (Integer) | Ya (Auto) | Hasil penjumlahan `nominal` dengan `metode_pembayaran = QRIS`; nilai `>= 0`. | - |
| `total_edc` | Numeric (Integer) | Ya (Auto) | Hasil penjumlahan `nominal` dengan `metode_pembayaran = EDC`; nilai `>= 0`. | - |
| `grand_total` | Numeric (Integer) | Ya (Auto) | Wajib sama dengan `total_tunai + total_qris + total_edc`. | "Inkonsistensi perhitungan total laporan." |
| `jumlah_belum_sinkron` | Integer | Ya (Auto) | Jumlah transaksi pada sesi tersebut yang berstatus `PENDING_SYNC` atau `FAILED`. | Memicu banner peringatan jika `> 0`. |
| `format_ekspor` | Enum | Kondisional | Wajib salah satu dari: `PDF`, `CSV`, atau `PRINT` saat aksi ekspor dipilih. | "Format ekspor laporan tidak didukung." |

---

## FR-16: Pengaturan Aplikasi

### 1. Penjelasan Narasi
Fitur ini menyediakan halaman konfigurasi perangkat dan operasional aplikasi bagi **Petugas Booth** dan **Penanggung Jawab Booth**. Pengaturan difokuskan pada kebutuhan operasional luring BMTZ, meliputi pengaturan **sinkronisasi otomatis** saat jaringan kembali aktif, **interval percobaan ulang (*retry*)**, koneksi **printer termal** untuk tanda terima sementara, serta **keamanan dan privasi data lokal** (penghapusan otomatis/manual data donatur yang tersimpan di perangkat setelah dipastikan berstatus `SYNCED` di sistem pusat agar data pribadi donatur tidak tertinggal di perangkat booth).

* **Aktor:** Petugas Booth, Penanggung Jawab Booth
* **Prakondisi:** Pengguna telah login dengan hak akses yang sesuai.
* **Alur Utama:**
  1. Pengguna membuka menu **Pengaturan Aplikasi**.
  2. Sistem menampilkan konfigurasi aktif (Identitas Perangkat/Booth, Pengaturan Sinkronisasi, Perangkat Printer, dan Privasi/Pembersihan Data Lokal).
  3. Pengguna mengubah parameter yang diinginkan (misalnya mengaktifkan sinkronisasi otomatis atau mengatur jadwal hapus data lokal yang sudah tersinkron).
  4. Pengguna menekan **Simpan Pengaturan**; sistem memvalidasi nilai konfigurasi dan menyimpannya ke perangkat.
  5. Untuk aksi sensitif seperti **Hapus Data Donatur Lokal Tersinkron**, sistem meminta konfirmasi dan memverifikasi bahwa hanya data berstatus `SYNCED` yang dihapus.
* **Alur Alternatif / Pengecualian:**
  * Sistem **melarang penghapusan data lokal** yang masih berstatus `PENDING_SYNC` atau `FAILED` guna mencegah kehilangan data donasi.
  * Jika nilai interval *retry* diisi di luar batas wajar, sistem menolak penyimpanan dan menampilkan pesan validasi.

### 2. Diagram BPMN (Alur Proses)
```mermaid
flowchart TD
    subgraph Aktor["Petugas / Penanggung Jawab Booth"]
        A([Mulai]) --> B[Buka Menu Pengaturan Aplikasi]
        B --> C{Jenis Aksi}
        C -- Ubah Konfigurasi --> D[Edit Pengaturan Sync / Printer / Privasi]
        D --> E[Klik Simpan Pengaturan]
        C -- Hapus Cache Data Lokal --> H[Klik Bersihkan Data Donatur Tersinkron]
        H --> I[Konfirmasi Penghapusan]
    end

    subgraph Sistem["Sistem Perangkat Lokal"]
        E --> F{Input Pengaturan Valid?}
        F -- Tidak --> F1[Tampilkan Pesan Error] --> D
        F -- Ya --> G[Simpan Konfigurasi & Tampilkan Notifikasi Sukses] --> Z([Selesai])
        I --> J{Cek Status Data Lokal}
        J --> K[Hapus Hanya Data Berstatus SYNCED]
        K --> L[Pertahankan Data PENDING / FAILED & Tampilkan Hasil] --> Z
    end
```

### 3. UI Mockup (Wireframe)
```text
+-------------------------------------------------------------------+
| PENGATURAN APLIKASI                                               |
+-------------------------------------------------------------------+
| 1. SINKRONISASI JARINGAN                                          |
|    Sinkronisasi Otomatis Saat Online  : [ ON  ]                   |
|    Interval Retry Otomatis (detik)    : [ 30   ] (10 - 300 dtk)   |
|    Maksimal Percobaan Retry           : [ 5    ] (1 - 10 kali)    |
|                                                                   |
| 2. PERANGKAT TANDA TERIMA SEMENTARA                               |
|    Printer Termal Bluetooth           : [ RPP02N-Printer     v ]  |
|                                         [ Uji Cetak Printer ]     |
|                                                                   |
| 3. KEAMANAN & PRIVASI DATA LOKAL                                  |
|    Hapus Data Donatur Lokal Otomatis  : [ Setelah 24 Jam Sync v ] |
|    Data Tersinkron di Perangkat       : 14 transaksi (Aman hapus) |
|    Data Belum Tersinkron              : 1 transaksi (Dilindungi)  |
|                                         [ Bersihkan Data Synced ] |
|                                                                   |
|                                            [ Simpan Pengaturan ]  |
+-------------------------------------------------------------------+
```

### 4. Daftar Field dan Validasi

| Nama Field | Tipe Data | Wajib | Aturan Validasi | Pesan Error |
| :--- | :--- | :---: | :--- | :--- |
| `auto_sync_enabled` | Boolean | Ya | Default `true`. | - |
| `retry_interval_detik` | Integer | Ya | Rentang `10` sampai `300` detik. | "Interval retry harus antara 10 hingga 300 detik." |
| `max_retry_attempt` | Integer | Ya | Rentang `1` sampai `10` kali percobaan. | "Batas percobaan retry harus antara 1 hingga 10 kali." |
| `nama_printer` | String | Opsional | Maks. 100 karakter; dipilih dari perangkat Bluetooth/USB yang terdeteksi. | "Perangkat printer tidak ditemukan." |
| `auto_purge_policy` | Enum | Ya | Salah satu dari: `SEGERA_SETELAH_SYNC`, `24_JAM_SETELAH_SYNC`, `MANUAL`. | "Pilihan kebijakan pembersihan data tidak valid." |
| `konfirmasi_hapus_lokal` | Boolean | Kondisional | Wajib `true` saat aksi pembersihan manual dijalankan; hanya boleh menghapus record dengan `status_sinkronisasi = SYNCED`. | "Data yang belum tersinkronisasi tidak dapat dihapus." |
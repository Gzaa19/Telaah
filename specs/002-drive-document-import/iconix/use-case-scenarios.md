# Use Case Scenarios: Google Drive Connection and Document Import

**Feature**: `002-drive-document-import`
**Diagram Reference**: [`./use-case.puml`](./use-case.puml)
**Vocabulary Sources**: [`./domain-model.mmd`](./domain-model.mmd) & [`./gui-storyboard.md`](./gui-storyboard.md)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3, Ch. 4 & Ch. 13)

---

## UC-02a: Browse and Search Drive Files

- **Actor**: Peneliti
- **UML Relations**: Diperluas oleh `UC-02` (`<<extend>>`)
- **Referenced Screens**: `SCR-01: Library / Daftar Dokumen`, `SCR-02: Drive File Browser`
- **Referenced Domain Objects**: `ResearcherAccount`, `Document`

### Basic Course (Sunny Day)

1. Peneliti menekan tombol "Tambah Dokumen" pada `SCR-01: Library / Daftar Dokumen`. Sistem memvalidasi token akses `drive.readonly` milik `ResearcherAccount`, mengambil daftar folder serta berkas dari *root* Google Drive peneliti, dan menampilkan `SCR-02: Drive File Browser` dengan filter yang mengaktifkan pemilihan khusus berkas PDF dan DOCX.
2. Peneliti menelusuri subfolder melalui *breadcrumb* atau mengetikkan kata kunci nama berkas pada kolom pencarian di `SCR-02: Drive File Browser`. Sistem mengambil daftar isi subfolder atau hasil pencarian yang cocok dari Google Drive API dan memperbarui tampilan daftar berkas pada `SCR-02: Drive File Browser`.

### Alternate Courses (Rainy Days)

- **A1 — Token OAuth Kedaluwarsa atau Dicabut Saat Menelusuri Drive (pada Langkah 1 atau 2)**: Apabila *access token* kedaluwarsa, sistem memperbaruinya secara transparan menggunakan *refresh token*; apabila *refresh token* telah dicabut atau tidak valid, sistem menampilkan pemberitahuan pemulihan koneksi Google Drive pada `SCR-02: Drive File Browser` tanpa memutus sesi lokal peneliti.
- **A2 — Berkas Non-PDF / Non-DOCX Dipilih (pada Langkah 2)**: Apabila peneliti mencoba memilih berkas bertipe selain PDF atau DOCX, sistem menonaktifkan aksi pemilihan pada baris tersebut dan menampilkan keterangan bahwa hanya berkas PDF dan DOCX yang didukung.

---

## UC-02: Import and Extract Drive Document

- **Actor**: Peneliti
- **UML Relations**: Memperluas `UC-02a` (`<<extend>>`), menyertakan `UC-03` (`<<include>>`), dan diperluas oleh `UC-02b` (`<<extend>>`)
- **Referenced Screens**: `SCR-02: Drive File Browser`, `SCR-03: Konfirmasi Import Modal`, `SCR-04: Progress Import & Ekstraksi`, `SCR-01: Library / Daftar Dokumen`
- **Referenced Domain Objects**: `ResearcherAccount`, `Document`, `ExtractedText`, `ExtractedPage`

### Basic Course (Sunny Day)

1. Peneliti memilih berkas PDF atau DOCX pada `SCR-02: Drive File Browser`. Sistem menampilkan `SCR-03: Konfirmasi Import Modal` berisi metadata berkas (nama, ukuran, tipe, dan waktu modifikasi terakhir di Google Drive).
2. Peneliti menekan tombol "Import Sekarang" pada `SCR-03: Konfirmasi Import Modal`. Sistem memeriksa keunikan identitas Google Drive berkas terhadap koleksi `Document` milik `ResearcherAccount`, mencatat entitas `Document` berstatus `importing`, menjadwalkan pekerjaan pengunduhan di latar belakang, dan menampilkan `SCR-04: Progress Import & Ekstraksi`.
3. Sistem mengunduh aliran biner berkas secara *read-only* dari Google Drive API, memperbarui status `Document` menjadi `extracting`, lalu mengekstrak isi dokumen menjadi `ExtractedText` utuh beserta rincian per halaman/seksi pada `ExtractedPage`.
4. Sistem menyimpan `ExtractedText` dan `ExtractedPage`, mengubah status `Document` menjadi `extracted`, memicu event penjadwalan `UC-03` dengan referensi `document_id`, serta memperbarui indikator selesai pada `SCR-04: Progress Import & Ekstraksi` dan `SCR-01: Library / Daftar Dokumen`.

### Alternate Courses (Rainy Days)

- **A3 — Dokumen Sudah Pernah Diimpor / Duplikasi ID Drive (pada Langkah 2)**: Apabila `Document` dengan ID Google Drive yang sama sudah terdaftar untuk `ResearcherAccount`, sistem menampilkan peringatan duplikasi beserta status dokumen saat ini pada `SCR-03: Konfirmasi Import Modal` dan menawarkan pilihan "Import Ulang" atau "Batal".
- **A4 — Kegagalan Pengunduhan Berkas dari Google Drive (pada Langkah 3)**: Apabila koneksi ke Google Drive API terputus atau unduhan gagal, sistem menandai `Document` berstatus `failed`, menyimpan alasan kegagalan yang ramah pengguna, dan menampilkan tombol "Coba Lagi" pada `SCR-04: Progress Import & Ekstraksi`.
- **A5 — Kegagalan Ekstraksi Teks / PDF Hasil Pindaian Gambar (pada Langkah 3)**: Apabila berkas PDF terenkripsi kata sandi, korup, atau merupakan hasil pindaian gambar tanpa lapisan teks digital yang dapat diekstrak, sistem menandai `Document` berstatus `failed` beserta penjelasan penyebabnya pada `SCR-04: Progress Import & Ekstraksi`.
- **A6 — Berkas Telah Dihapus di Google Drive (pada Langkah 3)**: Apabila berkas sumber sudah tidak ditemukan di Google Drive ketika pengunduhan dimulai, sistem menandai `Document` berstatus `failed` dan memberi tahu peneliti pada `SCR-04: Progress Import & Ekstraksi` bahwa berkas tidak lagi tersedia di Google Drive.

---

## UC-02b: Retry Failed Document Import

- **Actor**: Peneliti
- **UML Relations**: Memperluas `UC-02` (`<<extend>>`)
- **Referenced Screens**: `SCR-01: Library / Daftar Dokumen`, `SCR-04: Progress Import & Ekstraksi`
- **Referenced Domain Objects**: `Document`

### Basic Course (Sunny Day)

1. Peneliti melihat `Document` berstatus `failed` pada `SCR-01: Library / Daftar Dokumen` atau `SCR-04: Progress Import & Ekstraksi` lalu menekan tombol "Coba Lagi". Sistem mengosongkan catatan alasan gagal pada `Document`, mengatur ulang status menjadi `importing`, dan memulai kembali alur pengunduhan serta ekstraksi `UC-02` dari awal.

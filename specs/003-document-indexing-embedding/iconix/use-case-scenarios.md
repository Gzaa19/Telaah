# Use Case Scenarios: Document Indexing and Local Embedding

**Feature**: `003-document-indexing-embedding`
**Diagram Reference**: [`./use-case.puml`](./use-case.puml)
**Vocabulary Sources**: [`./domain-model.mmd`](./domain-model.mmd) & [`./gui-storyboard.md`](./gui-storyboard.md)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3, Ch. 4 & Ch. 13)

---

## UC-03: Index Document and Generate Local Embeddings

- **Actor**: Peneliti (dipicu otomatis melalui `<<include>>` dari `UC-02` atau aksi `UC-03b`/`UC-03c`)
- **Referenced Screens**: `SCR-05: Library / Daftar Dokumen`, `SCR-06: Indexing Detail Modal`
- **Referenced Domain Objects**: `ResearcherAccount`, `Document`, `IndexingRecord`, `DocumentChunk`

### Basic Course (Sunny Day)

1. Event ekstraksi dari `UC-02` mengirimkan identitas `Document` yang telah berstatus `extracted`. Sistem memverifikasi kepemilikan `ResearcherAccount`, memeriksa bahwa fingerprint versi belum pernah diindeks, membuat `IndexingRecord` baru berstatus `queued`, dan memulai eksekusi pipeline di latar belakang.
2. Sistem memuat teks dan halaman hasil ekstraksi `Document`, membersihkan karakter kendali serta artefak ekstraksi (`cleaning`), lalu memecah teks menjadi kumpulan `DocumentChunk` beserta informasi nomor halaman, nama seksi, dan indeks urutan (`chunking`).
3. Sistem membubuhkan prefiks `"passage: "` pada setiap `DocumentChunk` dan menghasilkan vektor berdimensi 768 menggunakan model lokal (`embedding`), memvalidasi kesesuaian dimensi vektor, menyimpan seluruh `DocumentChunk` serta konfigurasi `IndexingRecord` secara transaksional ke basis data vektor (`storing`), lalu mengubah status `IndexingRecord` menjadi `indexed` sehingga tampil pada `SCR-05: Library / Daftar Dokumen`.

### Alternate Courses (Rainy Days)

- **A1 — Dokumen Belum Berstatus `extracted` atau Akses Tidak Sah (pada Langkah 1)**: Apabila status `Document` bukan `extracted` atau `ResearcherAccount` tidak memiliki hak akses atas `Document` tersebut, sistem menolak permintaan pengindeksan tanpa memodifikasi data yang ada.
- **A2 — Teks Ekstraksi Kosong (pada Langkah 2)**: Apabila teks hasil ekstraksi pada `Document` kosong atau tidak mengandung teks bermakna, sistem menandai `IndexingRecord` berstatus `failed` dengan alasan "Tidak ada teks yang dapat diindeks" dan menghentikan pipeline.
- **A3 — Gagal Memuat Model Embedding Lokal atau Kegagalan Batch (pada Langkah 3)**: Apabila model lokal gagal dimuat atau terjadi kegagalan pada salah satu batch inferensi, sistem membatalkan penyimpanan parsial, menandai `IndexingRecord` berstatus `failed`, dan mencatat pesan kesalahan ramah pengguna.
- **A4 — Ketidaksesuaian Dimensi Vektor (pada Langkah 3)**: Apabila dimensi vektor keluaran model tidak sesuai dengan kolom vektor basis data (`768`), sistem menolak penyimpanan parsial dan menandai `IndexingRecord` berstatus `failed`.
- **A5 — Fingerprint Indeks Identik Sudah Ada (pada Langkah 1)**: Apabila kombinasi `Document`, checksum sumber, versi model, dan konfigurasi chunking telah memiliki `IndexingRecord` aktif berstatus `indexed`, sistem menolak pembuatan indeks duplikat tanpa efek samping.
- **A6 — Pekerjaan Stale Akibat Worker Terhenti (selama Langkah 2 atau 3)**: Apabila pembaruan *heartbeat* berhenti melebihi batas waktu tanpa mencapai status akhir, sistem menandai pekerjaan sebagai *stale* sehingga peneliti dapat memicu `UC-03b`.

---

## UC-03a: Monitor Indexing Status and Verify Similarity Search

- **Primary Actor**: Peneliti
- **Referenced Screens**: `SCR-05: Library / Daftar Dokumen`, `SCR-06: Indexing Detail Modal`
- **Referenced Domain Objects**: `IndexingRecord`, `DocumentChunk`

### Basic Course (Sunny Day)

1. Peneliti membuka `SCR-05: Library / Daftar Dokumen` dan memilih baris dokumen untuk membuka `SCR-06: Indexing Detail Modal`. Sistem menampilkan status bertahap terkini serta ringkasan `IndexingRecord` (jumlah `DocumentChunk`, nama model, dimensi vektor, checksum, dan waktu selesai).
2. Peneliti memasukkan kueri uji pada kartu *Similarity Search* di `SCR-06: Indexing Detail Modal`. Sistem membubuhkan prefiks `"query: "`, membentuk vektor kueri lokal, mencari `DocumentChunk` paling relevan milik peneliti, dan menampilkan cuplikan teks beserta judul dokumen, nomor halaman/seksi, serta skor kemiripan.

---

## UC-03b: Retry Failed Indexing

- **Actor**: Peneliti
- **UML Relations**: Memperluas `UC-03a` (`<<extend>>`) dan menyertakan `UC-03` (`<<include>>`)
- **Referenced Screens**: `SCR-05: Library / Daftar Dokumen`, `SCR-06: Indexing Detail Modal`
- **Referenced Domain Objects**: `IndexingRecord`

### Basic Course (Sunny Day)

1. Peneliti melihat `IndexingRecord` berstatus `failed` (atau *stale*) pada `SCR-05: Library / Daftar Dokumen` maupun `SCR-06: Indexing Detail Modal`, lalu menekan tombol "Retry Indexing". Sistem mengatur ulang status `IndexingRecord` ke `queued`, menambah penghitung percobaan ulang, dan menjalankan kembali pipeline `UC-03`.

---

## UC-03c: Re-index Document with Version Archival

- **Actor**: Peneliti
- **UML Relations**: Memperluas `UC-03a` (`<<extend>>`) dan menyertakan `UC-03` (`<<include>>`)
- **Referenced Screens**: `SCR-06: Indexing Detail Modal`, `SCR-07: Konfirmasi Re-index Modal`, `SCR-05: Library / Daftar Dokumen`
- **Referenced Domain Objects**: `Document`, `IndexingRecord`, `DocumentChunk`

### Basic Course (Sunny Day)

1. Peneliti menekan tombol "Re-index Dokumen" pada `SCR-06: Indexing Detail Modal`. Sistem menampilkan `SCR-07: Konfirmasi Re-index Modal` yang menjelaskan bahwa versi indeks lama tetap dipertahankan sebagai arsip audit.
2. Peneliti menekan tombol "Ya, Re-index" pada `SCR-07: Konfirmasi Re-index Modal`. Sistem menandai `IndexingRecord` aktif sebelumnya sebagai `archived` tanpa menghapus `DocumentChunk` lama, membuat `IndexingRecord` versi baru berstatus `queued`, menjalankan pipeline `UC-03`, dan mengarahkan tampilan ke `SCR-05: Library / Daftar Dokumen`.

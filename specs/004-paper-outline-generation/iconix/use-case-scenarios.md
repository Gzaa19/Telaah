# Use Case Scenarios: Template-Based Paper Outline Generation

**Feature**: `004-paper-outline-generation`
**Diagram Reference**: [`./use-case.puml`](./use-case.puml)
**Vocabulary Sources**: [`./domain-model.mmd`](./domain-model.mmd) & [`./gui-storyboard.md`](./gui-storyboard.md)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3, Ch. 4 & Ch. 13)

---

## UC-04.1: Generate Paper Outline from Template and Indexed Document

- **Actor**: Peneliti
- **UML Relations**: Diperluas oleh `UC-04.5` (`<<extend>>` ketika templat bermasalah) dan `UC-04.2` (`<<extend>>`)
- **Referenced Screens**: `SCR-01: Workspace Setup & Template Selection View`, `SCR-02: Outline Generation Progress Modal`, `SCR-03: Academic Outline Editorial Canvas`, `SCR-05: Template Diagnostic & Error Modal`
- **Referenced Domain Objects**: `PaperWorkspace`, `ResearchDocument`, `PaperTemplate`, `OutlineDefinition`, `TemplateSectionRule`, `PaperOutline`, `OutlineSection`, `SectionField`, `SourceReference`

### Basic Course (Sunny Day)

1. Peneliti membuka `SCR-01: Workspace Setup & Template Selection View`, memilih `ResearchDocument` yang telah terindeks dalam `PaperWorkspace`, memilih `PaperTemplate` target (`iciCos`), memilih bahasa isi outline, lalu menekan tombol "Generate Outline". Sistem memverifikasi kepemilikan `PaperWorkspace` serta status `ResearchDocument`, memeriksa tidak adanya pekerjaan generasi aktif, membuat `PaperOutline` versi `v1` berstatus `preparing`, dan membuka `SCR-02: Outline Generation Progress Modal`.
2. Sistem memindai berkas `PaperTemplate` (`template.docx`, `template.tex`, dan `outline-sections.yaml`) untuk membentuk `OutlineDefinition` beserta urutan `TemplateSectionRule` (`reading`), kemudian mengambil potongan teks terarah per field dari indeks `ResearchDocument` dan meminta LLM Service Provider menyintesis ringkasan `SectionField` berdasarkan bukti sumber (`generating`).
3. Sistem memvalidasi kesesuaian seluruh `OutlineSection` dan `SectionField` terhadap `OutlineDefinition` (`validating`), menyimpan `PaperOutline` berstatus `Draft` (`ready`) lengkap dengan `SourceReference` (nomor halaman dan rujukan chunk) atau penanda `[NEEDS INPUT]` bila bukti tidak tersedia, lalu menampilkan `SCR-03: Academic Outline Editorial Canvas`.

### Alternate Courses (Rainy Days)

- **A1 — Dokumen Sumber Belum Terindeks (pada Langkah 1)**: Apabila `ResearchDocument` masih berstatus selain `indexed`, sistem menonaktifkan pemilihan dokumen pada `SCR-01: Workspace Setup & Template Selection View` dan menampilkan alasan status aktual.
- **A2 — Berkas Templat Hilang atau Korup — Memicu `UC-04.5` (pada Langkah 2)**: Apabila berkas `PaperTemplate` hilang atau gagal diparsing menjadi `OutlineDefinition`, sistem menandai `PaperOutline` berstatus `failed` dan membuka `SCR-05: Template Diagnostic & Error Modal` berisi rincian berkas yang bermasalah.
- **A3 — Inkonsistensi Seksi DOCX vs LaTeX — Memicu `UC-04.5` (pada Langkah 2)**: Apabila susunan seksi DOCX berbeda dari LaTeX pada `PaperTemplate`, sistem menerapkan preseden DOCX + `outline-sections.yaml` untuk urutan `OutlineSection`, menggunakan LaTeX untuk konfigurasi ekspor, serta menampilkan catatan peringatan non-pemblokir pada `SCR-03: Academic Outline Editorial Canvas`.
- **A4 — Bukti Dokumen Sumber Minim atau Tidak Ditemukan (pada Langkah 2)**: Apabila `ResearchDocument` tidak memuat bukti dukung untuk suatu `SectionField`, sistem mengisi `SectionField` dengan `[NEEDS INPUT]` tanpa mengarang klaim, angka, maupun sitasi, serta menampilkan catatan informatif pada `SCR-03: Academic Outline Editorial Canvas`.
- **A5 — Perbedaan Bahasa Dokumen Sumber dan Bahasa Target (pada Langkah 2)**: Apabila bahasa `ResearchDocument` berbeda dari pilihan bahasa outline, sistem mempertahankan judul `OutlineSection` sesuai bahasa resmi `PaperTemplate`, menyintesis isi `SectionField` dalam bahasa pilihan peneliti, dan mempertahankan istilah teknis serta nama entitas asli.
- **A6 — Validasi Struktur Output LLM Gagal (pada Langkah 3)**: Apabila keluaran LLM melanggar `TemplateSectionRule`, sistem mencoba ulang hingga maksimal 2 kali dengan instruksi koreksi; jika tetap gagal, sistem menandai `PaperOutline` sebagai `failed` dan menyediakan tombol "Coba Lagi" pada `SCR-02: Outline Generation Progress Modal`.
- **A7 — Layanan LLM Timeout atau Tidak Merespons (pada Langkah 2)**: Apabila pemanggilan LLM melewati batas waktu, sistem menandai `PaperOutline` sebagai `failed` dan menampilkan pesan pemulihan pada `SCR-02: Outline Generation Progress Modal`.
- **A8 — Permintaan Generasi Bersamaan pada Workspace yang Sama (pada Langkah 1)**: Apabila terdapat generasi `PaperOutline` yang masih aktif untuk dokumen yang sama, sistem menolak permintaan duplikat dan memberi tahu peneliti bahwa proses sedang berlangsung.

---

## UC-04.2: Review and Edit Outline Section Fields

- **Actor**: Peneliti
- **UML Relations**: Memperluas `UC-04.1` (`<<extend>>`)
- **Referenced Screens**: `SCR-03: Academic Outline Editorial Canvas`
- **Referenced Domain Objects**: `PaperOutline`, `OutlineSection`, `SectionField`, `SourceReference`

### Basic Course (Sunny Day)

1. Peneliti memilih suatu `OutlineSection` pada pohon navigasi kiri di `SCR-03: Academic Outline Editorial Canvas`. Sistem menampilkan daftar `SectionField`, panduan `TemplateSectionRule`, serta daftar `SourceReference` (ID chunk, halaman, dan cuplikan teks dokumen asli) pada panel kanan.
2. Peneliti menyunting teks `SectionField` secara manual pada editor `SCR-03: Academic Outline Editorial Canvas` (termasuk melengkapi bagian `[NEEDS INPUT]`). Sistem menyimpan pembaruan konten `SectionField`, menandai `SectionField` dan `OutlineSection` berstatus `Edited` sehingga terlindungi dari regenerasi massal bawaan, serta menampilkan badge `Edited`.

---

## UC-04.3: Regenerate Outline or Single Section

- **Actor**: Peneliti
- **UML Relations**: Memperluas `UC-04.2` (`<<extend>>`)
- **Referenced Screens**: `SCR-03: Academic Outline Editorial Canvas`, `SCR-02: Outline Generation Progress Modal`, `SCR-04: Outline Version History Drawer`
- **Referenced Domain Objects**: `PaperOutline`, `OutlineSection`, `SectionField`, `SourceReference`

### Basic Course (Sunny Day)

1. Peneliti menekan tombol "Regenerate Entire Outline" (atau "Regenerate Section" untuk satu `OutlineSection`) pada `SCR-03: Academic Outline Editorial Canvas`. Sistem menampilkan ringkasan `OutlineSection` berstatus `Edited` yang akan dipertahankan secara bawaan beserta opsi kotak centang "Reset All Sections".
2. Peneliti mengonfirmasi regenerasi. Sistem membuat versi draf `PaperOutline` baru (`vX+1`), menyalin utuh seluruh `OutlineSection` berstatus `Edited` apabila "Reset All Sections" tidak dicentang, menyintesis ulang `SectionField` lainnya melalui LLM Service Provider (`SCR-02`), lalu membuka versi baru tersebut pada `SCR-03: Academic Outline Editorial Canvas` dengan versi lama tetap tercatat di `SCR-04: Outline Version History Drawer`.

---

## UC-04.4: Approve and Version Paper Outline

- **Primary Actor**: Peneliti
- **Referenced Screens**: `SCR-03: Academic Outline Editorial Canvas`, `SCR-04: Outline Version History Drawer`
- **Referenced Domain Objects**: `PaperOutline`, `OutlineSection`, `SectionField`

### Basic Course (Sunny Day)

1. Peneliti menekan tombol "Approve Outline" pada header `SCR-03: Academic Outline Editorial Canvas`. Sistem memeriksa keberadaan `SectionField` yang masih bertanda `[NEEDS INPUT]` dan menampilkan dialog konfirmasi persetujuan (disertai peringatan jumlah `[NEEDS INPUT]` apabila masih tersisa).
2. Peneliti mengonfirmasi persetujuan. Sistem mengunci `PaperOutline` aktif menjadi berstatus `Approved` (*read-only*), mencatat waktu persetujuan, dan menampilkan badge `Approved` pada `SCR-03: Academic Outline Editorial Canvas` serta `SCR-04: Outline Version History Drawer`.

### Alternate Courses (Rainy Days)

- **A1 — Upaya Penyuntingan pada Outline Berstatus `Approved` (setelah Langkah 2)**: Apabila peneliti mencoba mengubah `SectionField` pada `PaperOutline` yang sudah berstatus `Approved`, sistem menampilkan dialog konfirmasi pembuatan draf baru; setelah disetujui peneliti, sistem menggandakan `PaperOutline` menjadi versi draf baru (`vX+1`, status `Draft`) di `SCR-03: Academic Outline Editorial Canvas` tanpa mengubah versi `Approved` sebelumnya.

# Feature Specification: UC-04 Template-Based Paper Outline Generation

**Main Use Case ID**: `UC-04` (`UC-04.1` s.d. `UC-04.5`)
**Feature Branch**: `004-paper-outline-generation`
**Created**: 2026-09-29
**Status**: Approved
**Input**: User description: "UC-04: Template-Based Paper Outline Generation (iciCos DOCX and LaTeX Templates)"
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Baseline**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. Overview & Problem Context

Setelah dokumen penelitian utama peneliti diimpor (`UC-02`) dan diindeks ke basis pengetahuan vektor lokal (`UC-03`), fitur **UC-04: Template-Based Paper Outline Generation** menjembatani konten penelitian tersebut dengan struktur publikasi target (dimulai dengan templat konferensi IEEE `iciCos`). Sistem membaca berkas templat statis (`template.docx`, `template.tex`, dan `outline-sections.yaml`), membentuk definisi seksi ternormalisasi sebagai sumber acuan struktur tunggal, mengambil potongan teks sumber yang relevan per sub-field, serta menyintesis draf kerangka artikel (*outline*) berbantuan LLM yang berlandaskan bukti dokumen sumber dan tunduk pada peninjauan serta persetujuan eksplisit peneliti.

### Baseline Scope & Architectural Decisions

1. **Template-Driven Section Invariance**: Struktur dan urutan seksi wajib ditentukan oleh kombinasi DOCX dan `outline-sections.yaml` (sedangkan LaTeX menjadi acuan konfigurasi ekspor); LLM dilarang menambah, menghapus, atau mengubah urutan/judul seksi wajib.
2. **Source Grounding & `[NEEDS INPUT]`**: Setiap butir sub-field wajib berlandaskan chunk dokumen sumber beserta rujukan halaman/chunk; bagian yang tidak memiliki bukti pada dokumen sumber wajib ditandai `[NEEDS INPUT]` tanpa mengarang data, klaim, maupun referensi.
3. **Human Review, Edit Preservation & Immutable Approval**: Seksi berstatus `Edited` dipertahankan secara bawaan saat regenerasi massal (kecuali peneliti memilih *Reset All Sections*). Outline berstatus `Approved` bersifat imutabel (*read-only*); penyuntingan atau regenerasi pasca-persetujuan mem-fork versi draf baru (`vX+1`).

---

## 2. User Scenarios & Verifiable Acceptance Criteria

Inventaris layar dan navigasi tersedia pada [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md), sedangkan diagram serta narasi kalimat aktif *Basic Course* dan *Alternate Courses* tersedia pada [`./iconix/use-case.puml`](./iconix/use-case.puml) dan [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md).

### Sub-Use Case 1 — `UC-04.1` & `UC-04.5`: Generate Paper Outline & Diagnose Template (Priority: P1)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti memilih dokumen `indexed`, templat `iciCos`, dan bahasa isi di `SCR-01`; sistem menghasilkan `PaperOutline` versi `v1` dengan struktur sub-field sesuai templat, rujukan chunk/halaman, atau penanda `[NEEDS INPUT]` di `SCR-03`, serta melaporkan diagnostik templat di `SCR-05` bila berkas templat bermasalah.

**Acceptance Scenarios**:

1. **Given** dokumen penelitian berstatus `indexed` dan berkas templat `iciCos` lengkap di `SCR-01`, **When** peneliti menekan "Generate Outline", **Then** sistem melewati tahapan progres di `SCR-02`, memvalidasi kehadiran serta urutan seluruh seksi wajib, menyimpan draf `v1` dengan rujukan chunk/halaman atau `[NEEDS INPUT]`, dan menampilkan `SCR-03`.
2. **Given** berkas templat hilang atau rusak (*Alternate Course A2 / `UC-04.5`*), **When** generasi dimulai, **Then** sistem membatalkan pembuatan draf, menandai status `failed`, dan menampilkan rincian diagnostik pada `SCR-05`.
3. **Given** dokumen sumber tidak memuat informasi untuk sub-field tertentu (*Alternate Course A4*), **When** LLM menyintesis sub-field tersebut, **Then** sistem menuliskan `[NEEDS INPUT]` tanpa memfabrikasi angka, metode, atau sitasi.

### Sub-Use Case 2 — `UC-04.2`: Review & Edit Outline Section Fields (Priority: P2)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti meninjau rujukan sumber di panel kanan `SCR-03` dan menyunting teks sub-field sehingga ditandai `Edited`.

**Acceptance Scenarios**:

1. **Given** draf outline terbuka di `SCR-03`, **When** peneliti memilih seksi dan mengubah isi suatu sub-field, **Then** sistem menampilkan cuplikan chunk serta halaman asal di panel kanan, menyimpan perubahan teks, dan memberikan status `Edited` pada field serta seksi terkait.

### Sub-Use Case 3 — `UC-04.3`: Regenerate Outline or Single Section (Priority: P3)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti meregenerasi satu seksi atau seluruh outline menjadi versi baru `vX+1` dengan proteksi bawaan terhadap seksi `Edited`.

**Acceptance Scenarios**:

1. **Given** draf outline memiliki seksi berstatus `Edited` di `SCR-03`, **When** peneliti menjalankan "Regenerate Entire Outline" tanpa mencentang "Reset All Sections", **Then** sistem membuat versi `vX+1` yang mempertahankan seksi `Edited` secara utuh dan hanya menyintesis ulang seksi lainnya.

### Sub-Use Case 4 — `UC-04.4`: Approve & Version Paper Outline (Priority: P4)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti menyetujui outline sehingga dikunci `Approved` (*read-only*), dan setiap upaya sunting berikutnya mem-fork versi draf baru.

**Acceptance Scenarios**:

1. **Given** peneliti menekan "Approve Outline" dan mengonfirmasi dialog persetujuan di `SCR-03`, **When** persetujuan disimpan, **Then** versi tersebut dikunci sebagai `Approved` dan upaya penyuntingan berikutnya menghasilkan salinan draf baru `vX+1` tanpa mengubah versi `Approved`.

---

## 3. System Requirements

### 3.1 Functional Requirements (FR)

- **FR-001**: Sistem HARUS hanya mengizinkan pemilihan dokumen sumber milik peneliti yang telah berstatus `indexed`, serta menonaktifkan dokumen berstatus lain disertai keterangan alasan pada `SCR-01`.
- **FR-002**: Sistem HARUS membaca aset templat modular per subfolder `backend/src/templates/<template_id>/` (`template.docx`, `template.tex`, `outline-sections.yaml`) dan memblokir generasi dengan diagnostik jelas pada `SCR-05` apabila berkas hilang atau rusak.
- **FR-003**: Apabila terdapat perbedaan seksi antara DOCX dan LaTeX, sistem HARUS menerapkan preseden DOCX + `outline-sections.yaml` untuk struktur dan urutan seksi outline serta LaTeX untuk konfigurasi ekspor.
- **FR-004**: Sistem HARUS mengisi setiap sub-field seksi secara ringkas (1–3 kalimat/butir terarah) dalam bahasa pilihan peneliti (`en_ieee` atau `id_formal`) dengan tetap mempertahankan judul seksi resmi templat serta istilah teknis/nama entitas asli.
- **FR-005**: Sistem HARUS menjaga invariansi seksi templat: seluruh seksi wajib hadir sesuai urutan baku tanpa penambahan, penghapusan, atau perubahan judul seksi wajib oleh LLM.
- **FR-006**: Sistem HARUS membubuhkan penanda `[NEEDS INPUT]` pada sub-field yang tidak memiliki bukti dukung di dokumen sumber dan DILARANG mengarang angka eksperimen, klaim ilmiah, maupun sitasi fiktif.
- **FR-007**: Setiap sub-field terisi (`Filled`) HARUS menyimpan dan menampilkan rujukan sumber (`document_id`, `chunk_id`, `page_number`, dan cuplikan teks sumber) pada `SCR-03`.
- **FR-008**: Sistem HARUS memvalidasi struktur keluaran LLM terhadap `OutlineDefinition` sebelum ditampilkan dengan percobaan ulang otomatis maksimal 2 kali bila validasi skema gagal, serta menolak permintaan generasi ganda bersamaan (`HTTP 409`).
- **FR-009**: Sistem HARUS mengizinkan penyuntingan manual sub-field (menandai `Edited`) dan mempertahankan seksi `Edited` secara bawaan saat regenerasi seluruh outline ke versi `vX+1` kecuali peneliti memilih "Reset All Sections".
- **FR-010**: Sistem HARUS mewajibkan persetujuan eksplisit peneliti (*Approve Outline*) sebelum outline berstatus `Approved`, mengunci versi `Approved` secara imutabel, mem-fork draf baru `vX+1` saat versi `Approved` hendak disunting, menyediakan riwayat versi di `SCR-04`, menampilkan progres 6 tahap di `SCR-02`, serta menegakkan isolasi akses per peneliti.

### 3.2 Non-Functional Requirements (NFR)

- **NFR-001 (Performance & Non-Blocking Execution)**: Pembuatan draf outline untuk dokumen penelitian standar berjalan secara asinkron di latar belakang dengan target waktu selesai di bawah 45 detik pada kondisi layanan LLM normal.
- **NFR-002 (Structural Determinism & Immutability)**: Templat yang sama selalu menghasilkan pohon seksi yang deterministik, sementara berkas dokumen sumber maupun berkas templat statis bersifat *read-only*.
- **NFR-003 (Actionable Error Handling & Editorial Usability)**: Kegagalan templat atau timeout LLM disajikan dengan pesan yang jelas tanpa mengekspos *stack trace* internal.

### 3.3 Core Domain Vocabulary Summary

- **`PaperWorkspace`** & **`ResearchDocument`**: Ruang kerja artikel peneliti dan dokumen sumber utama yang telah terindeks.
- **`PaperTemplate`**, **`OutlineDefinition`**, & **`TemplateSectionRule`**: Aset templat konferensi, skema seksi ternormalisasi, serta aturan urutan/kewajiban tiap seksi.
- **`PaperOutline`**, **`OutlineSection`**, **`SectionField`**, & **`SourceReference`**: Draf outline ber-versi, butir seksi, isian sub-field terstruktur, dan bukti rujukan chunk/halaman dokumen sumber.

---

## 4. Success Criteria & Scope Boundaries

### Measurable Success Criteria

- **SC-001**: 100% draf outline yang dihasilkan dari templat `iciCos` memuat seluruh seksi wajib dalam penamaan dan urutan yang persis sesuai `OutlineDefinition`.
- **SC-002**: Sub-field tanpa bukti dokumen sumber ditandai `[NEEDS INPUT]` tanpa fabrikasi klaim/sitasi, dan sub-field berstatus `Filled` memiliki rujukan halaman/chunk sumber yang valid.
- **SC-003**: 100% regenerasi bawaan mempertahankan seksi `Edited` ke dalam versi baru `vX+1`, dan versi berstatus `Approved` terlindungi penuh dari penimpaan langsung.

### Assumptions & Out of Scope

- **Assumptions**: Dokumen riset utama telah selesai diindeks oleh `UC-03`; berkas templat `iciCos` dikelola secara statis di repositori backend.
- **Out of Scope**: Penyusunan narasi paragraf naskah utuh per seksi (`UC-06`), penggabungan lintas multi-dokumen (`UC-05`), validasi BibTeX dan kompilasi ekspor PDF/LaTeX akhir (`UC-07`), serta unggah templat kustom oleh pengguna.

---

## 5. ICONIX Requirements Review & Artifact Verification (Specification Gate)

### Generated Requirements Analysis Artifacts (`./iconix/`)

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **GUI Storyboard** | [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md) | Markdown + Mermaid alur navigasi `SCR-01` s.d. `SCR-05` | [x] |
| **Initial Domain Model** | [`./iconix/domain-model.mmd`](./iconix/domain-model.mmd) | Mermaid `classDiagram` — murni 9 kelas domain + `o--`/`--` (**tanpa atribut, tanpa method, tanpa multiplisitas**) | [x] |
| **Use Case Diagram** | [`./iconix/use-case.puml`](./iconix/use-case.puml) | PlantUML `@startuml` monokrom — Aktor `PENELITI`, `rectangle` + `package`, relasi `<<extend>>` | [x] |
| **Use Case Scenarios** | [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md) | Kalimat aktif *Basic Course* & *Alternate Courses* (`A1`..`A8`) merujuk layar dan objek domain | [x] |

### Specification Gate Checklist

| Review Criterion | Status | Verification Notes |
| --- | :---: | --- |
| **1. Initial Domain Model Purity** | PASS | `./iconix/domain-model.mmd` hanya memuat nama konsep domain dan relasi konseptual dasar tanpa atribut, method, maupun multiplisitas. |
| **2. Disintermangled Use Cases & FRs** | PASS | `FR-001`..`FR-010` dan `NFR-001`..`NFR-003` tetap di `spec.md`, terpisah dari skenario aktif di `./iconix/use-case-scenarios.md`. |
| **3. Grounded Screen & Noun Vocabulary** | PASS | Seluruh skenario `UC-04.1`..`UC-04.5` merujuk konsisten ke `SCR-01`..`SCR-05` dan objek domain pada `./iconix/domain-model.mmd`. |
| **4. Verifiable Acceptance Criteria** | PASS | Invariansi templat, penanda `[NEEDS INPUT]`, rujukan sumber, proteksi seksi `Edited`, dan imutabilitas `Approved` dapat diuji secara langsung. |
| **5. Constitution Compliance** | PASS | Spesifikasi mematuhi seluruh Core Principles dan Development Constraints pada `.specify/memory/constitution.md` (termasuk grounding sumber ilmiah dan kendali validasi peneliti). |

*SPECIFICATION GATE STATUS*: **[APPROVED TO PROCEED TO PRELIMINARY DESIGN]**

# Feature Specification: UC-03 Document Indexing and Local Embedding

**Main Use Case ID**: `UC-03` (`UC-03a`, `UC-03b`, `UC-03c`)
**Feature Branch**: `003-document-indexing-embedding`
**Created**: 2026-09-21
**Status**: Completed (Implemented & Verified)
**Input**: User description: "UC-03: Document Indexing and Local Embedding — mengubah hasil ekstraksi dokumen menjadi knowledge base berbasis vektor untuk semantic retrieval pada paper generator iciCos."
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Baseline**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. Overview & Problem Context

Setelah `UC-02` mengekstrak teks dokumen dan menandai statusnya sebagai `extracted`, fitur **UC-03: Document Indexing and Local Embedding** menerima referensi `document_id` lalu menjalankan pipeline transformasi latar belakang: membersihkan teks, memecahnya menjadi potongan teks (*chunk*) terkelola beserta informasi nomor halaman dan seksi, menghasilkan representasi vektor berdimensi 768 menggunakan model embedding lokal (`intfloat/multilingual-e5-base`), serta menyimpannya ke PostgreSQL dengan ekstensi `pgvector`.

### Clarifications & Boundary Decisions

- **Model Embedding Lokal (Tanpa API Cloud)**: Seluruh pembuatan embedding dijalankan secara lokal dengan konvensi prefiks `"passage: "` saat pengindeksan dan `"query: "` saat pencarian kemiripan; sistem dilarang menggunakan Gemini Text Embedding API atau layanan embedding eksternal.
- **Multi-Version & Pengarsipan Audit (`UC-03c`)**: Saat dokumen diindeks ulang (*re-index*), versi indeks lama beserta seluruh chunk-nya tidak dihapus paksa melainkan ditandai sebagai `archived` untuk audit ilmiah, sementara versi indeks baru menjadi versi aktif.
- **Batas Ruang Lingkup**: `UC-03` menyediakan basis pengetahuan vektor dan pencarian kemiripan dasar untuk verifikasi indeks, tetapi tidak menyusun kerangka artikel (`UC-04`) maupun memanggil LLM generatif (`UC-06`).

---

## 2. User Scenarios & Verifiable Acceptance Criteria

Spesifikasi layar dan token visual tersedia pada [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md), sedangkan diagram serta skenario kalimat aktif *Basic Course* dan *Alternate Courses* tersedia pada [`./iconix/use-case.puml`](./iconix/use-case.puml) dan [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md).

### Sub-Use Case 1 — `UC-03`: Index Document and Generate Local Embeddings (Priority: P1)

- **Actor**: Peneliti (dijalankan melalui relasi `<<include>>` setelah impor `UC-02` selesai)
- **Scenario Summary**: Sistem memproses dokumen berstatus `extracted` menjadi chunk bersih berefek vektor 768 dimensi yang tersimpan secara transaksional di `pgvector` hingga berstatus `indexed`.

**Acceptance Scenarios**:

1. **Given** dokumen peneliti berstatus `extracted` dengan teks ekstraksi valid, **When** event `UC-02` memicu pengindeksan, **Then** sistem melewati tahapan `queued` $\rightarrow$ `cleaning` $\rightarrow$ `chunking` $\rightarrow$ `embedding` $\rightarrow$ `storing` $\rightarrow$ `indexed` dan menyimpan seluruh chunk beserta metadata halaman/seksi tanpa pemanggilan API embedding eksternal.
2. **Given** kombinasi dokumen, checksum, model, dan konfigurasi chunking telah memiliki indeks aktif (*Alternate Course A5*), **When** permintaan pengindeksan identik diterima, **Then** sistem menolak pembuatan duplikat tanpa mengubah data yang sudah ada.
3. **Given** teks ekstraksi kosong, model gagal dimuat, atau dimensi vektor tidak sesuai (*Alternate Courses A2–A4*), **When** pipeline berjalan, **Then** sistem membatalkan penyimpanan parsial dan menandai status sebagai `failed` dengan pesan kesalahan ramah pengguna.

### Sub-Use Case 2 — `UC-03a`: Monitor Indexing Status & Verify Similarity Search (Priority: P1)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti memantau progres pengindeksan di `SCR-05`, meninjau metrik indeks di `SCR-06`, serta memverifikasi kueri kemiripan semantik.

**Acceptance Scenarios**:

1. **Given** dokumen sedang atau selesai diindeks, **When** peneliti membuka `SCR-05` dan `SCR-06`, **Then** status tahapan, jumlah chunk, nama model, dimensi `768`, dan fingerprint tampil akurat serta kueri uji kemiripan mengembalikan chunk relevan milik peneliti beserta metadata sumber.

### Sub-Use Case 3 — `UC-03b` & `UC-03c`: Retry Failed Indexing & Re-index with Archival (Priority: P2)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti menjalankan ulang pengindeksan yang gagal (`UC-03b`) atau membuat versi indeks baru sambil mengarsipkan versi lama (`UC-03c`).

**Acceptance Scenarios**:

1. **Given** dokumen berstatus `failed` di `SCR-05`/`SCR-06`, **When** peneliti menekan "Retry Indexing", **Then** pekerjaan dijadwalkan ulang ke status `queued` dan diproses kembali dari awal.
2. **Given** dokumen berstatus `indexed` dan peneliti mengonfirmasi di `SCR-07`, **When** re-indexing dijalankan, **Then** versi lama ditandai `archived` tanpa penghapusan chunk lama dan versi baru dibuat sebagai indeks aktif.

---

## 3. System Requirements

### 3.1 Functional Requirements (FR)

- **FR-001**: Sistem HARUS menerima `document_id` dari `UC-02` sebagai pemicu pengindeksan.
- **FR-002**: Sistem HARUS memverifikasi kepemilikan `researcher_id` sebelum mengakses dokumen maupun chunk dan menolak akses lintas peneliti.
- **FR-003**: Sistem HARUS memproses pengindeksan hanya apabila `import_status` dokumen adalah `extracted`.
- **FR-004**: Sistem HARUS memuat teks, halaman, seksi, dan metadata hasil ekstraksi `UC-02`.
- **FR-005**: Sistem HARUS membersihkan karakter kendali, spasi berlebih, dan artefak ekstraksi tanpa merusak notasi ilmiah.
- **FR-006**: Sistem HARUS memecah teks menjadi chunk sesuai `chunk_size` dan `chunk_overlap` sistem.
- **FR-007**: Sistem HARUS mempertahankan metadata sumber (`chunk_index`, `page_number`, dan `section_name` bila tersedia) pada setiap chunk.
- **FR-008**: Sistem HARUS menambahkan prefiks `"passage: "` pada setiap chunk sebelum pembuatan embedding.
- **FR-009**: Sistem HARUS menghasilkan vektor embedding menggunakan model Hugging Face lokal yang dimuat satu kali dan digunakan kembali.
- **FR-010**: Sistem TIDAK BOLEH menggunakan Gemini Text Embedding API atau layanan embedding eksternal untuk proses pengindeksan.
- **FR-011**: Sistem HARUS menyimpan chunk, vektor embedding, dan metadata sumber secara transaksional ke PostgreSQL/`pgvector` setelah memvalidasi kesesuaian dimensi vektor (`768`).
- **FR-012**: Sistem HARUS mencatat metadata versi konfigurasi pengindeksan (nama/versi model, dimensi, checksum sumber, fingerprint, `chunk_size`, `chunk_overlap`) dan status bertahap (`queued` $\rightarrow$ `cleaning` $\rightarrow$ `chunking` $\rightarrow$ `embedding` $\rightarrow$ `storing` $\rightarrow$ `indexed` | `failed` | `archived`).
- **FR-013**: Sistem HARUS mencegah duplikasi pengindeksan berdasarkan fingerprint deterministik.
- **FR-014**: Sistem HARUS mendukung re-indexing dengan mengarsipkan versi aktif lama (`archived`) sebelum membuat versi baru setelah konfirmasi peneliti, serta menyediakan mekanisme *retry* untuk pekerjaan gagal atau *stale*.
- **FR-015**: Sistem HARUS menyediakan pencarian kemiripan semantik dasar (prefiks `"query: "`) yang mengembalikan chunk relevan beserta `document_title`, `page_number` / `section_name`, dan `chunk_index`, serta menampilkan progres pada `SCR-05`–`SCR-07`.

### 3.2 Non-Functional Requirements (NFR)

- **NFR-001 (Model Reuse & Batch Efficiency)**: Model embedding lokal dimuat satu kali pada memori proses dan memproses chunk secara *batch* tanpa pemuatan ulang per dokumen.
- **NFR-002 (Non-Blocking Background Execution)**: Pipeline pengindeksan berjalan asinkron di latar belakang tanpa memblokir respons API atau antarmuka pengguna.
- **NFR-003 (Tenant Isolation & Reproducibility)**: Seluruh query chunk terisolasi ketat per `researcher_id`, dan konfigurasi serta teks yang identik menghasilkan fingerprint deterministik.
- **NFR-004 (Fault Isolation & Visibility)**: Kegagalan satu dokumen tidak mengganggu dokumen lain, dan perubahan tahapan tampil di antarmuka dengan jeda polling maksimal 5 detik.

### 3.3 Core Domain Vocabulary Summary

- **`ResearcherAccount`**: Peneliti pemilik dokumen dan basis pengetahuan vektor yang terisolasi.
- **`Document`**: Dokumen sumber berstatus `extracted` dari `UC-02`.
- **`IndexingRecord`**: Rekam jejak satu versi siklus pengindeksan pada suatu `Document` (diperhalus menjadi `DocumentIndexVersion` & `IndexingJob` pada tahap desain).
- **`DocumentChunk`**: Potongan teks terkecil dalam basis pengetahuan yang menyimpan teks, vektor embedding lokal, dan rujukan lokasi halaman/seksi dokumen sumber.

---

## 4. Success Criteria & Scope Boundaries

### Measurable Success Criteria

- **SC-001**: Dokumen PDF dan DOCX berstatus `extracted` berhasil diindeks penuh ke `pgvector` dengan 100% chunk memiliki `document_id`, `chunk_index`, serta `page_number` atau `section_name`.
- **SC-002**: Nol pemanggilan jaringan ke Gemini Text Embedding API atau layanan embedding eksternal selama pengindeksan.
- **SC-003**: Pencarian kemiripan dasar (`"query: "`) mengembalikan chunk relevan milik peneliti beserta metadata sumber, dan pengindeksan ulang dokumen ber-fingerprint sama tidak menghasilkan duplikasi chunk.
- **SC-004**: Kegagalan menampilkan alasan ramah pengguna beserta aksi "Retry Indexing", sementara re-indexing mengarsipkan versi lama sebagai `archived` tanpa kehilangan data audit.

### Assumptions & Out of Scope

- **Assumptions**: PostgreSQL `pgvector` aktif dengan kolom `VECTOR(768)` untuk model `intfloat/multilingual-e5-base`; konfigurasi ukuran chunk dikelola melalui variabel lingkungan sistem.
- **Out of Scope**: Autentikasi OAuth (`UC-01`), penelusuran/ekstraksi Google Drive (`UC-02`), penyusunan kerangka artikel berbasis templat (`UC-04`), pemanggilan LLM generatif penyusun draf (`UC-06`), serta ekspor LaTeX/PDF (`UC-07`/`UC-08`).

---

## 5. ICONIX Requirements Review & Artifact Verification (Specification Gate)

### Generated Requirements Analysis Artifacts (`./iconix/`)

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **GUI Storyboard** | [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md) | Markdown + Mermaid navigasi `SCR-05` s.d. `SCR-07` (*Academic Editorial Canvas*) | [x] |
| **Initial Domain Model** | [`./iconix/domain-model.mmd`](./iconix/domain-model.mmd) | Mermaid `classDiagram` — murni kelas domain + `o--` (**tanpa atribut, tanpa method, tanpa multiplisitas**) | [x] |
| **Use Case Diagram** | [`./iconix/use-case.puml`](./iconix/use-case.puml) | PlantUML `@startuml` monokrom — Aktor `PENELITI`, `rectangle` + `package`, relasi `<<include>>` & `<<extend>>` | [x] |
| **Use Case Scenarios** | [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md) | Kalimat aktif *Basic Course* & *Alternate Courses* (`A1`..`A6`) merujuk layar dan objek domain | [x] |

### Specification Gate Checklist

| Review Criterion | Status | Verification Notes |
| --- | :---: | --- |
| **1. Initial Domain Model Purity** | PASS | `./iconix/domain-model.mmd` murni memuat `ResearcherAccount`, `Document`, `IndexingRecord`, dan `DocumentChunk` dengan relasi `has-a` tanpa atribut maupun operasi. |
| **2. Disintermangled Use Cases & FRs** | PASS | Kebutuhan deklaratif `FR-001`..`FR-015` dan `NFR-001`..`NFR-004` berada di `spec.md`, terpisah dari narasi aktif di `./iconix/use-case-scenarios.md`. |
| **3. Grounded Screen & Noun Vocabulary** | PASS | Seluruh skenario merujuk konsisten pada `SCR-05`..`SCR-07` dan entitas domain awal. |
| **4. Verifiable Acceptance Criteria** | PASS | Seluruh skenario sukses, kegagalan, *retry*, pengarsipan versi, dan pencarian kemiripan dapat diverifikasi secara objektif. |
| **5. Constitution Compliance** | PASS | Spesifikasi mematuhi Core Principles dan Development Constraints pada `.specify/memory/constitution.md` (RAG diposisikan sebagai kapabilitas pendukung aplikasi, bukan metodologi rekayasa utama). |

*SPECIFICATION GATE STATUS*: **[APPROVED TO PROCEED TO PRELIMINARY DESIGN]**

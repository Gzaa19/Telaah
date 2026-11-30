# Feature Specification: UC-02 Google Drive Connection and Document Import

**Main Use Case ID**: `UC-02` (`UC-02a`, `UC-02b`)
**Feature Branch**: `002-drive-document-import`
**Created**: 2026-09-19
**Status**: Approved
**Input**: User description: "UC-02: Browse dokumen dari Google Drive, pilih file PDF atau DOCX, dan import untuk ekstraksi teks yang akan dikirim ke pipeline indexing (UC-03)."
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Baseline**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. Overview & Problem Context

Setelah peneliti terautentikasi dan memberikan izin `drive.readonly` melalui `UC-01`, fitur **UC-02: Google Drive Connection and Document Import** memungkinkan peneliti menelusuri folder serta mencari berkas di Google Drive langsung dari dalam aplikasi Telaah, memilih berkas dokumen penelitian bertipe PDF atau DOCX, mengunduh konten berkas secara *read-only*, mengekstrak teks beserta struktur halamannya, dan memicu pipeline pengindeksan `UC-03` begitu status dokumen mencapai `extracted`.

### Clarifications & Boundary Decisions

- **Batas Tanggung Jawab `UC-02` vs `UC-03`**: `UC-02` berakhir tepat setelah status dokumen menjadi `extracted` dan event berisi `document_id` dikirim ke `UC-03`. Pembersihan teks untuk retrieval, pemotongan chunk, pembuatan embedding lokal, dan penyimpanan vektor adalah tanggung jawab `UC-03`.
- **Sifat Akses Non-Destruktif**: Seluruh interaksi ke Google Drive bersifat *read-only*; sistem tidak pernah memodifikasi, memindahkan, atau menghapus berkas di Google Drive peneliti.
- **Sub-Use Case**: `UC-02a` (*Browse and Search Drive Files*) dan `UC-02b` (*Retry Failed Document Import*).

---

## 2. User Scenarios & Verifiable Acceptance Criteria

Inventaris layar dan navigasi tersedia pada [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md), sedangkan diagram serta narasi kalimat aktif *Basic Course* dan *Alternate Courses* didokumentasikan pada [`./iconix/use-case.puml`](./iconix/use-case.puml) dan [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md).

### Sub-Use Case 1 — `UC-02a`: Browse and Search Drive Files (Priority: P1)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti membuka peramban berkas Google Drive dari halaman pustaka, menavigasi folder dengan *breadcrumb*, mencari nama berkas, dan melihat berkas PDF/DOCX yang dapat dipilih.

**Acceptance Scenarios**:

1. **Given** peneliti memiliki token `drive.readonly` valid di `SCR-01`, **When** peneliti menekan "Tambah Dokumen" dan menelusuri subfolder atau mencari kata kunci di `SCR-02`, **Then** sistem menampilkan daftar folder serta berkas dengan hanya tipe PDF dan DOCX yang aktif untuk dipilih.
2. **Given** token akses Google Drive telah kedaluwarsa (*Alternate Course A1*), **When** peneliti membuka `SCR-02`, **Then** sistem memperbarui token secara otomatis atau meminta pemulihan otorisasi Drive bila *refresh token* telah dicabut tanpa menghapus sesi lokal peneliti.

### Sub-Use Case 2 — `UC-02`: Import and Extract Drive Document (Priority: P1)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti mengonfirmasi impor berkas PDF/DOCX terpilih, sistem mengunduh dan mengekstrak teks per halaman/seksi di latar belakang, menyimpan metadata + hasil ekstraksi, mengubah status menjadi `extracted`, lalu memicu `UC-03`.

**Acceptance Scenarios**:

1. **Given** peneliti memilih berkas PDF atau DOCX baru di `SCR-02` dan menekan "Import Sekarang" di `SCR-03`, **When** proses pengunduhan dan ekstraksi berhasil, **Then** sistem menyimpan `Document`, `ExtractedText`, serta `ExtractedPage`, memperbarui status menjadi `extracted`, dan men-dispatch job ke `UC-03` dengan `document_id`.
2. **Given** berkas dengan ID Google Drive yang sama sudah pernah diimpor (*Alternate Course A3*), **When** peneliti menekan konfirmasi impor, **Then** sistem menampilkan peringatan duplikasi di `SCR-03` dan meminta konfirmasi eksplisit sebelum menimpa data lama.
3. **Given** berkas PDF hasil pindaian gambar tanpa teks digital, terenkripsi, atau gagal diunduh (*Alternate Courses A4–A6*), **When** ekstraksi/unduhan dijalankan, **Then** sistem mengubah status menjadi `failed`, menyimpan alasan kegagalan ramah pengguna, dan menampilkan opsi "Coba Lagi" di `SCR-04`.

### Sub-Use Case 3 — `UC-02b`: Retry Failed Document Import (Priority: P2)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti memulai ulang proses unduh dan ekstraksi pada dokumen berstatus `failed`.

**Acceptance Scenarios**:

1. **Given** suatu dokumen memiliki status `failed` di `SCR-01` atau `SCR-04`, **When** peneliti menekan tombol "Coba Lagi", **Then** sistem mengatur ulang status dokumen ke `importing`, membersihkan alasan gagal sebelumnya, dan menjadwalkan ulang proses unduh serta ekstraksi.

---

## 3. System Requirements

### 3.1 Functional Requirements (FR)

- **FR-001**: Sistem HARUS menampilkan daftar berkas dan folder dari Google Drive peneliti menggunakan token `drive.readonly` di dalam aplikasi Telaah.
- **FR-002**: Sistem HARUS memungkinkan peneliti menelusuri struktur subfolder Google Drive lengkap dengan navigasi *breadcrumb*.
- **FR-003**: Sistem HARUS menyediakan pencarian berkas berdasarkan nama di Google Drive peneliti.
- **FR-004**: Sistem HARUS membatasi pemilihan impor hanya untuk berkas bertipe PDF dan DOCX; tipe berkas lain ditampilkan dalam keadaan nonaktif.
- **FR-005**: Sistem HARUS menampilkan modal konfirmasi impor (`SCR-03`) berisi nama, ukuran, tipe, dan waktu modifikasi berkas sebelum proses dimulai.
- **FR-006**: Sistem HARUS mengunduh aliran konten berkas dari Google Drive menggunakan token `drive.readonly` yang valid.
- **FR-007**: Sistem HARUS mengekstrak teks dari berkas PDF dan DOCX yang berhasil diunduh beserta pemisahan per halaman (PDF) atau per seksi (DOCX).
- **FR-008**: Sistem HARUS menyimpan teks hasil ekstraksi dan metadata berkas (ID Google Drive, nama, tipe, ukuran, checksum MD5, waktu modifikasi, serta identitas peneliti pemilik).
- **FR-009**: Sistem HARUS mengelola status siklus impor dokumen: `importing`, `extracting`, `extracted`, dan `failed`.
- **FR-010**: Segera setelah status dokumen menjadi `extracted`, sistem HARUS mengirim event/job ke `UC-03` dengan `document_id` sebagai referensi tanpa menjalankan pemotongan chunk atau pembuatan embedding di dalam `UC-02`.
- **FR-011**: Sistem HARUS mendeteksi duplikasi impor berdasarkan kombinasi ID Google Drive dan peneliti, serta meminta konfirmasi sebelum impor ulang.
- **FR-012**: Sistem HARUS menyimpan alasan kegagalan yang mudah dipahami peneliti saat unduhan atau ekstraksi gagal serta menyediakan tombol "Coba Lagi".
- **FR-013**: Sistem HARUS memperbarui tampilan progres impor secara berkala pada `SCR-04`.
- **FR-014**: Sistem HARUS menangani kedaluwarsa token OAuth melalui pembaruan otomatis atau permintaan otorisasi ulang tanpa menghilangkan konteks kerja peneliti.
- **FR-015**: Sistem TIDAK BOLEH mengubah, memindahkan, atau menghapus berkas apa pun di Google Drive peneliti.

### 3.2 Non-Functional Requirements (NFR)

- **NFR-001 (Performance)**: Penampilan daftar berkas Google Drive per halaman HARUS responsif sehingga peneliti dapat langsung menavigasi folder dan pencarian.
- **NFR-002 (Security & Privacy)**: Akses Google Drive dibatasi pada `drive.readonly`, token tersimpan terenkripsi, dan dokumen hanya dapat diakses oleh peneliti pemiliknya.
- **NFR-003 (Non-Destructive Access)**: Operasi ke Google Drive API murni bersifat baca (*read-only*).
- **NFR-004 (Fault Isolation)**: Kegagalan impor pada satu dokumen TIDAK BOLEH mengganggu proses impor dokumen lainnya.

### 3.3 Core Domain Vocabulary Summary

- **`ResearcherAccount`**: Peneliti terautentikasi yang memiliki koleksi dokumen yang diimpor.
- **`Document`**: Representasi metadata berkas penelitian dari Google Drive beserta status proses impor.
- **`ExtractedText`**: Konten teks utuh hasil ekstraksi berkas `Document` yang akan dikonsumsi oleh `UC-03`.
- **`ExtractedPage`**: Unit teks per halaman (PDF) atau per seksi (DOCX) di bawah `ExtractedText` sebagai sumber rujukan halaman.

---

## 4. Success Criteria & Scope Boundaries

### Measurable Success Criteria

- **SC-001**: Peneliti dapat menelusuri folder, menggunakan *breadcrumb*, serta mencari nama berkas Google Drive dari `SCR-02` dengan hanya berkas PDF dan DOCX yang dapat dipilih.
- **SC-002**: Berkas PDF digital dan DOCX yang dipilih berhasil diunduh, diekstrak ke `ExtractedText` dan `ExtractedPage`, mencapai status `extracted`, serta men-dispatch job `UC-03` dengan `document_id` yang sesuai.
- **SC-003**: Dokumen duplikat menampilkan konfirmasi sebelum ditimpa, dan dokumen gagal (`failed`) menampilkan alasan jelas beserta aksi "Coba Lagi" yang berfungsi.
- **SC-004**: Nol perubahan pada berkas asli di Google Drive peneliti selama maupun sesudah proses impor.

### Assumptions & Out of Scope

- **Assumptions**: Berkas PDF sumber adalah PDF digital yang memiliki lapisan teks (bukan citra pindaian murni tanpa OCR); pemrosesan unduhan dan ekstraksi dilakukan di backend.
- **Out of Scope**: Login OAuth awal (`UC-01`), pembersihan teks untuk retrieval, chunking, pembuatan embedding lokal, penyimpanan pgvector, dan pencarian kemiripan semantik (`UC-03`), unggah berkas lokal langsung di luar Google Drive, serta penyuntingan isi dokumen sumber.

---

## 5. ICONIX Requirements Review & Artifact Verification (Specification Gate)

### Generated Requirements Analysis Artifacts (`./iconix/`)

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **GUI Storyboard** | [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md) | Markdown + Mermaid navigasi `SCR-01` s.d. `SCR-04` | [x] |
| **Initial Domain Model** | [`./iconix/domain-model.mmd`](./iconix/domain-model.mmd) | Mermaid `classDiagram` — murni kelas domain + `o--` (**tanpa atribut, tanpa method, tanpa multiplisitas**) | [x] |
| **Use Case Diagram** | [`./iconix/use-case.puml`](./iconix/use-case.puml) | PlantUML `@startuml` monokrom — Aktor `PENELITI`, `rectangle` + `package`, relasi `<<include>>` & `<<extend>>` | [x] |
| **Use Case Scenarios** | [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md) | Kalimat aktif *Basic Course* & *Alternate Courses* (`A1`..`A6`) merujuk layar dan objek domain | [x] |

### Specification Gate Checklist

| Review Criterion | Status | Verification Notes |
| --- | :---: | --- |
| **1. Initial Domain Model Purity** | PASS | `./iconix/domain-model.mmd` hanya memuat `ResearcherAccount`, `Document`, `ExtractedText`, dan `ExtractedPage` dengan relasi `has-a` tanpa atribut dan tanpa method. |
| **2. Disintermangled Use Cases & FRs** | PASS | `FR-001`..`FR-015` dan `NFR-001`..`NFR-004` tetap di `spec.md`, terpisah dari narasi aktif pada `./iconix/use-case-scenarios.md`. |
| **3. Grounded Screen & Noun Vocabulary** | PASS | Seluruh skenario `UC-02a`, `UC-02`, dan `UC-02b` merujuk konsisten pada `SCR-01`..`SCR-04` serta model domain awal. |
| **4. Verifiable Acceptance Criteria** | PASS | Seluruh kebutuhan fungsional dan batas ruang lingkup dengan `UC-03` memiliki kriteria penerimaan yang dapat diuji. |
| **5. Constitution Compliance** | PASS | Spesifikasi selaras dengan Core Principles dan Development Constraints pada `.specify/memory/constitution.md`. |

*SPECIFICATION GATE STATUS*: **[APPROVED TO PROCEED TO PRELIMINARY DESIGN]**

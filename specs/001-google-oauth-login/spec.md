# Feature Specification: Google OAuth Login & Drive Access Authorization

**Main Use Case ID**: `UC-01`
**Feature Branch**: `001-google-oauth-login`
**Created**: 2026-09-16
**Status**: Approved
**Input**: User description: "Login via Google OAuth pada aplikasi Paper Generator"
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Baseline**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. Overview & Problem Context

Telaah adalah aplikasi web berbantuan AI yang membantu peneliti (dosen, mahasiswa, dan praktisi riset) menyusun draf artikel ilmiah sesuai templat konferensi (seperti IEEE `iciCos`) berdasarkan dokumen penelitian yang tersimpan di Google Drive.

Fitur **UC-01: Google OAuth Login & Drive Access Authorization** menyediakan mekanisme autentikasi tunggal tanpa kata sandi lokal menggunakan Google OAuth 2.0, sekaligus meminta persetujuan (*consent*) akses baca minimal (`drive.readonly`) terhadap Google Drive peneliti sebagai fondasi pengambilan dokumen pada fitur berikutnya.

---

## 2. User Scenarios & Verifiable Acceptance Criteria

Detail layar dan alur navigasi tersedia pada [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md), sedangkan diagram serta narasi kalimat aktif *Basic Course* dan *Alternate Courses* didokumentasikan pada [`./iconix/use-case.puml`](./iconix/use-case.puml) dan [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md).

### Sub-Use Case 1 — `UC-01.1`: Authenticate via Google OAuth and Authorize Drive Access (Priority: P1)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti masuk ke aplikasi menggunakan akun Google, memberikan otorisasi akses baca Google Drive, memperoleh sesi lokal aktif 24 jam dengan token OAuth tersimpan terenkripsi, dan diarahkan ke dashboard workspace.

**Acceptance Scenarios**:

1. **Given** peneliti belum memiliki sesi aktif di `SCR-01`, **When** peneliti menekan "Login with Google" dan menyetujui izin profil beserta `drive.readonly` di `SCR-02`, **Then** sistem mengenkripsi token OAuth, menyimpan profil peneliti, menerbitkan sesi aktif 24 jam, dan menampilkan `SCR-03` dengan status Google Drive terhubung.
2. **Given** peneliti berada di `SCR-02` (*Alternate Course A1*), **When** peneliti membatalkan dialog persetujuan Google, **Then** sistem mengembalikan peneliti ke `SCR-01` dengan pemberitahuan "Proses login dibatalkan" tanpa membuat sesi.
3. **Given** peneliti berada di `SCR-02` (*Alternate Course A2*), **When** peneliti menyetujui profil dasar tetapi menolak izin `drive.readonly`, **Then** sistem tetap menerbitkan sesi profil peneliti dengan status akses Drive nonaktif dan menampilkan modal pemulihan izin pada `SCR-04`.
4. **Given** token akses Google Drive telah kedaluwarsa (*Alternate Course A3*), **When** sistem menjalankan pembaruan token otomatis namun *refresh token* telah dicabut secara eksternal, **Then** sistem menandai status Drive terputus dan meminta otorisasi ulang melalui `SCR-04`.

### Sub-Use Case 2 — `UC-01.2`: Terminate Session / Logout (Priority: P2)

- **Primary Actor**: Peneliti
- **Scenario Summary**: Peneliti mengakhiri sesi aktif dari header dashboard sehingga sesi lokal dinonaktifkan dan kuki sesi peramban dibersihkan.

**Acceptance Scenarios**:

1. **Given** peneliti memiliki sesi aktif di `SCR-03`, **When** peneliti menekan tombol "Logout", **Then** sistem menonaktifkan rekaman sesi di basis data, menghapus kuki sesi peramban, dan mengarahkan tampilan kembali ke `SCR-01`.

---

## 3. System Requirements

### 3.1 Functional Requirements (FR)

- **FR-001**: Sistem MUST menyediakan tombol "Login with Google" pada halaman awal (`SCR-01`).
- **FR-002**: Sistem MUST menjalankan alur persetujuan OAuth 2.0 dengan scope profil dasar (`openid`, `email`, `profile`) dan scope baca terbatas Google Drive (`drive.readonly`).
- **FR-003**: Sistem MUST menerbitkan sesi lokal terautentikasi bagi peneliti setelah persetujuan OAuth berhasil dan mengarahkan peramban ke halaman workspace (`SCR-03`).
- **FR-004**: Sistem MUST menyimpan informasi profil dasar peneliti (nama lengkap, alamat email unik, dan URL foto profil apabila tersedia).
- **FR-005**: Sistem MUST menyediakan fungsi "Logout" yang menonaktifkan sesi lokal peneliti, menghapus kuki sesi, dan mengembalikan peramban ke `SCR-01`.
- **FR-006**: Sistem MUST menangani penolakan scope Google Drive dengan menampilkan penjelasan edukatif dan opsi hubungkan ulang pada `SCR-04` tanpa memblokir sesi profil dasar peneliti.
- **FR-007**: Sistem MUST memperbarui *access token* yang kedaluwarsa secara otomatis menggunakan *refresh token* yang masih berlaku tanpa mewajibkan login ulang manual.
- **FR-008**: Sistem MUST mendeteksi pencabutan izin eksternal dari pengaturan akun Google dan meminta otorisasi ulang melalui `SCR-04` saat fitur Drive diakses.

### 3.2 Non-Functional Requirements (NFR)

- **NFR-001 (Performance)**: Pemrosesan callback login hingga pembentukan sesi lokal di `SCR-03` MUST selesai dalam waktu kurang dari 2 detik di luar latensi server eksternal Google.
- **NFR-002 (Security)**: Seluruh *access token* dan *refresh token* MUST NOT disimpan dalam bentuk teks terbuka (*plaintext*); token wajib dienkripsi sebelum disimpan di basis data dan ditransmisikan melalui koneksi aman.
- **NFR-003 (Usability & Error Resilience)**: Setiap kegagalan OAuth (pembatalan pengguna, gangguan jaringan, maupun pencabutan token) MUST menampilkan pesan ramah pengguna yang jelas beserta tindakan pemulihannya.
- **NFR-004 (Data Privacy)**: Aplikasi MUST mematuhi prinsip hak akses minimal (*least privilege*) dengan hanya meminta izin baca dokumen referensi yang relevan.

### 3.3 Core Domain Vocabulary Summary

- **`ResearcherAccount`**: Representasi identitas peneliti pengguna aplikasi Telaah berbasis akun Google unik.
- **`UserSession`**: Representasi masa aktif sesi autentikasi lokal peneliti pada aplikasi.
- **`OAuthCredential`**: Representasi kredensial otorisasi Google OAuth beserta status pemberian hak akses baca Google Drive.

---

## 4. Success Criteria & Scope Boundaries

### Measurable Success Criteria

- **SC-001**: Minimal 95% alur login dan penautan Google Drive selesai dalam waktu kurang dari 5 detik pada kondisi jaringan normal.
- **SC-002**: 100% token otorisasi Google tersimpan dalam bentuk terenkripsi pada penyimpanan persisten.
- **SC-003**: Sesi peneliti tetap berjalan tanpa interupsi login ulang selama masa aktif sesi melalui mekanisme pembaruan token otomatis.

### Assumptions & Out of Scope

- **Assumptions**: Peneliti memiliki akun Google aktif; konfigurasi Google Cloud OAuth Client telah terdaftar dengan URI callback aplikasi.
- **Out of Scope**:
  - Autentikasi menggunakan pasangan username dan kata sandi lokal.
  - Penelusuran, pengunduhan, dan ekstraksi teks berkas Google Drive (dicakup pada `UC-02`).
  - Pembuatan indeks vektor dokumen (dicakup pada `UC-03`) serta manajemen peran multi-institusi.

---

## 5. ICONIX Requirements Review & Artifact Verification (Specification Gate)

### Generated Requirements Analysis Artifacts (`./iconix/`)

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **GUI Storyboard** | [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md) | Markdown + Mermaid alur navigasi layar (`SCR-01` s.d. `SCR-04`) | [x] |
| **Initial Domain Model** | [`./iconix/domain-model.mmd`](./iconix/domain-model.mmd) | Mermaid `classDiagram` — hanya nama kelas domain + `o--` (**tanpa atribut, tanpa method, tanpa multiplisitas**) | [x] |
| **Use Case Diagram** | [`./iconix/use-case.puml`](./iconix/use-case.puml) | PlantUML `@startuml` monokrom — Aktor `PENELITI`, `rectangle` + `package`, relasi `<<extend>>` | [x] |
| **Use Case Scenarios** | [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md) | Kalimat aktif *Basic Course* & *Alternate Courses* merujuk nama layar dan objek domain | [x] |

### Specification Gate Checklist

| Review Criterion | Status | Verification Notes |
| --- | :---: | --- |
| **1. Initial Domain Model Purity** | PASS | `./iconix/domain-model.mmd` murni memuat `ResearcherAccount`, `UserSession`, dan `OAuthCredential` dengan agregasi `has-a` tanpa atribut maupun operasi. |
| **2. Disintermangled Use Cases & FRs** | PASS | `FR-001`..`FR-008` dan `NFR-001`..`NFR-004` berada di `spec.md`, terpisah bersih dari narasi skenario aktif di `./iconix/use-case-scenarios.md`. |
| **3. Grounded Screen & Noun Vocabulary** | PASS | Seluruh skenario `UC-01.1` dan `UC-01.2` merujuk konsisten ke `SCR-01`..`SCR-04` serta entitas domain awal, mencakup jalur utama dan alternatif `A1`..`A4`. |
| **4. Verifiable Acceptance Criteria** | PASS | Seluruh kebutuhan fungsional memiliki skenario penerimaan *Given/When/Then* yang dapat diuji. |
| **5. Constitution Compliance** | PASS | Spesifikasi mematuhi seluruh Core Principles dan Development Constraints pada `.specify/memory/constitution.md`. |

*SPECIFICATION GATE STATUS*: **[APPROVED TO PROCEED TO PRELIMINARY DESIGN]**

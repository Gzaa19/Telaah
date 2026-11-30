# Technical Implementation Plan: UC-02 Google Drive Connection and Document Import

**Branch**: `002-drive-document-import` | **Date**: 2026-09-19 | **Spec**: [`./spec.md`](./spec.md)
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Convergence**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. System Architecture & Technical Context

- **Frontend Layer**: Next.js App Router (TypeScript), Tailwind CSS, shadcn/ui, `@phosphor-icons/react`, dijalankan dengan **Bun**.
- **Backend Layer**: FastAPI (Python 3.12), Pydantic v2, SQLModel / SQLAlchemy ORM; integrasi Google Drive v3 (`google-api-python-client`, `google-auth`); ekstraksi teks PDF (`pdfplumber`) dan DOCX (`python-docx`).
- **Persistence & Background Queue**: PostgreSQL (`psycopg2-binary` & `asyncpg`) dan Redis + `arq` untuk antrean asinkron pengunduhan serta ekstraksi dokumen.
- **Architectural Mapping**: **Boundary** (Next.js Views `SCR-01`..`SCR-04`, `DriveRouter`, `DocumentRouter`, `GoogleDriveGateway`) $\rightarrow$ **Control** (`DriveTokenService`, `DriveService`, `DocumentService`, `DocumentRepository`, `ImportDocumentTask`, `TextExtractor`) $\rightarrow$ **Entity** (`Document`, `ExtractedText`, `ExtractedPage`, `OAuthCredential`).
- **Technical Research Reference**: Rincian pemilihan pustaka ekstraksi PDF/DOCX dan antrean kerja didokumentasikan pada [`./research.md`](./research.md).

---

## 2. Analysis & Preliminary Design (`./iconix/` Verification)

### 2.1 Generated Preliminary Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Robustness Diagram** | [`./iconix/robustness.puml`](./iconix/robustness.puml) | PlantUML `@startuml` monokrom — ikon asli `actor`, `boundary`, `control`, `entity`, `usecase` (`<<include>> UC-03`) + `note` skenario di kiri | [x] |
| **Updated Domain Model** | [`./iconix/updated-domain-model.mmd`](./iconix/updated-domain-model.mmd) | Mermaid `classDiagram` — menyempurnakan `domain-model.mmd` dengan `OAuthCredential` serta atribut metadata, status impor, dan halaman teks (**tanpa method**) | [x] |

### 2.2 Boundary–Control–Entity (BCE) & Object Discovery Summary

| BCE Stereotype | Element Name | Role in Preliminary Design |
| --- | --- | --- |
| **Boundary** | `SCR-02: Drive File Browser`, `SCR-03: Konfirmasi Import Modal`, `SCR-04: Progress Import View`, `Google Drive API Gateway` | Antarmuka penelusuran/konfirmasi/progres peneliti dan batas komunikasi *read-only* ke Google Drive API |
| **Control** | `Validate & Refresh Drive Token`, `Fetch & Search Drive Files`, `Check Duplicate by Drive ID`, `Enqueue Import & Retry Job`, `Download File Stream`, `Extract PDF / DOCX Text`, `Save Extraction & Mark Extracted`, `Query Document Import Status`, `Handle Import or Extraction Failure` | Orkestrasi penyegaran token, penelusuran berkas, deduplikasi, unduhan teralir (*stream*), ekstraksi teks per halaman, pemicuan `UC-03`, dan penanganan galat |
| **Entity** | `Document`, `ExtractedText`, `ExtractedPage`, `OAuthCredential` | Entitas domain dengan atribut lengkap (`google_drive_id`, `drive_md5_checksum`, `import_status`, `failure_reason`, `page_number`) |

---

## 3. Preliminary Design Review (PDR) Checkpoint Gate

| PDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Use Case Highlighter Check** | PASS | Seluruh langkah *Basic Course* `UC-02a`, `UC-02`, dan `UC-02b` di `./iconix/use-case-scenarios.md` terpetakan 1-ke-1 pada `./iconix/robustness.puml`, termasuk relasi `<<include>> UC-03`. |
| **2. Alternate Courses Modeled** | PASS | Cabang token kedaluwarsa (`A1`), duplikasi dokumen (`A3`), kegagalan unduhan/berkas hilang (`A4`/`A6`), dan PDF pindaian/rusak (`A5`) dimodelkan eksplisit melalui controller ke layar pemulihan. |
| **3. Strict BCE Connection Rules** | PASS | Mematuhi keempat aturan koneksi BCE Rosenberg; tidak terdapat koneksi langsung *Boundary-ke-Entity* maupun *Boundary-ke-Boundary*. |
| **4. Updated Domain Model Completeness** | PASS | Seluruh entitas dan atribut pada `./iconix/updated-domain-model.mmd` mencerminkan kebutuhan data layar dan ekstraksi tanpa menyertakan method. |
| **5. Constitution Compliance** | PASS | Rancangan awal mematuhi `.specify/memory/constitution.md` (batas cakupan jelas tanpa mencampur logika `UC-03`, keamanan token, dan akses Drive *read-only*). |

*PDR GATE STATUS*: **[APPROVED TO PROCEED TO DETAILED DESIGN]**

---

## 4. Detailed Design (`./iconix/` Verification)

### 4.1 Generated Detailed Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Sequence Diagram** | [`./iconix/sequence.puml`](./iconix/sequence.puml) | PlantUML `@startuml` — *lifeline* BCE asli, `note left` skenario, alur sinkron `UC-02a` dan alur worker asinkron `UC-02` / `UC-02b` beserta cabang `alt`/`opt` | [x] |
| **Class Diagram** | [`./iconix/class-diagram.mmd`](./iconix/class-diagram.mmd) | Mermaid `classDiagram` — atribut bertipe, **operasi/method bertipe parameter & kembalian**, serta **multiplisitas** (`1`, `0..1`, `1..*`) | [x] |

### 4.2 Behavior Allocation Summary (Control Verbs $\rightarrow$ Class Operations)

| Robustness Control (`robustness.puml`) | Target Class (`class-diagram.mmd`) | Allocated Method Signature (`sequence.puml`) |
| --- | --- | --- |
| `Validate & Refresh Drive Token` | `DriveTokenService` | `get_valid_access_token(researcher_id: UUID) -> str` & `refresh_token(oauth_cred)` |
| `Fetch & Search Drive Files` | `DriveService` | `list_files(access_token, folder_id, query, page_token) -> DriveFileListResponse` |
| `Check Duplicate by Drive ID` | `DocumentService` / `DocumentRepository` | `check_duplicate(drive_file_id, researcher_id) -> Document | None` |
| `Enqueue Import & Retry Job` | `DocumentService` | `enqueue_import(...) -> Document` & `retry_import(document_id, researcher_id) -> Document` |
| `Download File Stream` | `DriveService` / `ImportDocumentTask` | `download_file(access_token, file_id) -> SpooledTemporaryFile` |
| `Extract PDF / DOCX Text` | `TextExtractor` | `extract_text(file_bytes, file_type) -> ExtractionResult` |
| `Save Extraction & Mark Extracted` | `DocumentRepository` / `ImportDocumentTask` | `save_extraction(document_id, full_text, pages)` & `trigger_indexing(ctx, document_id)` |
| `Query Document Import Status` | `DocumentService` | `get_status(document_id, researcher_id) -> DocumentStatusResponse` |

---

## 5. Critical Design Review (CDR) Checkpoint Gate

| CDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Sequence-to-Scenario Continuity** | PASS | `./iconix/sequence.puml` memodelkan alur penelusuran Drive, deteksi duplikasi, ekstraksi asinkron, pemicuan `UC-03`, dan *retry* secara utuh. |
| **2. Responsibility-Driven Method Allocation** | PASS | Seluruh pesan pada `./iconix/sequence.puml` terpetakan 1-ke-1 ke operasi bertipe pada `./iconix/class-diagram.mmd`. |
| **3. PDR Consistency** | PASS | Seluruh elemen BCE, atribut entitas, dan relasi pada `./iconix/class-diagram.mmd` selaras penuh dengan artefak PDR. |
| **4. Verification & Test Readiness** | PASS | `DriveTokenService`, `DriveService`, `TextExtractor`, `DocumentService`, dan `ImportDocumentTask` dapat diuji terisolasi maupun terintegrasi. |
| **5. Constitution Compliance** | PASS | Rancangan terperinci mematuhi `.specify/memory/constitution.md` Core Principles dan Development Constraints. |

*CDR GATE STATUS*: **[APPROVED TO FINALIZE IMPLEMENTATION PLAN]**

---

## 6. Final Implementation Plan (`Finalisasi plan.md`)

### 6.1 Concrete Source Tree & Module Mapping

- **Boundary Layer**:
  - `backend/src/drive/router.py` (`GET /api/drive/files`, `GET /api/drive/files/{file_id}`)
  - `backend/src/documents/router.py` (`POST /api/documents/import`, `GET /api/documents/{id}/status`, `POST /api/documents/{id}/retry`)
  - `frontend/src/app/library/page.tsx` (`SCR-01`), `frontend/src/app/library/drive-browser/page.tsx` (`SCR-02`), `frontend/src/components/features/drive/{DriveBrowser.tsx,DriveFileRow.tsx,ImportConfirmModal.tsx,ImportProgress.tsx,DriveFileIcon.tsx}`
- **Control Layer**:
  - `backend/src/drive/{drive_service.py,token_service.py}`
  - `backend/src/documents/{service.py,repository.py,extractor.py}`
  - `backend/src/workers/{import_task.py,worker.py}`
- **Entity Layer**:
  - `backend/src/documents/{models.py,schemas.py}` & `backend/src/drive/schemas.py`
  - `backend/alembic/versions/002_document_import_schema.py`

### 6.2 Data Persistence, Contracts & Supporting Plan Artifacts

- **Database Schema & Migrations**: [`./data-model.md`](./data-model.md) — tabel `documents`, `extracted_texts`, dan `extracted_pages` beserta indeks `google_drive_id`, `researcher_id`, dan `import_status`.
- **Interface Contracts**: [`./contracts/api.md`](./contracts/api.md) — kontrak endpoint penelusuran Google Drive dan impor dokumen.
- **Validation & Quickstart Guide**: [`./quickstart.md`](./quickstart.md) — 7 skenario verifikasi end-to-end.

### 6.3 Testing & Verification Plan

- **Unit Tests**: `test_drive_token_service.py`, `test_drive_service.py`, `test_text_extractor.py` (PDF digital, PDF pindaian, PDF terenkripsi, DOCX), dan `test_document_service.py`.
- **Integration & Worker Tests**: `test_drive_router.py`, `test_document_router.py`, `test_import_worker.py`, dan `test_document_retry.py`.

### 6.4 Version Control & Git Milestone Plan

| Milestone | Scope / Layer | Suggested Commit Message | Verification Gate |
| --- | --- | --- | --- |
| **Phase 1: Setup** | DB schema + ARQ infra | `feat(core): add document import schema migrations and ARQ worker setup` | Migration up/down passes |
| **Phase 2: Drive API** | `DriveService` + token refresh | `feat(drive): implement Drive file listing, search, and token refresh service` | Unit & router tests pass |
| **Phase 3: Browser UI** | `SCR-02` frontend | `feat(UC-02a): implement Drive file browser with folder navigation and search` | PDF/DOCX selection verified |
| **Phase 4: Import Pipeline** | `POST /import` + ARQ task + `UC-03` trigger | `feat(UC-02): implement document import endpoint and ARQ extraction worker` | Extraction & `UC-03` dispatch green |
| **Phase 5: Retry & Release** | `SCR-03`/`SCR-04` + `UC-02b` + docs | `chore(release): complete UC-02 Drive import verification and documentation` | Full test suite & quickstart green |

# Technical Implementation Plan: UC-03 Document Indexing and Local Embedding

**Branch**: `003-document-indexing-embedding` | **Date**: 2026-09-22 | **Spec**: [`./spec.md`](./spec.md)
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Convergence**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. System Architecture & Technical Context

- **Frontend Layer**: Next.js App Router, TypeScript, Tailwind CSS v4 (*Academic Editorial Canvas*: `Newsreader`, `Inter`, `JetBrains Mono`, `@phosphor-icons/react`), dijalankan dengan **Bun**.
- **Backend & Async Execution**: FastAPI (Python 3.12), Pydantic v2, SQLModel + SQLAlchemy (`AsyncSession`), `FastAPI BackgroundTasks` + `asyncio.to_thread()` untuk eksekusi inferensi CPU tanpa memblokir *event loop* (tanpa kebergantungan infrastruktur tambahan untuk lingkup studi).
- **Embedding & Text Splitting**: Model lokal `intfloat/multilingual-e5-base` (dimensi `768`, singleton in-memory) via `sentence-transformers` / `HuggingFaceEmbeddings` dan `RecursiveCharacterTextSplitter`.
- **Persistence & Vector Store**: PostgreSQL 16 + ekstensi `pgvector` dengan indeks HNSW (`vector_cosine_ops`).
- **Architectural Mapping**: **Boundary** (`SCR-05`..`SCR-07` & `IndexingRouter`) $\rightarrow$ **Control** (`DocumentIndexingService`, `IndexingRepository`, `ChunkMetadataRepository`, `TextCleaningService`, `ChunkingService`, `LocalEmbeddingProvider`, `ChecksumService`, `IndexingPipelineWorker`) $\rightarrow$ **Entity** (`DocumentIndexVersion`, `DocumentChunk`, `IndexingJob`, `Document`, `ExtractedText`).
- **Technical Research Reference**: Analisis keputusan arsitektur didokumentasikan pada [`./research.md`](./research.md).

---

## 2. Analysis & Preliminary Design (`./iconix/` Verification)

### 2.1 Generated Preliminary Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Robustness Diagram** | [`./iconix/robustness.puml`](./iconix/robustness.puml) | PlantUML `@startuml` — ikon asli `actor`, `boundary`, `control`, `entity` + `note` skenario `UC-03`, `UC-03a`, `UC-03b`, `UC-03c` di kiri | [x] |
| **Updated Domain Model** | [`./iconix/updated-domain-model.mmd`](./iconix/updated-domain-model.mmd) | Mermaid `classDiagram` — memperhalus `IndexingRecord` menjadi `DocumentIndexVersion` + `IndexingJob` beserta atribut lengkap (**tanpa method**) | [x] |

### 2.2 Boundary–Control–Entity (BCE) & Object Discovery Summary

| BCE Stereotype | Element Name | Role in Preliminary Design |
| --- | --- | --- |
| **Boundary** | `Indexing Trigger API`, `SCR-05: Library View`, `SCR-06: Indexing Detail Modal`, `SCR-07: Re-index Confirm Modal` | Penerima event `UC-02` serta antarmuka pemantauan status, uji kemiripan, *retry*, dan konfirmasi re-index |
| **Control** | `Validate Document Access & Status` (`C1`), `Check Duplicate Fingerprint` (`C2`), `Create Job & Spawn Pipeline` (`C3`), `Load & Clean Extracted Text` (`C4`), `Chunk Text & Preserve Metadata` (`C5`), `Generate Local Embeddings` (`C6`), `Validate Embedding Dimensions` (`C7`), `Store Chunks Transactional` (`C8`), `Finalize & Mark Indexed` (`C9`), `Handle Failure & Safe Error` (`C10`), `Archive Previous Index Version` (`C11`), `Execute Similarity Search` (`C12`), `Query Job Status & Summary` (`C13`) | Rangkaian fungsi logis pembersihan, pemotongan, pembuatan vektor lokal, penyimpanan transaksional, pengarsipan versi, dan pencarian kosinus |
| **Entity** | `DocumentIndexVersion`, `DocumentChunk`, `IndexingJob`, `EmbeddingModelMetadata`, `ChunkingConfiguration`, `Document`, `ExtractedText` | Objek domain yang ditemukan & diperkaya atributnya selama analisis ketangguhan (`index_fingerprint`, `is_active`, `heartbeat_at`, `embedding VECTOR(768)`) |

---

## 3. Preliminary Design Review (PDR) Checkpoint Gate

| PDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Use Case Highlighter Check** | PASS | Seluruh langkah *Basic Course* `UC-03`, `UC-03a`, `UC-03b`, dan `UC-03c` pada `./iconix/use-case-scenarios.md` terpetakan 1-ke-1 pada `./iconix/robustness.puml`. |
| **2. Alternate Courses Modeled** | PASS | Cabang akses/status tidak sah (`A1`), teks kosong (`A2`), kegagalan model/batch (`A3`), ketidakcocokan dimensi (`A4`), duplikasi fingerprint (`A5`), dan pengarsipan re-index (`UC-03c`) tertangani eksplisit. |
| **3. Strict BCE Connection Rules** | PASS | Mematuhi keempat aturan koneksi BCE Rosenberg; nol koneksi langsung *Boundary-ke-Entity* maupun *Boundary-ke-Boundary*. |
| **4. Updated Domain Model Completeness** | PASS | Pemisahan `DocumentIndexVersion` dan `IndexingJob` beserta seluruh atribut telemetri/vektor tercatat di `./iconix/updated-domain-model.mmd` tanpa method prematur. |
| **5. Constitution Compliance** | PASS | Rancangan awal mematuhi `.specify/memory/constitution.md` (kesederhanaan arsitektur tanpa infrastruktur berlebih, isolasi data peneliti, dan tanpa API embedding eksternal). |

*PDR GATE STATUS*: **[APPROVED TO PROCEED TO DETAILED DESIGN]**

---

## 4. Detailed Design (`./iconix/` Verification)

### 4.1 Generated Detailed Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Sequence Diagram** | [`./iconix/sequence.puml`](./iconix/sequence.puml) | PlantUML `@startuml` — *lifeline* BCE asli, `note left` skenario, pipeline pengindeksan asinkron, pemantauan & pencarian kemiripan (`UC-03a`), *retry* (`UC-03b`), dan pengarsipan re-index (`UC-03c`) | [x] |
| **Class Diagram** | [`./iconix/class-diagram.mmd`](./iconix/class-diagram.mmd) | Mermaid `classDiagram` — atribut bertipe, **method lengkap beserta tipe parameter & kembalian**, serta **multiplisitas** (`1`, `0..*`) | [x] |

### 4.2 Behavior Allocation Summary (Control Verbs $\rightarrow$ Class Operations)

| Robustness Control (`robustness.puml`) | Target Class (`class-diagram.mmd`) | Allocated Method Signature (`sequence.puml`) |
| --- | --- | --- |
| `Validate Document Access & Status` (`C1`) | `DocumentIndexingService` / `IndexingRepository` | `validate_document_access(doc_id, researcher_id) -> Document` |
| `Check Duplicate Fingerprint` (`C2`) | `ChecksumService` / `DocumentIndexingService` | `compute_index_fingerprint(...)` & `check_duplicate_fingerprint(doc_id, fingerprint) -> bool` |
| `Create Job & Spawn Pipeline` (`C3`) | `DocumentIndexingService` / `IndexingPipelineWorker` | `create_and_enqueue_job(doc_id, researcher_id)` & `run_indexing_pipeline(job_id)` |
| `Load & Clean Extracted Text` (`C4`) | `TextCleaningService` | `clean(raw_text: str) -> str` |
| `Chunk Text & Preserve Metadata` (`C5`) | `ChunkingService` | `chunk_with_metadata(text, pages) -> List[ChunkWithMeta]` |
| `Generate & Validate Local Embeddings` (`C6`/`C7`) | `LocalEmbeddingProvider` | `embed_batch(texts, batch_size) -> List[Vector]` & `validate_dimensions(vectors, 768)` |
| `Store Chunks & Finalize` (`C8`/`C9`) | `IndexingRepository` / `DocumentIndexingService` | `save_chunks_transactional(...)` & `finalize_and_notify(index_version_id)` |
| `Archive Version & Re-index` (`C11`) | `DocumentIndexingService` / `IndexingRepository` | `request_reindex(doc_id, researcher_id)` & `archive_index_version(version_id)` |
| `Execute Similarity Search` (`C12`) | `DocumentIndexingService` / `ChunkMetadataRepository` | `similarity_search(query, doc_id, researcher_id, top_k) -> List[SearchResult]` |

---

## 5. Critical Design Review (CDR) Checkpoint Gate

| CDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Sequence-to-Scenario Continuity** | PASS | `./iconix/sequence.puml` memodelkan urutan pesan pipeline utama, kegagalan non-parsial, pencarian kosinus, serta pengarsipan versi secara utuh. |
| **2. Responsibility-Driven Method Allocation** | PASS | Seluruh pesan di `./iconix/sequence.puml` terpetakan 1-ke-1 ke operasi bertipe di `./iconix/class-diagram.mmd`. |
| **3. PDR Consistency** | PASS | Seluruh pengendali `C1`..`C13` dan entitas hasil PDR terwakili secara konsisten pada diagram kelas dan urutan. |
| **4. Verification & Test Readiness** | PASS | Penyedia embedding lokal dapat diuji/di-mock, transaksi basis data dan `BackgroundTasks` dapat diuji terisolasi maupun end-to-end. |
| **5. Constitution Compliance** | PASS | Rancangan terperinci mematuhi `.specify/memory/constitution.md` Core Principles dan Development Constraints. |

*CDR GATE STATUS*: **[APPROVED TO FINALIZE IMPLEMENTATION PLAN]**

---

## 6. Final Implementation Plan (`Finalisasi plan.md`)

### 6.1 Concrete Source Tree & Module Mapping

- **Boundary Layer**:
  - `backend/src/indexing/router.py` — `POST /api/indexing/documents/{document_id}`, `GET /api/indexing/jobs/{job_id}`, `GET /api/documents/{document_id}/index-status`, `POST /api/documents/{document_id}/reindex`, `GET /api/documents/{document_id}/index-summary`, `GET /api/search/similarity`
  - `frontend/src/app/library/page.tsx` (`SCR-05`), `frontend/src/components/features/indexing/{IndexingStatusBadge.tsx,IndexingDetailModal.tsx,ReindexConfirmModal.tsx,SimilaritySearchTest.tsx}`
- **Control Layer**:
  - `backend/src/indexing/{service.py,repository.py,worker.py,embedding.py,chunker.py,cleaner.py,fingerprint.py,exceptions.py}`
- **Entity Layer**:
  - `backend/src/indexing/{models.py,schemas.py}` & `backend/alembic/versions/003_indexing_schema.py`

### 6.2 Data Persistence, Contracts & Supporting Plan Artifacts

- **Database Schema & Migrations**: [`./data-model.md`](./data-model.md) — tabel `document_index_versions`, `document_chunks` (HNSW `vector_cosine_ops` 768 dimensi), dan `indexing_jobs` beserta partial unique index `is_active = TRUE`.
- **Interface Contracts**: [`./contracts/api.md`](./contracts/api.md) — kontrak 6 endpoint REST pengindeksan dan pencarian kemiripan.
- **Validation & Quickstart Guide**: [`./quickstart.md`](./quickstart.md) — 9 skenario validasi fungsional dan isolasi peneliti.

### 6.3 Testing & Observability Plan

- **Unit & Integration Suites**: `test_text_cleaner.py`, `test_chunking_service.py`, `test_embedding_provider.py` (termasuk verifikasi nol pemanggilan API eksternal), `test_indexing_fingerprint.py`, `test_indexing_router.py`, `test_indexing_status.py`, `test_indexing_retry.py`, `test_indexing_reindex.py`, dan `test_similarity_search.py`.
- **Safe Logging**: Mencatat transisi tahapan (`job_id`, `doc_id`, `stage`, `duration_ms`) tanpa mengekspos isi dokumen, token peneliti, maupun *stack trace* internal ke antarmuka pengguna.

### 6.4 Version Control & Git Milestone Plan

| Milestone | Scope / Layer | Suggested Commit Message | Verification Gate |
| --- | --- | --- | --- |
| **M1: Foundation** | Migrations & SQLModel entities | `feat(core): setup UC-03 DB schema — document_index_versions, document_chunks, indexing_jobs` | Migration up/down green |
| **M2: Core Pipeline** | Cleaner, chunker, local embedder, worker | `feat(UC-03): implement text cleaning, chunking, local embedding, and background pipeline` | Unit & pipeline tests green |
| **M3: Retry & Re-index** | Retry, stale detector, archive version | `feat(UC-03b/c): implement retry, re-index, and archived version management` | Retry & archive tests green |
| **M4: Search & UI** | Similarity search + `SCR-05`..`SCR-07` | `feat(UC-03): complete similarity search verification and indexing status UI` | Full test suite & quickstart green |

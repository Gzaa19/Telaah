# Technical Implementation Plan: UC-04 Template-Based Paper Outline Generation

**Branch**: `004-paper-outline-generation` | **Date**: 2026-09-29 | **Spec**: [`./spec.md`](./spec.md)
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Convergence**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. System Architecture & Technical Context

- **Frontend Layer**: Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui, `@phosphor-icons/react` (*Academic Editorial Canvas* pada `SCR-01`..`SCR-05`), dijalankan dengan **Bun**.
- **Backend Layer**: FastAPI (Python 3.12), Pydantic v2, SQLModel / SQLAlchemy ORM, worker latar belakang asinkron (`FastAPI BackgroundTasks`).
- **Template Parsing & Retrieval**: `python-docx` (`template.docx`), `PyYAML` (`outline-sections.yaml`), dan `re` (`template.tex`) pada `backend/src/templates/icicos/`; pengambilan chunk terarah memanfaatkan tabel `document_chunks` (`pgvector` cosine similarity) dari `UC-03` tanpa membuat vector store baru.
- **LLM Synthesis**: Google Gemini (`gemini-2.0-flash`, JSON terstruktur) dengan batasan skema seksi templat dan aturan `[NEEDS INPUT]`.
- **Architectural Mapping**: **Boundary** (`SCR-01`..`SCR-05`, `OutlineRouter`, `LLM Provider Gateway`) $\rightarrow$ **Control** (`OutlineService`, `TemplateParser`, `ChunkRetriever`, `LLMSynthesizer`, `OutlineRepository`) $\rightarrow$ **Entity** (`PaperOutline`, `OutlineSection`, `SectionField`, `SourceReference`, serta baca-saja `DocumentIndexVersion` & `DocumentChunk`).
- **Technical Research Reference**: Keputusan teknis dirinci pada [`./research.md`](./research.md).

---

## 2. Analysis & Preliminary Design (`./iconix/` Verification)

### 2.1 Generated Preliminary Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Robustness Diagram** | [`./iconix/robustness.puml`](./iconix/robustness.puml) | PlantUML `@startuml` — ikon asli `actor`, `boundary`, `control`, `entity` + `note` skenario `UC-04.1`..`UC-04.5` di sisi kiri | [x] |
| **Updated Domain Model** | [`./iconix/updated-domain-model.mmd`](./iconix/updated-domain-model.mmd) | Mermaid `classDiagram` — menyempurnakan `domain-model.mmd` dengan atribut versi, bahasa, status seksi/field, dan rujukan chunk (**tanpa method**) | [x] |

### 2.2 Boundary–Control–Entity (BCE) & Object Discovery Summary

| BCE Stereotype | Element Name | Role in Preliminary Design |
| --- | --- | --- |
| **Boundary** | `SCR-01`..`SCR-05` (`Setup`, `Progress`, `Editorial Canvas`, `Version History`, `Template Diagnostic`), `LLM Provider Gateway` | Layar interaksi peneliti serta batas komunikasi ke penyedia LLM eksternal |
| **Control** | `Validate Access, Indexed Status, & Concurrent Guard`, `Parse & Diagnose Template Files`, `Retrieve Targeted Chunks per Section Field`, `Synthesize Section Fields via LLM`, `Validate Structure & Retry`, `Persist Outline, Sections, Fields & Provenance`, `Load Section & Source Provenance`, `Save Manual Edit & Mark Edited`, `Fork Outline Version & Preserve Edited Sections`, `Check NEEDS INPUT & Lock Approved Outline`, `Fork New Draft on Post-Approval Edit`, `Load Version History`, `Handle Generation or Template Failure` | Orkestrasi validasi input, pembacaan templat, retrieval terarah, sintesis anti-halusinasi, proteksi editan manual, dan penguncian versi `Approved` |
| **Entity** | `PaperOutline`, `OutlineSection`, `SectionField`, `SourceReference`, `PaperTemplate`, `OutlineDefinition`, `TemplateSectionRule`, `DocumentIndexVersion`, `DocumentChunk` | Objek domain dengan atribut lengkap (`version_number`, `language_choice`, `generation_status`, `approval_status`, `is_needs_input`, `is_edited`, `chunk_id`, `page_number`) |

---

## 3. Preliminary Design Review (PDR) Checkpoint Gate

| PDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Use Case Highlighter Check** | PASS | Seluruh alur utama `UC-04.1` s.d. `UC-04.5` di `./iconix/use-case-scenarios.md` terpetakan 1-ke-1 pada `./iconix/robustness.puml`. |
| **2. Alternate Courses Modeled** | PASS | Cabang `A1`..`A8` pada `UC-04.1` (termasuk diagnostik templat `UC-04.5` ke `SCR-05` dan *retry* skema) serta `A1` pada `UC-04.4` (fork pasca-persetujuan) tertangani eksplisit melalui controller. |
| **3. Strict BCE Connection Rules** | PASS | Mematuhi keempat aturan koneksi BCE Rosenberg; **nol** koneksi langsung *Boundary-ke-Entity* maupun *Boundary-ke-Boundary*. |
| **4. Updated Domain Model Completeness** | PASS | Seluruh entitas baru (`PaperOutline`, `OutlineSection`, `SectionField`, `SourceReference`) beserta enum dan atributnya tercatat di `./iconix/updated-domain-model.mmd` tanpa method. |
| **5. Constitution Compliance** | PASS | Rancangan awal mematuhi `.specify/memory/constitution.md` (penggunaan ulang indeks `UC-03` tanpa over-engineering, grounding sumber `[NEEDS INPUT]`, dan persetujuan manusia). |

*PDR GATE STATUS*: **[APPROVED TO PROCEED TO DETAILED DESIGN]**

---

## 4. Detailed Design (`./iconix/` Verification)

### 4.1 Generated Detailed Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Sequence Diagram** | [`./iconix/sequence.puml`](./iconix/sequence.puml) | PlantUML `@startuml` — *lifeline* BCE asli, `note left` skenario, cabang `alt`/`opt` untuk diagnostik templat, validasi skema, proteksi `Edited`, dan imutabilitas `Approved` | [x] |
| **Class Diagram** | [`./iconix/class-diagram.mmd`](./iconix/class-diagram.mmd) | Mermaid `classDiagram` — atribut bertipe, **method lengkap beserta tipe parameter & kembalian**, serta **multiplisitas** (`1`, `0..*`, `1..*`) | [x] |

### 4.2 Behavior Allocation Summary (Control Verbs $\rightarrow$ Class Operations)

| Robustness Control (`robustness.puml`) | Target Class (`class-diagram.mmd`) | Allocated Method Signature (`sequence.puml`) |
| --- | --- | --- |
| `Validate Access, Indexed Status, & Concurrent Guard` | `OutlineService` | `validate_generate_request(researcher_id, doc_id)` & `assert_no_active_generation(doc_id)` |
| `Parse & Diagnose Template Files` | `TemplateParser` | `parse_template(template_id: str) -> OutlineDefinition` |
| `Retrieve Targeted Chunks per Section Field` | `ChunkRetriever` | `retrieve_for_field(field_key, section_type, index_version_id, top_k) -> List[ChunkContext]` |
| `Synthesize Section Fields via LLM` | `LLMSynthesizer` | `synthesize_field(field_rule, chunks, language) -> FieldResult` |
| `Validate Structure & Persist Outline` | `OutlineService` / `OutlineRepository` | `validate_outline_structure(draft, definition)` & `create_outline_with_sections(...)` |
| `Save Manual Edit & Mark Edited` | `OutlineService` / `OutlineRepository` | `update_field_content(outline_id, field_id, content, researcher_id) -> SectionFieldResponse` |
| `Fork Outline Version & Preserve Edited` | `OutlineService` / `OutlineRepository` | `fork_outline_version(outline_id, reset_all)` & `clone_edited_sections(source_id, target_id)` |
| `Check NEEDS INPUT, Approve & Post-Approval Fork` | `OutlineService` / `OutlineRepository` | `check_needs_input(outline_id)`, `approve_outline(outline_id, researcher_id)`, & `fork_on_edit_attempt(outline_id, researcher_id)` |

---

## 5. Critical Design Review (CDR) Checkpoint Gate

| CDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Sequence-to-Scenario Continuity** | PASS | `./iconix/sequence.puml` memodelkan urutan pesan generasi, diagnostik templat, penyuntingan, regenerasi ber-versi, dan penguncian persetujuan secara kontinu. |
| **2. Responsibility-Driven Method Allocation** | PASS | Setiap pesan di `./iconix/sequence.puml` terpetakan 1-ke-1 ke operasi bertipe di `./iconix/class-diagram.mmd`. |
| **3. PDR Consistency** | PASS | Seluruh pengendali, entitas, dan atribut pada `./iconix/class-diagram.mmd` konsisten penuh dengan artefak yang disetujui pada PDR. |
| **4. Verification & Test Readiness** | PASS | `TemplateParser`, `ChunkRetriever`, `LLMSynthesizer`, `OutlineService`, dan `OutlineRouter` dapat diuji secara unit maupun integrasi. |
| **5. Constitution Compliance** | PASS | Rancangan terperinci mematuhi `.specify/memory/constitution.md` Core Principles dan Development Constraints. |

*CDR GATE STATUS*: **[APPROVED TO FINALIZE IMPLEMENTATION PLAN]**

---

## 6. Final Implementation Plan (`Finalisasi plan.md`)

### 6.1 Concrete Source Tree & Module Mapping

- **Static Template Assets**:
  - `backend/src/templates/icicos/{template.docx,template.tex,outline-sections.yaml}`
- **Boundary Layer**:
  - `backend/src/outlines/router.py` — `POST /api/outlines/generate`, `GET /api/outlines/{id}/status`, `GET /api/outlines/{id}`, `PATCH /api/outlines/{id}/fields/{field_id}`, `POST /api/outlines/{id}/regenerate`, `POST /api/outlines/{id}/sections/{section_id}/regenerate`, `POST /api/outlines/{id}/approve`, `GET /api/outlines/document/{doc_id}/versions`
  - `frontend/src/app/workspace/outline/page.tsx` (`SCR-01`), `frontend/src/app/workspace/outline/[outlineId]/page.tsx` (`SCR-03`), `frontend/src/components/features/outline/{TemplateSelectionCard.tsx,GenerationProgressModal.tsx,OutlineEditorCanvas.tsx,SectionTreeNav.tsx,SectionFieldEditor.tsx,ProvenanceDrawer.tsx,VersionHistoryDrawer.tsx,TemplateDiagnosticModal.tsx}`
- **Control Layer**:
  - `backend/src/outlines/{service.py,repository.py,template_parser.py,retriever.py,llm_synthesizer.py,worker.py}`
- **Entity Layer**:
  - `backend/src/outlines/{models.py,schemas.py}` & `backend/alembic/versions/004_paper_outlines_schema.py`

### 6.2 Data Persistence, Contracts & Supporting Plan Artifacts

- **Database Schema & Migrations**: [`./data-model.md`](./data-model.md) — 4 enum (`OutlineLanguageEnum`, `GenerationStatusEnum`, `ApprovalStatusEnum`, `SectionStatusEnum`) dan 4 tabel (`paper_outlines`, `outline_sections`, `section_fields`, `source_references`).
- **Interface Contracts**: [`./contracts/outline-api.md`](./contracts/outline-api.md) — spesifikasi 8 endpoint REST pengelolaan kerangka artikel.
- **Validation & Quickstart Guide**: [`./quickstart.md`](./quickstart.md) — 5 skenario verifikasi end-to-end.

### 6.3 Testing & Verification Plan

- **Unit & Integration Suites**: `test_template_parser.py`, `test_retriever.py`, `test_llm_synthesizer.py`, `test_service.py`, `test_router.py`, `test_section_editing.py`, `test_regeneration.py`, `test_approval.py`, `test_diagnostics.py`, dan `test_tenant_isolation.py`.

### 6.4 Version Control & Git Milestone Plan

| Milestone | Scope / Layer | Suggested Commit Message | Verification Gate |
| --- | --- | --- | --- |
| **M1: Template & DB Models** | `templates/icicos/` + SQLModel + Alembic | `feat(outline): scaffold icicos template assets and paper_outlines schema` | YAML/DOCX parse & migration green |
| **M2: Generation Pipeline** | Parser, Retriever, Synthesizer, Worker, Router | `feat(UC-04.1): implement template-driven outline generation and validation` | Generation & provenance tests green |
| **M3: Editorial & Regen** | `SCR-01`..`SCR-03`, field editing, version fork | `feat(UC-04.2/3): implement editorial canvas, edit preservation, and regeneration` | Edit & regen tests green |
| **M4: Approval & Diagnostics** | `UC-04.4`/`UC-04.5`, `SCR-04`/`SCR-05`, release | `chore(release): finalize UC-04 approval gate, diagnostics, and verification` | Full test suite & quickstart green |

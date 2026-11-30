# Technical Implementation Plan: Google OAuth Login & Drive Access Authorization

**Branch**: `001-google-oauth-login` | **Date**: 2026-09-16 | **Spec**: [`./spec.md`](./spec.md)
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Convergence**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. System Architecture & Technical Context

- **Frontend Layer**: Next.js App Router (TypeScript), dijalankan dan di-build menggunakan **Bun** runtime & package manager.
- **Backend Layer**: FastAPI (Python 3.12), Pydantic v2, SQLModel / SQLAlchemy ORM; integrasi OAuth 2.0 menggunakan `authlib` & `google-auth`; enkripsi token simetris menggunakan `cryptography` (Fernet/AES).
- **Persistence**: PostgreSQL dengan ekstensi `pgvector` diaktifkan sejak migrasi awal skema.
- **Session & Cookie Security**: Kuki sesi `paper_gen_session` dengan atribut `httpOnly`, `Secure`, `SameSite=Lax` berdurasi 24 jam; *client secret* Google dan *ciphertext* token diisolasi sepenuhnya di sisi backend.
- **Architectural Mapping**: **Boundary** (Next.js Views & FastAPI `AuthRouter`) $\rightarrow$ **Control** (`GoogleOAuthService`, `TokenEncryptionService`, `ResearcherService`, `SessionService`) $\rightarrow$ **Entity** (`ResearcherAccount`, `OAuthCredential`, `UserSession`).
- **Technical Research Reference**: Keputusan teknis dirinci pada [`./research.md`](./research.md).

---

## 2. Analysis & Preliminary Design (`./iconix/` Verification)

### 2.1 Generated Preliminary Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Robustness Diagram** | [`./iconix/robustness.puml`](./iconix/robustness.puml) | PlantUML `@startuml` — ikon asli `actor`, `boundary`, `control`, `entity` + `note` skenario `UC-01.1` & `UC-01.2` di sisi kiri | [x] |
| **Updated Domain Model** | [`./iconix/updated-domain-model.mmd`](./iconix/updated-domain-model.mmd) | Mermaid `classDiagram` — menyempurnakan `domain-model.mmd` dengan atribut autentikasi, enkripsi token, dan sesi (**tanpa method**) | [x] |

### 2.2 Boundary–Control–Entity (BCE) & Object Discovery Summary

| BCE Stereotype | Element Name | Role in Preliminary Design |
| --- | --- | --- |
| **Boundary** | `SCR-01`..`SCR-04` (`Landing`, `Consent`, `Dashboard`, `Warning Modal`) | Layar interaksi peneliti dan layar persetujuan eksternal Google OAuth |
| **Control** | `Generate Google Auth URL`, `Handle Cancelled Consent`, `Verify State & Exchange Code`, `Encrypt OAuth Tokens`, `Upsert Researcher & Credentials`, `Create 24h User Session`, `Evaluate Granted Drive Scope`, `Invalidate User Session` | Fungsi logis orkestrasi autentikasi OAuth, enkripsi token, evaluasi scope Drive, dan pengelolaan siklus sesi |
| **Entity** | `ResearcherAccount`, `OAuthCredential`, `UserSession` | Objek domain persisten yang diperkaya dengan atribut profil, ciphertext token (`encrypted_access_token`, `encrypted_refresh_token`, `is_drive_granted`), dan masa berlaku sesi (`expires_at`) |

---

## 3. Preliminary Design Review (PDR) Checkpoint Gate

| PDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Use Case Highlighter Check** | PASS | Seluruh langkah *Basic Course* `UC-01.1` (login & otorisasi Drive) dan `UC-01.2` (logout) di `./iconix/use-case-scenarios.md` terpetakan 1-ke-1 pada `./iconix/robustness.puml`. |
| **2. Alternate Courses Modeled** | PASS | Cabang pembatalan consent (`A1`), penolakan izin Drive (`A2`), dan pencabutan/kedaluwarsa token (`A3`) ditangani melalui `Handle Cancelled Consent` serta `Evaluate Granted Drive Scope` menuju `SCR-01` / `SCR-04`. |
| **3. Strict BCE Connection Rules** | PASS | Mematuhi keempat aturan koneksi BCE Rosenberg; nol koneksi langsung *Boundary-ke-Entity* maupun *Boundary-ke-Boundary*. |
| **4. Updated Domain Model Completeness** | PASS | Seluruh atribut yang dibutuhkan oleh layar dan penyimpanan sesi/token telah tercatat pada `./iconix/updated-domain-model.mmd` tanpa mencampur method implementasi. |
| **5. Constitution Compliance** | PASS | Rancangan awal mematuhi `.specify/memory/constitution.md` (spesifikasi disetujui, keamanan kredensial tanpa plaintext, dan arsitektur sederhana). |

*PDR GATE STATUS*: **[APPROVED TO PROCEED TO DETAILED DESIGN]**

---

## 4. Detailed Design (`./iconix/` Verification)

### 4.1 Generated Detailed Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Sequence Diagram** | [`./iconix/sequence.puml`](./iconix/sequence.puml) | PlantUML `@startuml` — *lifeline* BCE asli, `note left` teks skenario, cabang `alt`/`else` untuk `A1` & `A2`, serta alokasi pesan berorientasi objek | [x] |
| **Class Diagram** | [`./iconix/class-diagram.mmd`](./iconix/class-diagram.mmd) | Mermaid `classDiagram` — atribut bertipe, **method lengkap beserta tipe parameter/kembalian**, serta **multiplisitas** (`1`, `0..1`, `0..*`) | [x] |

### 4.2 Behavior Allocation Summary (Control Verbs $\rightarrow$ Class Operations)

| Robustness Control (`robustness.puml`) | Target Class (`class-diagram.mmd`) | Allocated Method Signature (`sequence.puml`) |
| --- | --- | --- |
| `Generate Google Auth URL` | `GoogleOAuthService` | `generate_auth_url() -> Tuple[str, str]` |
| `Verify State & Exchange Code` | `GoogleOAuthService` | `exchange_code(code: str, state: str) -> Tuple[GoogleProfileDTO, OAuthTokenDTO]` |
| `Encrypt OAuth Tokens` | `TokenEncryptionService` | `encrypt_token(plain_token: str) -> str` |
| `Upsert Researcher & Credentials` | `ResearcherService` / `ResearcherAccount` / `OAuthCredential` | `upsert_researcher(profile)` & `save_credentials(...)` |
| `Create 24h User Session` | `SessionService` / `UserSession` | `create_session(researcher_id: UUID) -> UserSession` |
| `Evaluate Granted Drive Scope` | `GoogleOAuthService` | `check_drive_scope_granted(granted_scopes: List[str]) -> bool` |
| `Invalidate User Session` | `SessionService` / `UserSession` | `invalidate_session(session_token: str) -> None` |

---

## 5. Critical Design Review (CDR) Checkpoint Gate

| CDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Sequence-to-Scenario Continuity** | PASS | `./iconix/sequence.puml` menelusuri alur `UC-01.1` (*Basic Course*, `A1`, `A2`) dan `UC-01.2` secara kontinu tanpa lompatan logika. |
| **2. Responsibility-Driven Method Allocation** | PASS | Setiap panah pesan pada `./iconix/sequence.puml` terpetakan 1-ke-1 menjadi method bertipe pada `./iconix/class-diagram.mmd`. |
| **3. PDR Consistency** | PASS | Seluruh objek `boundary`, `control`, dan `entity` beserta atribut pada `./iconix/class-diagram.mmd` konsisten dengan hasil PDR (`./iconix/robustness.puml` & `./iconix/updated-domain-model.mmd`). |
| **4. Verification & Test Readiness** | PASS | Layanan enkripsi, penukaran kode OAuth, dan manajemen sesi dapat diuji secara unit maupun integrasi dengan mock HTTP/DB. |
| **5. Constitution Compliance** | PASS | Rancangan terperinci mematuhi `.specify/memory/constitution.md` Core Principles dan Development Constraints. |

*CDR GATE STATUS*: **[APPROVED TO FINALIZE IMPLEMENTATION PLAN]**

---

## 6. Final Implementation Plan (`Finalisasi plan.md`)

### 6.1 Concrete Source Tree & Module Mapping

- **Boundary Layer**:
  - `backend/src/auth/router.py` — `GET /auth/google/login`, `GET /auth/google/callback`, `GET /auth/me`, `POST /auth/logout`
  - `frontend/src/app/page.tsx` (`SCR-01`), `frontend/src/app/dashboard/page.tsx` (`SCR-03`), `frontend/src/components/DriveWarningModal.tsx` (`SCR-04`), `frontend/src/lib/api/auth.ts`
- **Control Layer**:
  - `backend/src/auth/oauth_service.py` (`GoogleOAuthService`)
  - `backend/src/auth/crypto_service.py` (`TokenEncryptionService`)
  - `backend/src/auth/researcher_service.py` (`ResearcherService`)
  - `backend/src/auth/session_service.py` (`SessionService`)
- **Entity Layer**:
  - `backend/src/auth/models.py` (`ResearcherAccount`, `UserSession`, `OAuthCredential`), `backend/src/auth/schemas.py`, `backend/src/auth/repository.py`
  - `backend/alembic/versions/001_auth_schema.py`

### 6.2 Data Persistence, Contracts & Supporting Plan Artifacts

- **Database Schema & Migrations**: [`./data-model.md`](./data-model.md) — tabel `researchers`, `user_sessions`, `oauth_credentials`, serta aktivasi ekstensi `vector`.
- **Interface Contracts**: [`./contracts/auth-api.yaml`](./contracts/auth-api.yaml) — spesifikasi endpoint autentikasi dan sesi.
- **Validation & Quickstart Guide**: [`./quickstart.md`](./quickstart.md) — panduan pengujian alur login, penolakan scope, dan logout.

### 6.3 Testing & Verification Plan

- **Unit Tests**: `backend/tests/auth/test_crypto_service.py` (enkripsi/dekripsi Fernet tanpa kebocoran plaintext) dan `backend/tests/auth/test_auth_service.py` (URL otorisasi, penukaran token, siklus sesi).
- **Integration Tests**: `backend/tests/auth/test_auth_router.py` & `backend/tests/auth/test_logout.py` memverifikasi skenario sukses, pembatalan consent, penolakan scope Drive, dan invalidasi sesi.

### 6.4 Version Control & Git Milestone Plan

| Milestone | Scope / Layer | Suggested Commit Message | Verification Gate |
| --- | --- | --- | --- |
| **Milestone 1** | Database Models & Alembic Migration | `feat(auth): add researcher, session, and oauth credential schema with pgvector` | Alembic migration up/down green |
| **Milestone 2** | Crypto & OAuth Core Controllers | `feat(auth): implement token encryption and Google OAuth code exchange service` | Unit tests for Fernet crypto & OAuth mock pass |
| **Milestone 3** | FastAPI Routers & Session Flow | `feat(auth): add login, callback, logout, and me API endpoints` | Integration test for OAuth flow green |
| **Milestone 4** | Next.js Frontend Integration | `feat(auth): implement login button, dashboard session check, and logout UI` | End-to-end Bun & Next.js verification green |

# Technical Implementation Plan: [FEATURE NAME]

**Branch**: `feat/[###-feature-name]` | **Date**: [DATE] | **Spec**: [`./spec.md`](./spec.md)
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Convergence**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. System Architecture & Technical Context

<!-- Technology stack, architectural boundaries, and technical research decisions (see `./research.md` if applicable) -->

- **Frontend Layer**: Next.js App Router, React, TypeScript, Tailwind CSS
- **Backend Layer**: FastAPI (Python 3.12), Pydantic v2, SQLModel / SQLAlchemy
- **Persistence & Supporting Services**: PostgreSQL (`pgvector`), Google APIs / LLM Provider (where required by feature scope)
- **Architectural Mapping**: **Boundary** (UI Screens & API Routers) $\rightarrow$ **Control** (Application/Domain Services) $\rightarrow$ **Entity** (Domain Models & Persistence)
- **Technical Research Notes**: [Reference `./research.md` or summarize resolved technical decisions]

---

## 2. Analysis & Preliminary Design (`./iconix/` Verification)

<!--
  Prerequisite: `./spec.md` Specification Gate APPROVED.
  Generate `./iconix/robustness.puml` (PlantUML native BCE + left scenario note) and
  `./iconix/updated-domain-model.mmd` (Mermaid classDiagram with discovered classes + attributes, NO methods),
  then summarize and review them at the PDR Gate below before creating Detailed Design diagrams.
-->

### 2.1 Generated Preliminary Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Robustness Diagram** | [`./iconix/robustness.puml`](./iconix/robustness.puml) | PlantUML `@startuml` — native `actor`, `boundary`, `control`, `entity` stereotypes + left `note` use case text | [ ] |
| **Updated Domain Model** | [`./iconix/updated-domain-model.mmd`](./iconix/updated-domain-model.mmd) | Mermaid `classDiagram` — refines `domain-model.mmd` with newly discovered classes + **attributes (NO methods)** | [ ] |

### 2.2 Boundary–Control–Entity (BCE) & Object Discovery Summary

| BCE Stereotype | Element Name | Role in Preliminary Design |
| --- | --- | --- |
| **Boundary** | `[SCR-01: Screen Name]` | User-facing screen / API boundary handling actor interaction |
| **Control** | `[Verb Phrase: Validate / Process ...]` | Logical software function orchestrating rules between boundaries and entities |
| **Entity** | `[DomainConceptA]`, `[NewlyDiscoveredConceptC]` | Persistent domain concepts updated in `./iconix/updated-domain-model.mmd` |

- **Newly Discovered Domain Classes & Attributes**: [Summarize classes/attributes added during Robustness Analysis].

---

## 3. Preliminary Design Review (PDR) Checkpoint Gate

<!--
  Rosenberg Milestone 2: Preliminary Design Review (Ch. 6, pp. 143-157) + Constitution PDR Gate.
  MUST pass before proceeding to Section 4 (Sequence Diagrams & Class Diagram).
-->

| PDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Use Case Highlighter Check** | PENDING / PASS | Every Basic Course step in `./iconix/use-case-scenarios.md` maps 1-to-1 to `./iconix/robustness.puml`. |
| **2. Alternate Courses Modeled** | PENDING / PASS | All Rainy Day branches (`A1..An`) have explicit controller paths and recovery boundaries in `./iconix/robustness.puml`. |
| **3. Strict BCE Connection Rules** | PENDING / PASS | Obeys all 4 Rosenberg BCE rules; **zero** direct Boundary-to-Entity (Noun-Noun) connections. |
| **4. Updated Domain Model Completeness** | PENDING / PASS | Every `entity` in `./iconix/robustness.puml` and required screen data attribute exists in `./iconix/updated-domain-model.mmd` (with zero premature methods). |
| **5. Constitution Compliance** | PENDING / PASS | Preliminary design complies with `.specify/memory/constitution.md` Core Principles and Development Constraints. |

*PDR GATE STATUS*: **[PENDING / APPROVED TO PROCEED TO DETAILED DESIGN]**

---

## 4. Detailed Design (`./iconix/` Verification)

<!--
  Prerequisite: Section 3 PDR Gate APPROVED.
  Generate `./iconix/sequence.puml` (PlantUML native BCE lifelines + left note + Sunny/Rainy behavior allocation)
  and `./iconix/class-diagram.mmd` (Mermaid classDiagram with typed attributes, allocated methods, and multiplicities),
  then verify them at the CDR Gate below before finalizing Section 6.
-->

### 4.1 Generated Detailed Design Artifacts

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **Sequence Diagram** | [`./iconix/sequence.puml`](./iconix/sequence.puml) | PlantUML `@startuml` — native BCE lifelines, `note left` scenario text, `alt`/`else` courses, OO method messages | [ ] |
| **Class Diagram** | [`./iconix/class-diagram.mmd`](./iconix/class-diagram.mmd) | Mermaid `classDiagram` — typed attributes + **allocated methods/signatures** + **multiplicities (`1`, `0..*`)** | [ ] |

### 4.2 Behavior Allocation Summary (Control Verbs $\rightarrow$ Class Operations)

| Robustness Control (`robustness.puml`) | Target Class (`class-diagram.mmd`) | Allocated Method Signature (`sequence.puml`) |
| --- | --- | --- |
| `Validate [Input]` | `[DomainConceptA / FeatureService]` | `validateEligibility(request: ActionRequestDTO) -> ValidationResult` |
| `[Perform Core Domain Action]` | `[FeatureService / DomainConceptB]` | `executeAction(request: ActionRequestDTO) -> ActionResponseDTO` |

---

## 5. Critical Design Review (CDR) Checkpoint Gate

<!--
  Rosenberg Milestone 3: Critical Design Review (Ch. 9, pp. 233-255) + Constitution CDR Gate.
  MUST pass before finalizing Section 6 and decomposing `tasks.md`.
-->

| CDR Criterion | Status | Verification Evidence |
| --- | :---: | --- |
| **1. Sequence-to-Scenario Continuity** | PENDING / PASS | `./iconix/sequence.puml` covers Basic & Alternate Courses smoothly with no leaps of logic or micro-flowcharting. |
| **2. Responsibility-Driven Method Allocation** | PENDING / PASS | Every message arrow in `./iconix/sequence.puml` maps 1-to-1 to a typed operation in `./iconix/class-diagram.mmd`. |
| **3. PDR Consistency** | PENDING / PASS | Lifelines, attributes, and multiplicities in `./iconix/sequence.puml` & `./iconix/class-diagram.mmd` remain consistent with PDR-approved `./iconix/robustness.puml` & `./iconix/updated-domain-model.mmd`. |
| **4. Verification & Test Readiness** | PENDING / PASS | Allocated class operations and boundaries support unit/integration testing across main, alternate, and exception scenarios (Rosenberg Ch. 12). |
| **5. Constitution Compliance** | PENDING / PASS | Detailed design complies with `.specify/memory/constitution.md` Core Principles and Development Constraints. |

*CDR GATE STATUS*: **[PENDING / APPROVED TO FINALIZE IMPLEMENTATION PLAN]**

---

## 6. Final Implementation Plan (`Finalisasi plan.md`)

<!-- Completed once CDR Gate is APPROVED -->

### 6.1 Concrete Source Tree & Module Mapping

- **Boundary Layer (Frontend UI & Backend API Routers)**:
  - `frontend/src/[path/to/screen_or_component.tsx]` — implements `[SCR-xx]`
  - `backend/src/[feature]/router.py` — implements HTTP boundary endpoints
- **Control Layer (Application / Domain Services)**:
  - `backend/src/[feature]/service.py` — implements orchestrated use case operations
- **Entity Layer (Domain Models, Schemas & Persistence)**:
  - `backend/src/[feature]/models.py` & `backend/src/[feature]/schemas.py` — implements persisted entities and DTOs

### 6.2 Data Persistence, Contracts & Supporting Plan Artifacts

- **Database Schema & Migrations**: [Reference `./data-model.md` and required Alembic migration scripts]
- **Interface Contracts**: [Reference `./contracts/` endpoint/schema specifications]
- **Validation & Quickstart Guide**: [Reference `./quickstart.md` end-to-end verification scenarios]

### 6.3 Testing & Verification Plan

- **Unit Tests**: Verify domain entity rules and service controller methods derived from `./iconix/sequence.puml` & `./iconix/class-diagram.mmd`.
- **Integration / Functional Tests**: Verify Basic Course, Alternate Courses, and exception flows against `spec.md` Acceptance Criteria (`FR-xxx`).

### 6.4 Version Control & Git Milestone Plan

| Milestone | Scope / Layer | Suggested Commit Message | Verification Gate |
| --- | --- | --- | --- |
| **M1: Foundation** | Entity Models & DB Migrations | `feat(core): add [feature] domain models and schema migrations` | Migration up/down green |
| **M2: Sub-Use Cases** | Tests + Control + Boundary | `feat(UC-[XX]): implement [feature] flows and scenario tests` | Main & alternate tests green |
| **M3: Verification** | Full Regression & Evidence | `chore(release): document [feature] verification results` | Full test suite & Constitution check green |

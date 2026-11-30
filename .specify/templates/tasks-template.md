---
description: "Task list template for ICONIX feature implementation with modular ./iconix/ artifacts and Git version control"
---

# Tasks: [FEATURE NAME]

**Input**: Approved artifacts in `/specs/[###-feature-name]/`
**Prerequisites**:
- `spec.md` (Specification Gate Approved; `./iconix/{gui-storyboard.md,domain-model.mmd,use-case.puml,use-case-scenarios.md}` verified)
- `plan.md` (PDR Gate & CDR Gate Approved; `./iconix/{robustness.puml,updated-domain-model.mmd,sequence.puml,class-diagram.mmd}` verified)
- Supporting plan documents (`research.md`, `data-model.md`, `contracts/`, `quickstart.md` where applicable) and `/speckit-analyze` consistency check prior to `/speckit-implement`
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML* (Tests $\rightarrow$ Entity $\rightarrow$ Control $\rightarrow$ Boundary)

---

## Git Version Control Rules

1. **Atomic Task Commits**: Commit logically complete, verified units using Conventional Commits (`feat:`, `test:`, `refactor:`, `chore:`, `fix:`).
2. **Milestone Commits**: Record explicit milestone commits after foundational entity setup, each completed sub-use-case, and final feature verification.

---

## Phase 1: Setup & Environment Initialization

**Purpose**: Scaffold feature module directories, configuration, and test fixtures per `plan.md` Section 6.1.

- [ ] T001 Initialize feature module layout according to `plan.md` Section 6.1
- [ ] T002 Configure feature settings, dependencies, and test fixtures
- [ ] T003 **Git Commit**: `chore(setup): scaffold [FEATURE NAME] module structure`

---

## Phase 2: Foundational Entity Layer & Database Migrations

**Purpose**: Implement domain entities and persistence schemas matching `./iconix/updated-domain-model.mmd` and `./iconix/class-diagram.mmd`.

- [ ] T004 Create Alembic database migration script for feature entities
- [ ] T005 Implement Entity classes and domain methods in `backend/src/[feature]/models.py` matching `./iconix/class-diagram.mmd`
- [ ] T006 [P] Implement persistence repository / query helpers in `backend/src/[feature]/repository.py`
- [ ] T007 Verify database migration execution in test environment
- [ ] T008 **Git Milestone Commit**: `feat(core): implement [FEATURE NAME] entity models and migrations`

**Design Consistency Check**: Entity attributes and operations conform to `./iconix/updated-domain-model.mmd` and `./iconix/class-diagram.mmd`.

---

## Phase 3: Sub-Use Case 1 (`UC-[XX].1`) — [Title] (Priority: P1) [MVP]

**Goal**: [Primary actor goal and Basic + Alternate Course outcome]
**Design References**: `./iconix/use-case-scenarios.md`, `./iconix/robustness.puml`, `./iconix/sequence.puml`, `./iconix/class-diagram.mmd`
**Independent Test**: [Command verifying `UC-[XX].1` Basic & Alternate Courses]

### Step 3.1: Scenario & Operation Tests (Rosenberg Ch. 12 — Code-and-Test)

- [ ] T009 [P] [UC-[XX].1] Write unit tests for Control/Entity operations (Sunny & Rainy Day paths from `./iconix/sequence.puml`) in `backend/tests/[feature]/test_service.py`
- [ ] T010 [P] [UC-[XX].1] Write integration tests for API Boundary endpoints (matching `spec.md` Acceptance Scenarios) in `backend/tests/[feature]/test_router.py`
- [ ] T011 [UC-[XX].1] Run tests to confirm initial failing state prior to implementation
- [ ] T012 [UC-[XX].1] **Git Commit**: `test(UC-[XX].1): add Basic and Alternate Course tests for [Title]`

### Step 3.2: Control Layer (Service Operations & Validation)

- [ ] T013 [P] [UC-[XX].1] Implement request/response DTO schemas in `backend/src/[feature]/schemas.py`
- [ ] T014 [UC-[XX].1] Implement Control service operations in `backend/src/[feature]/service.py` matching `./iconix/sequence.puml` & `./iconix/class-diagram.mmd`
- [ ] T015 [UC-[XX].1] Run unit tests and confirm Green status

### Step 3.3: Boundary Layer (API Router & Frontend Screen)

- [ ] T016 [UC-[XX].1] Implement FastAPI Router endpoints in `backend/src/[feature]/router.py`
- [ ] T017 [P] [UC-[XX].1] Implement Frontend screen/components (`[SCR-xx]` from `./iconix/gui-storyboard.md`) in `frontend/src/[path]/`
- [ ] T018 [UC-[XX].1] Connect Frontend client actions to API endpoints including Alternate Course validation/error states

### Step 3.4: BCE Separation Check & Sub-Use Case Milestone

- [ ] T019 [UC-[XX].1] Confirm strict BCE separation (Frontend/Router Boundaries invoke Control services; zero direct Boundary-to-Entity access)
- [ ] T020 [UC-[XX].1] Execute integration tests verifying Basic Course and all Alternate Courses pass
- [ ] T021 [UC-[XX].1] **Git Milestone Commit**: `feat(UC-[XX].1): complete [Title] end-to-end`

---

## Phase N: Verification Evidence & Final Release

**Purpose**: Full functional verification, test evidence documentation, and Constitution compliance review.

- [ ] T022 Execute full test suite covering main success scenarios, alternate courses, and exception scenarios; document test results as verification evidence
- [ ] T023 Review implementation consistency against `spec.md`, `plan.md`, `./iconix/` artifacts, and `.specify/memory/constitution.md`
- [ ] T024 Clean up formatting, linting, and API/quickstart documentation
- [ ] T025 **Git Release Commit**: `chore(release): finalize [FEATURE NAME] verification and documentation`

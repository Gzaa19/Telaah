# Feature Specification: [FEATURE NAME]

**Main Use Case ID**: `UC-[XX]`
**Feature Branch**: `feat/[###-feature-name]`
**Created**: [DATE]
**Status**: Draft
**Input**: User description: "$ARGUMENTS"
**ICONIX Feature Artifacts**: `./iconix/` | **System ICONIX Baseline**: [`../iconix/`](../iconix/README.md)
**Methodology Reference**: Doug Rosenberg & Matt Stephens (2007), *Use Case Driven Object Modeling with UML: Theory and Practice*

---

## 1. Overview & Problem Context

<!-- High-level feature context: target actors, problem space, and core user value (technology-agnostic) -->
[Describe the feature scope, primary/secondary actors, and the research workflow problem this feature solves.]

---

## 2. User Scenarios & Verifiable Acceptance Criteria

<!--
  Summarize prioritized user scenarios and testable Given/When/Then acceptance criteria here.
  Full active-voice Basic Course and Alternate Courses MUST be maintained in `./iconix/use-case-scenarios.md`
  alongside `./iconix/use-case.puml` and `./iconix/gui-storyboard.md`.
-->

### Sub-Use Case 1 — `UC-[XX].1`: [Title in Active Verb-Noun Format] (Priority: P1)

- **Primary Actor**: `[Actor Name]`
- **Scenario Summary**: [Concise description of what the actor accomplishes and the resulting user-visible outcome]
- **ICONIX Artifact References**: [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md), [`./iconix/use-case.puml`](./iconix/use-case.puml), [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md)

**Acceptance Scenarios**:

1. **Given** [initial actor/domain state], **When** [actor performs Basic Course action], **Then** [verifiable expected outcome].
2. **Given** [invalid or incomplete input condition — Alternate Course A1], **When** [actor submits the action], **Then** [verifiable validation feedback without corrupting state].
3. **Given** [empty state or external/session failure — Alternate Course A2/A3], **When** [the condition occurs], **Then** [verifiable recovery behavior].

---

## 3. System Requirements

<!--
  Rosenberg "Disintermangling" Rule (Ch. 4 p. 86 & Ch. 13 pp. 375-376):
  - Keep declarative, passive-voice Functional ("System MUST...") and Non-Functional Requirements HERE in `spec.md`.
  - Keep active-voice runtime dialogue (Basic & Alternate Courses) cleanly separated in `./iconix/use-case-scenarios.md`.
-->

### 3.1 Functional Requirements (FR)

- **FR-001**: System MUST [specific, testable functional capability].
- **FR-002**: System MUST [specific validation or business rule].
- **FR-003**: System MUST [specific domain state persistence or user feedback behavior].

### 3.2 Non-Functional Requirements (NFR)

- **NFR-001 (Performance)**: [Measurable responsiveness or throughput requirement].
- **NFR-002 (Security & Privacy)**: [Authentication, authorization, or research document protection requirement].
- **NFR-003 (Usability & Reliability)**: [Error recovery, clarity of feedback, or availability requirement].

### 3.3 Core Domain Vocabulary Summary

<!--
  Brief conceptual glossary matching `./iconix/domain-model.mmd` (Rosenberg Ch. 2).
  Do NOT list database columns, types, or methods here; `./iconix/domain-model.mmd` contains ONLY class names + has-a/is-a links.
-->

- **`[DomainConceptA]`**: [Real-world problem-space meaning].
- **`[DomainConceptB]`**: [Real-world problem-space meaning and its `has-a` / `is-a` relation to `DomainConceptA`].

---

## 4. Success Criteria & Scope Boundaries

### Measurable Success Criteria

- **SC-001**: [Measurable, technology-agnostic user or system outcome].
- **SC-002**: [Verifiable quality or task-completion criterion].

### Assumptions & Out of Scope

- **Assumptions**: [Documented domain or workflow assumptions].
- **Out of Scope**: [Capabilities explicitly excluded from this feature iteration].

---

## 5. ICONIX Requirements Review & Artifact Verification (Specification Gate)

<!--
  Rosenberg Milestone 1: Requirements Review (Ch. 4, pp. 86-92) + Constitution Specification Gate.
  All three Requirements Analysis artifacts in `./iconix/` MUST be generated and verified before proceeding
  to Analysis & Preliminary Design (`./iconix/robustness.puml` & `./iconix/updated-domain-model.mmd` in `plan.md`).
-->

### Generated Requirements Analysis Artifacts (`./iconix/`)

| Artifact | File Path | Format & Canonical Rule | Generated & Checked |
| --- | --- | --- | :---: |
| **GUI Storyboard** | [`./iconix/gui-storyboard.md`](./iconix/gui-storyboard.md) | Markdown + Mermaid navigation flow anchored to Figma screens (`SCR-xx`) | [ ] |
| **Initial Domain Model** | [`./iconix/domain-model.mmd`](./iconix/domain-model.mmd) | Mermaid `classDiagram` — **noun class names + `o--`/`<|--` ONLY (NO attributes, NO methods, NO multiplicities)** | [ ] |
| **Use Case Diagram** | [`./iconix/use-case.puml`](./iconix/use-case.puml) | PlantUML `@startuml` monokrom — Aktor manusia saja, `rectangle` + `package`, relasi `<<include>>` & `<<extend>>` | [ ] |
| **Use Case Scenarios** | [`./iconix/use-case-scenarios.md`](./iconix/use-case-scenarios.md) | Active-voice *Basic Course* & *Alternate Courses* referencing exact `domain-model.mmd` & `gui-storyboard.md` names | [ ] |

### Specification Gate Checklist

| Review Criterion | Status | Verification Notes |
| --- | :---: | --- |
| **1. Initial Domain Model Purity** | PENDING / PASS | `./iconix/domain-model.mmd` models problem-space nouns with `has-a`/`is-a` only; zero attributes, methods, GUI screens, or DB tables. |
| **2. Disintermangled Use Cases & FRs** | PENDING / PASS | Declarative `FR`/`NFR` statements reside in `spec.md`; `./iconix/use-case-scenarios.md` uses active-voice event/response dialogue. |
| **3. Grounded Screen & Noun Vocabulary** | PENDING / PASS | Every scenario in `./iconix/use-case-scenarios.md` references screens in `./iconix/gui-storyboard.md` and nouns in `./iconix/domain-model.mmd`, covering Sunny & Rainy Days. |
| **4. Verifiable Acceptance Criteria** | PENDING / PASS | Every `FR` is unambiguous, within scope, and paired with testable acceptance criteria. |
| **5. Constitution Compliance** | PENDING / PASS | Specification complies with `.specify/memory/constitution.md` Core Principles and Development Constraints. |

*SPECIFICATION GATE STATUS*: **[PENDING / APPROVED TO PROCEED TO PRELIMINARY DESIGN]**

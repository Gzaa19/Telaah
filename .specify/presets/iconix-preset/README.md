# ICONIX Process Preset for GitHub Spec Kit (Modular `./iconix/` Architecture)

This preset integrates the canonical **ICONIX Process** formulated by **Doug Rosenberg & Matt Stephens (2007)** (*Use Case Driven Object Modeling with UML: Theory and Practice*) into **GitHub Spec Kit** while keeping `spec.md`, `plan.md`, and `tasks.md` concise and faithful to their native SDD purpose.

---

## Feature Directory Structure

All UML/ICONIX diagrams and active-voice use case texts live in a dedicated `./iconix/` subfolder inside each feature directory (`specs/[###-feature-name]/iconix/`), while `spec.md` and `plan.md` reference and verify them at formal review gates:

```text
specs/
├── iconix/                            # INTEGRATED SYSTEM-WIDE ICONIX MODELS
│   ├── use-case-catalog.md            # [Upfront Baseline] Full system use case identification (UC-01..UC-06)
│   ├── use-case.puml                  # [Upfront Baseline] System-wide Use Case Diagram (PlantUML)
│   ├── gui-storyboard.md              # [Upfront Baseline] Project-wide GUI Storyboard (Figma screens)
│   ├── domain-model.mmd               # [Upfront Baseline] System Initial Domain Model (Mermaid: NO attributes/methods)
│   ├── updated-domain-model.mmd       # [Converged at End] Integrated Updated Domain Model (+ attributes, NO methods)
│   └── class-diagram.mmd              # [Converged at End] Integrated System Class Diagram (attributes + methods + multiplicities)
└── [###-feature-name]/                # PER-FEATURE SDD + ICONIX SLICE
    ├── iconix/
    │   ├── gui-storyboard.md          # Feature screen inventory (SCR-xx) & navigation flow
    │   ├── domain-model.mmd           # Feature Initial Domain Model slice (NO attributes/methods)
    │   ├── use-case.puml              # Feature Use Case Diagram (PlantUML)
    │   ├── use-case-scenarios.md      # Active-voice Basic & Alternate Courses (disintermangled from FRs)
    │   ├── robustness.puml            # Robustness Diagram (PlantUML: native BCE icons + left scenario note)
    │   ├── updated-domain-model.mmd   # Feature Updated Domain Model (+ attributes; NO methods)
    │   ├── sequence.puml              # Sequence Diagram (PlantUML: native BCE lifelines + left note + OO method allocation)
    │   └── class-diagram.mmd          # Feature Class Diagram (typed attributes + allocated methods + multiplicities)
    ├── spec.md                        # Overview, Scenarios & Acceptance Criteria, FR & NFR, Scope + Specification Gate
    ├── plan.md                        # Tech Context, Preliminary Design -> PDR Gate, Detailed Design -> CDR Gate, Finalisasi plan.md
    └── tasks.md                       # Ordered implementation tasks (Tests -> Entity -> Control -> Boundary -> Verification)
```

Scaffold templates for every `./iconix/` file are stored in `.specify/presets/iconix-preset/templates/iconix/`.

---

## Integrated Workflow & Quality Gates

1. **Requirements Analysis** $\rightarrow$ Generate `./iconix/gui-storyboard.md`, `./iconix/domain-model.mmd` (no attributes/methods), `./iconix/use-case.puml`, and `./iconix/use-case-scenarios.md`.
2. **Specification (`spec.md`)** $\rightarrow$ Define declarative `FR` & `NFR` statements, user scenarios, and verifiable acceptance criteria; verify `./iconix/` requirements artifacts at the **Specification Gate**.
3. **Analysis & Preliminary Design** $\rightarrow$ After `spec.md` approval, generate `./iconix/robustness.puml` and `./iconix/updated-domain-model.mmd` (adds discovered classes + attributes, still no methods).
4. **Preliminary Design Review (PDR)** $\rightarrow$ Audit and record **PDR Gate** in `plan.md` Section 3 before Detailed Design.
5. **Detailed Design** $\rightarrow$ Generate `./iconix/sequence.puml` and `./iconix/class-diagram.mmd` (adds allocated operations/signatures + multiplicities).
6. **Critical Design Review (CDR)** $\rightarrow$ Audit and record **CDR Gate** in `plan.md` Section 5 before finalizing implementation details.
7. **Implementation Planning (`Finalisasi plan.md`)** $\rightarrow$ Complete concrete module mapping, persistence/contracts references, verification plan, and Git milestones in `plan.md` Section 6.
8. **Task Decomposition (`tasks.md`) $\rightarrow$ AI-Assisted Implementation $\rightarrow$ Testing & Verification**.

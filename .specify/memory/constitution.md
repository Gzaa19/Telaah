<!--
Sync Impact Report:
- Version change: 2.0.0 -> 2.0.1 (PATCH: clarified methodological placement of Preliminary Design Review [PDR] and Critical Design Review [CDR] within Development Workflow and Quality Gates so PDR gates the transition from Preliminary Design to Detailed Design, and CDR gates the transition from Detailed Design to Implementation Planning and Task Decomposition).
- Modified Core Principles: None (all five Core Principles unchanged).
- Updated Sections:
  - Development Workflow and Quality Gates: Separated Preliminary Design Review (PDR) Gate (after Analysis & Preliminary Design, before Detailed Design) and Critical Design Review (CDR) Gate (after Detailed Design, before Implementation Planning & Task Decomposition), aligning with ICONIX Process review points.
- Dependent Artifacts Aligned:
  - specs/001-google-oauth-login/{spec.md,plan.md}
  - specs/002-drive-document-import/{spec.md,plan.md}
  - specs/003-document-indexing-embedding/{spec.md,plan.md}
  - specs/004-paper-outline-generation/{spec.md,plan.md}
- Follow-up TODOs: None.
-->

# Telaah Constitution

## Core Principles

### I. Specification-First Development (NON-NEGOTIABLE)

- Every feature MUST be developed based on an approved specification.
- Specifications MUST define functional requirements, user scenarios, and verifiable acceptance criteria before implementation begins.
- Implementation MUST remain consistent with approved specifications.
- Any change to system behavior MUST be reflected in the specification before the corresponding implementation is modified.
- AI coding assistants MUST NOT introduce functionality outside the approved specification scope.

**Rationale**: Establishing approved specifications prior to coding prevents scope drift, minimizes ambiguous AI-generated behavior, and provides an objective baseline for design and verification.

### II. ICONIX-Based Design Consistency (NON-NEGOTIABLE)

- Relevant ICONIX Process artifacts MUST serve as the foundation for software specification and technical design.
- Domain models and use case models MUST guide the definition of system requirements.
- Robustness diagrams MUST guide the identification of boundary, control, and entity objects.
- Sequence diagrams and class diagrams MUST guide relevant technical design and implementation decisions.
- Specifications, technical plans, and implementations MUST remain consistent with approved ICONIX artifacts.
- Identified inconsistencies between artifacts MUST be reviewed and resolved before proceeding with affected implementation activities.

**Rationale**: Grounding specifications and technical designs in structured ICONIX Process artifacts bridges user requirements and object-oriented implementation while maintaining artifact coherence across iterations.

### III. Code Quality and Architectural Simplicity

- Source code MUST follow consistent coding conventions and naming standards.
- System components MUST maintain clear responsibilities and separation of concerns.
- Implementation SHOULD prioritize simplicity, modularity, readability, and maintainability.
- Existing components SHOULD be reused whenever appropriate.
- Unnecessary dependencies, premature abstractions, and avoidable architectural complexity MUST be avoided.
- Technical decisions MUST be justified by actual system requirements.

**Rationale**: Keeping the architecture simple and modular reduces maintenance overhead, improves reviewability of AI-assisted code, and prevents unnecessary complexity from obscuring core research objectives.

### IV. Testing and Verification (NON-NEGOTIABLE)

- Every functional requirement MUST have verifiable acceptance criteria.
- Test scenarios MUST be derived from approved specifications and relevant use case scenarios.
- Main success scenarios, alternative flows, and applicable exception scenarios MUST be verified.
- Implementation MUST satisfy all specified functional requirements before feature acceptance.
- Failed tests and unresolved functional defects MUST be addressed before feature acceptance.
- Test results MUST be documented as verification evidence.

**Rationale**: Verifying main, alternative, and exception scenarios against specification-derived acceptance criteria provides objective evidence that the implemented software fulfills its required behavior.

### V. Responsible AI-Assisted Development

- AI coding assistants MUST operate strictly within approved specifications, technical plans, and design constraints.
- All AI-generated code MUST be reviewed and validated by the developer.
- AI coding assistants MUST NOT make unauthorized changes to approved requirements or architectural decisions.
- Unclear or conflicting requirements MUST be clarified before affected functionality is implemented.
- AI-generated scientific content MUST be grounded in available source documents.
- The application MUST NOT present fabricated references or unsupported scientific findings as verified information.
- Generated scientific drafts MUST remain subject to human review and validation.

**Rationale**: Enforcing developer oversight in software construction and source grounding in scientific draft generation upholds both software engineering rigor and academic integrity.

## Development Constraints

- Telaah MUST function as an assistive application for scientific article draft preparation, not as a replacement for researchers.
- The application MUST preserve the researcher's responsibility for scientific interpretation, argumentation, and final content validation.
- Retrieval-Augmented Generation (RAG) MUST be positioned as a supporting application capability rather than the primary software development methodology.
- Research documents and user data MUST be handled securely.
- Credentials, API keys, and sensitive configuration MUST NOT be hardcoded or exposed.
- Technology stacks and detailed architectural decisions MUST be defined in the implementation plan unless explicitly established as project-wide constraints.
- Development activities MUST remain within the approved project scope; formal Requirements Traceability Matrices (RTM), bidirectional traceability procedures, and traceability coverage metrics MUST NOT be introduced unless explicitly approved.

## Development Workflow and Quality Gates

### Workflow Stages

All features within Telaah MUST follow an integrated workflow combining ICONIX Process artifacts with GitHub Spec Kit:

1. **Requirements Analysis**: Review and establish relevant ICONIX requirements artifacts (GUI Storyboard, Initial Domain Model, and Use Case Model) for the target feature.
2. **Specification**: Define the feature specification (`spec.md`) capturing functional requirements, use case scenarios, and verifiable acceptance criteria based on approved requirements and relevant artifacts.
3. **Analysis and Preliminary Design**: Perform robustness analysis to produce Robustness Diagrams and refine the Domain Model. Execute **Preliminary Design Review (PDR)** before proceeding to Detailed Design.
4. **Detailed Design**: Produce Sequence Diagrams and Class Diagrams based on the PDR-approved preliminary design. Execute **Critical Design Review (CDR)** before finalizing the implementation plan.
5. **Implementation Planning**: Finalize the technical implementation plan (`plan.md`) incorporating CDR-approved design artifacts and architectural decisions.
6. **Task Decomposition & Consistency Review**: Decompose the approved technical plan into actionable, ordered development tasks (`tasks.md`) and review consistency across `spec.md`, ICONIX artifacts, `plan.md`, and `tasks.md`.
7. **AI-Assisted Implementation**: Perform developer-supervised, AI-assisted implementation strictly based on approved development artifacts.
8. **Testing, Verification & Resolution**: Execute functional tests covering main, alternative, and exception scenarios, document test results as verification evidence, and resolve any identified inconsistencies before feature acceptance.

### Quality Gates

- **Specification Gate**: `spec.md` and relevant ICONIX requirements artifacts MUST be complete, unambiguous, free of unapproved scope additions, and approved by the developer before preliminary design begins.
- **Preliminary Design Review (PDR) Gate**: Executed at the end of Analysis and Preliminary Design. Robustness Diagrams, the Updated Domain Model, and Constitution compliance MUST be verified before proceeding to Detailed Design.
- **Critical Design Review (CDR) Gate**: Executed at the end of Detailed Design. Sequence Diagrams, Class Diagrams, consistency with PDR artifacts, and Constitution compliance MUST be verified before finalizing `plan.md` and decomposing tasks (`tasks.md`).
- **Implementation Gate**: Code changes MUST align with `tasks.md`, `plan.md`, and approved design artifacts, MUST pass developer code review, and MUST NOT introduce unauthorized behavioral or architectural changes.
- **Verification Gate**: All specification-derived functional tests MUST pass, test results MUST be documented as verification evidence, and Constitution compliance MUST be confirmed.

A feature MUST NOT be accepted until its implementation satisfies all approved functional requirements and applicable acceptance criteria.

## Governance

- **Authority**: This constitution MUST govern all software development activities within the Telaah project and supersedes ad-hoc practices or conflicting instructions.
- **Compliance**: Specifications, technical plans, tasks, and implementations MUST comply with this constitution. Constitution compliance MUST be reviewed during planning and feature verification.
- **Amendments**: Any amendment to this constitution MUST include documented justification, an impact assessment covering affected artifacts, and explicit developer approval.
- **Propagation**: Approved amendments MUST be reflected in affected development artifacts and dependent Spec Kit templates.
- **Versioning**: Constitution versioning MUST follow semantic versioning (`MAJOR.MINOR.PATCH`):
  - **MAJOR**: Incompatible restructuring, redefinition, or removal of Core Principles.
  - **MINOR**: Addition of new principles, constraints, or material expansion of workflow and governance rules.
  - **PATCH**: Clarifications, wording improvements, or non-semantic corrections.

**Version**: 2.0.1 | **Ratified**: 2026-09-16 | **Last Amended**: 2026-11-28

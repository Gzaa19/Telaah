# GUI Storyboard & Screen Navigation: [FEATURE NAME]

**Feature**: `[###-feature-name]`
**Main Use Case ID**: `UC-[XX]`
**Figma / Prototype Reference**: [Link or Frame IDs in Figma Prototype]
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3 & Ch. 4)

---

## 1. Screen Inventory

<!--
  Rosenberg Rule (Ch. 3, pp. 59-61 & Ch. 5, pp. 113-115):
  - Identify whole screens, pages, or dialogs (Boundary objects) that anchor the use cases.
  - Keep names consistent: Use Case scenario text and Robustness Diagrams MUST refer to these exact screen names.
  - Avoid modeling low-level widgets (individual buttons/checkboxes) as standalone screens.
-->

| Screen ID | Screen / Boundary Name | Figma Frame | Key Screen Elements | User Trigger / Outgoing Transition |
| --- | --- | --- | --- | --- |
| `SCR-01` | `[Screen 1 Name]` | `[Frame Name/ID]` | `[Primary inputs, list/table, action trigger]` | `[Action] -> SCR-02` |
| `SCR-02` | `[Screen 2 / Dialog Name]` | `[Frame Name/ID]` | `[Confirmation / result / feedback state]` | `[Confirm / Cancel] -> SCR-01` |

---

## 2. Screen Navigation Flow

```mermaid
flowchart LR
    SCR01["SCR-01: [Screen 1 Name]"] -->|"[User Action]"| SCR02["SCR-02: [Screen 2 Name]"]
    SCR02 -->|"[Success / Return]"| SCR01
    SCR02 -->|"[Alternate: Cancel / Validation Error]"| SCR01
```

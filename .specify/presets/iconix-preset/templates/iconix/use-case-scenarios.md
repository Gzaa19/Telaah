# Use Case Scenarios: [FEATURE NAME]

**Feature**: `[###-feature-name]`
**Diagram Reference**: [`./use-case.puml`](./use-case.puml)
**Vocabulary Sources**: [`./domain-model.mmd`](./domain-model.mmd) & [`./gui-storyboard.md`](./gui-storyboard.md)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3, Ch. 4 & Ch. 13)

---

<!--
  STRICT CANONICAL RULES:
  1. Model ONLY human actors (NO external system/API actors).
  2. Active Voice Event/Response Dialogue (Two-Paragraph Rule): user action followed immediately by system response.
  3. Explicitly reference exact screen names from `gui-storyboard.md` and domain nouns from `domain-model.mmd`.
  4. Use `<<include>>` and `<<extend>>` relationships consistent with `use-case.puml`.
  5. Disintermangling: NEVER mix passive-voice "MUST"/"HARUS" requirements into scenario text; keep FRs in `../spec.md`.
-->

## UC-[XX].1: [Sub-Use Case Title in Active Verb-Noun Format]

- **Actor**: `Peneliti`
- **UML Relations (`<<include>>` / `<<extend>>`)**: `[None / includes UC-YY / extends UC-ZZ]`
- **Referenced Screens**: `[SCR-01: Screen Name]`, `[SCR-02: Screen Name]`
- **Referenced Domain Objects**: `[DomainConceptA]`, `[DomainConceptB]`

### Basic Course (Sunny Day)

1. `Peneliti` membuka `[SCR-01: Screen Name]` dan mengirimkan `[DomainConceptA input]`. Sistem memvalidasi data `[DomainConceptA]`, memperbarui `[DomainConceptB]`, serta menampilkan hasilnya pada `[SCR-02: Screen Name]`.
2. `Peneliti` meninjau `[DomainConceptB]` pada `[SCR-02: Screen Name]` dan mengonfirmasi tindakan. Sistem menyimpan status `[DomainConceptB]` dan menampilkan konfirmasi pada `[SCR-02: Screen Name]`.

### Alternate Courses (Rainy Days)

- **A1 — Input Tidak Valid (pada Langkah 1)**: Apabila masukan `[DomainConceptA]` tidak lengkap atau melanggar aturan validasi, sistem menolak permintaan dan menampilkan umpan balik perbaikan pada `[SCR-01: Screen Name]`.
- **A2 — Data Tidak Ditemukan atau Gangguan Layanan (pada Langkah 1 atau 2)**: Apabila rekaman `[DomainConceptB]` tidak ditemukan atau terjadi kegagalan pemrosesan, sistem menampilkan status kosong atau pesan pemulihan yang jelas pada `[SCR-01: Screen Name]`.

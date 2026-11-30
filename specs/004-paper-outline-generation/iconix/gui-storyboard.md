# GUI Storyboard & Screen Navigation: Template-Based Paper Outline Generation

**Feature**: `004-paper-outline-generation`
**Main Use Case ID**: `UC-04` (`UC-04.1` s.d. `UC-04.5`)
**Design System Reference**: [DESIGN.md](file:///Users/gzaaa19/Telaah/DESIGN.md) (*Academic Editorial Canvas*)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3 & Ch. 4)

---

## 1. Screen Inventory

| Screen ID | Screen / Boundary Name | Key UI Elements | Next Screen / Action Trigger |
| --- | --- | --- | --- |
| `SCR-01` | Workspace Setup & Template Selection View | Dropdown dokumen riset utama (hanya status `indexed` aktif; lainnya *disabled* + tooltip), kartu templat `iciCos` (`template.docx`, `template.tex`, `outline-sections.yaml`), radio bahasa (`English — Academic IEEE style` / `Bahasa Indonesia`), tombol "Generate Outline" | Klik "Generate Outline" $\rightarrow$ `SCR-02` |
| `SCR-02` | Outline Generation Progress Modal | Stepper 6 tahap (`preparing` $\rightarrow$ `reading` $\rightarrow$ `generating` $\rightarrow$ `validating` $\rightarrow$ `ready` / `failed`), tombol "Coba Lagi" bila `failed` | Status `ready` $\rightarrow$ `SCR-03`; Berkas templat rusak/hilang $\rightarrow$ `SCR-05` |
| `SCR-03` | Academic Outline Editorial Canvas | **Kiri**: Pohon seksi templat (`Filled`, `Needs Input`, `Edited`, `Required`). **Tengah**: Editor sub-field seksi aktif, panduan templat, tombol "Regenerate Section". **Kanan**: Panel rujukan sumber (ID chunk, halaman, kutipan teks asli). **Header**: "Regenerate Entire Outline", "History & Versions", "Approve Outline" | Klik "History & Versions" $\rightarrow$ `SCR-04`; Klik "Regenerate" $\rightarrow$ modal konfirmasi (`SCR-02`); Klik "Approve Outline" $\rightarrow$ dialog konfirmasi persetujuan |
| `SCR-04` | Outline Version History Drawer | Daftar versi outline (`v1`, `v2`, ...), waktu pembuatan, label `Draft` / `Approved`, tombol "Pulihkan / Buka Versi Ini" | Pilih versi $\rightarrow$ muat pada `SCR-03` |
| `SCR-05` | Template Diagnostic & Error Modal | Rincian diagnostik berkas templat hilang/korup pada `backend/src/templates/<template_id>/` atau laporan aturan preseden saat struktur DOCX vs LaTeX berbeda | Klik "Tutup" $\rightarrow$ `SCR-01` |

---

## 2. Screen Navigation Flow

```mermaid
flowchart TD
    SCR01["SCR-01: Workspace Setup & Template Selection"] -->|"Pilih Dokumen Indexed & Bahasa -> Generate"| SCR02["SCR-02: Outline Generation Progress Modal"]
    SCR02 -->|"Status = ready"| SCR03["SCR-03: Academic Outline Editorial Canvas"]
    SCR02 -->|"Berkas Templat Hilang / Korup"| SCR05["SCR-05: Template Diagnostic & Error Modal"]
    SCR05 -->|"Tutup"| SCR01
    SCR02 -->|"LLM Timeout / Validasi Gagal"| SCR01
    SCR03 -->|"Edit Field Manual (Edited) / Approve Outline"| SCR03
    SCR03 -->|"Regenerate Section / Entire Outline"| SCR02
    SCR03 -->|"Klik 'History & Versions'"| SCR04["SCR-04: Outline Version History Drawer"]
    SCR04 -->|"Buka Versi"| SCR03
```

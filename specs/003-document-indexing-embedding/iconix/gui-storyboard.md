# GUI Storyboard & Screen Navigation: Document Indexing and Local Embedding

**Feature**: `003-document-indexing-embedding`
**Main Use Case ID**: `UC-03` (`UC-03a`, `UC-03b`, `UC-03c`)
**Design System Reference**: [DESIGN.md](file:///Users/gzaaa19/Telaah/DESIGN.md) (*Academic Editorial Canvas*)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3 & Ch. 4)

---

## 1. Screen Inventory

| Screen ID | Screen / Boundary Name | Key UI Elements | Next Screen / Action Trigger |
| --- | --- | --- | --- |
| `SCR-05` | Library / Daftar Dokumen (Extended) | Tabel dokumen terimpor dengan badge status indexing (`queued`, `cleaning`, `chunking`, `embedding`, `storing`, `indexed`, `failed`), jumlah chunk, tombol "Retry Indexing" saat `failed` | Klik baris dokumen $\rightarrow$ `SCR-06`; Klik "Retry Indexing" $\rightarrow$ ulangi pipeline `UC-03` |
| `SCR-06` | Indexing Detail Modal / Inspector | Metrik telemetri 2x2 (total chunk, model `intfloat/multilingual-e5-base`, dimensi `768`, checksum SHA-256), *progress stepper*, kartu uji *Similarity Search*, tombol "Re-index Dokumen" | Klik "Re-index Dokumen" $\rightarrow$ `SCR-07`; Kirim kueri uji $\rightarrow$ tampilkan hasil kemiripan |
| `SCR-07` | Konfirmasi Re-index Modal | Penjelasan bahwa versi indeks lama beserta chunk-nya diarsipkan (`archived`) untuk audit dan versi baru akan dibuat; tombol "Ya, Re-index" & "Batal" | Klik "Ya, Re-index" $\rightarrow$ arsipkan versi lama & jalankan pipeline baru (`SCR-05`); Klik "Batal" $\rightarrow$ `SCR-06` |

---

## 2. Visual Token Mapping (Academic Editorial Canvas)

- **Surfaces**: Kanvas pustaka `#FCF9F8`, sidebar `#F7F6F3`, modal `#FFFFFF`, pembatas hairline 1px `#E5E7EB`.
- **Typography**: `Newsreader` (judul layar/dokumen), `Inter` (kontrol & label), `JetBrains Mono` (jumlah chunk, nama model, dimensi `768`, fingerprint SHA-256).
- **Status Badges (`rounded-sm`, `@phosphor-icons/react`)**:
  - `indexed`: `#ECFDF5` / `#065F46` (`CheckCircle`)
  - `cleaning` / `chunking` / `embedding` / `storing`: `#EFF6FF` / `#1D4ED8` (`CircleNotch` berputar)
  - `queued`: `#F8FAFC` / `#64748B` (`Clock`)
  - `failed`: `#FEF2F2` / `#B91C1C` (`Warning` + tombol Ghost `ArrowClockwise`)

---

## 3. Screen Navigation Flow

```mermaid
flowchart TD
    UC02["UC-02 Event: document_id (extracted)"] -->|"Background pipeline"| SCR05["SCR-05: Library / Daftar Dokumen"]
    SCR05 -->|"Klik baris dokumen"| SCR06["SCR-06: Indexing Detail Modal"]
    SCR06 -->|"Klik 'Re-index Dokumen'"| SCR07["SCR-07: Konfirmasi Re-index Modal"]
    SCR07 -->|"Konfirmasi: arsipkan versi lama"| SCR05
    SCR07 -->|"Batal"| SCR06
    SCR05 -->|"Status = failed -> Klik 'Retry Indexing'"| SCR05
```

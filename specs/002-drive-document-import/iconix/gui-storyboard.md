# GUI Storyboard & Screen Navigation: Google Drive Connection and Document Import

**Feature**: `002-drive-document-import`
**Main Use Case ID**: `UC-02` (`UC-02a`, `UC-02b`)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3 & Ch. 4)

---

## 1. Screen Inventory

| Screen ID | Screen / Boundary Name | Key UI Elements | Next Screen / Action Trigger |
| --- | --- | --- | --- |
| `SCR-01` | Library / Daftar Dokumen | Tabel dokumen terimpor, status badge (`importing`, `extracting`, `extracted`, `failed`), tombol "Tambah Dokumen" | Klik "Tambah Dokumen" $\rightarrow$ `SCR-02` |
| `SCR-02` | Drive File Browser | Daftar berkas/folder Google Drive (nama, tipe, tanggal modifikasi), *breadcrumb* folder, kolom pencarian nama, filter berkas PDF & DOCX | Klik folder $\rightarrow$ masuk subfolder; Pilih berkas PDF/DOCX $\rightarrow$ `SCR-03`; Batal $\rightarrow$ `SCR-01` |
| `SCR-03` | Konfirmasi Import Modal | Pratinjau metadata berkas terpilih (nama, ukuran, tipe, tanggal modifikasi), peringatan duplikasi bila ada, tombol "Import Sekarang" & "Batal" | Klik "Import Sekarang" $\rightarrow$ `SCR-04`; Klik "Batal" $\rightarrow$ `SCR-02` |
| `SCR-04` | Progress Import & Ekstraksi | Indikator progres (`importing` $\rightarrow$ `extracting` $\rightarrow$ `extracted`), pesan galat ramah pengguna & tombol "Coba Lagi" bila `failed` | Selesai (`extracted`) $\rightarrow$ memicu `UC-03` & kembali ke `SCR-01`; Klik "Coba Lagi" $\rightarrow$ ulangi unduh & ekstraksi |

---

## 2. Screen Navigation Flow

```mermaid
flowchart TD
    SCR01["SCR-01: Library / Daftar Dokumen"] -->|"Klik 'Tambah Dokumen'"| SCR02["SCR-02: Drive File Browser"]
    SCR02 -->|"Pilih berkas PDF / DOCX"| SCR03["SCR-03: Konfirmasi Import Modal"]
    SCR02 -->|"Klik 'Batal'"| SCR01
    SCR03 -->|"Klik 'Import Sekarang'"| SCR04["SCR-04: Progress Import & Ekstraksi"]
    SCR03 -->|"Klik 'Batal'"| SCR02
    SCR04 -->|"Status = extracted (trigger UC-03)"| SCR01
    SCR04 -->|"Status = failed -> Klik 'Coba Lagi'"| SCR04
```

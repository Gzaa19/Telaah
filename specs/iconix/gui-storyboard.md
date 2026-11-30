# Integrated Project-Level GUI Storyboard — Aplikasi Telaah

**Sumber Rancangan**: Prototipe Antarmuka Figma & Sistem Desain [DESIGN.md](file:///Users/gzaaa19/Telaah/DESIGN.md) (*Academic Editorial Canvas*)
**Peran Metodologis**: Patokan penamaan layar (*Boundary*) lintas seluruh fitur (`UC-01` s.d. `UC-06`) sebelum spesifikasi per fitur (`spec.md`) disusun.

---

## 1. Inventaris Layar Menyeluruh Sistem Telaah

| Kode Layar Global | Nama Layar / Modal (*Boundary*) | Use Case Terkait | Fungsi Utama Antarmuka |
| --- | --- | --- | --- |
| `SYS-SCR-01` | Landing / Login View | `UC-01` | Halaman masuk publik dengan tombol "Login with Google" dan penjelasan izin baca terbatas Google Drive. |
| `SYS-SCR-02` | Google OAuth Consent & Drive Warning Modal | `UC-01`, `UC-02` | Persetujuan akun Google eksternal serta modal pemulihan apabila izin `drive.readonly` ditolak atau dicabut. |
| `SYS-SCR-03` | Main Workspace Dashboard & Document Library | `UC-01`, `UC-02`, `UC-03` | Ruang kerja utama peneliti yang menampilkan profil sesi, daftar dokumen penelitian, badge status ekstraksi & pengindeksan, serta tombol "Tambah Dokumen". |
| `SYS-SCR-04` | Drive File Browser, Import Confirm & Progress | `UC-02` | Penelusuran folder/pencarian berkas PDF & DOCX Google Drive, konfirmasi metadata/duplikasi, progres ekstraksi, dan aksi *Retry*. |
| `SYS-SCR-05` | Indexing Detail Inspector & Re-index Modal | `UC-03` | Panel telemetri indeks (`total_chunks`, model lokal, dimensi `768`, fingerprint), uji *Similarity Search*, dan konfirmasi pengarsipan *Re-index*. |
| `SYS-SCR-06` | Outline Setup, Progress & Template Diagnostic | `UC-04` | Pemilihan dokumen `indexed`, kartu templat ICICoS, pilihan bahasa, progres generasi 6 tahap, dan modal diagnostik berkas templat. |
| `SYS-SCR-07` | Academic Outline Editorial Canvas & Version History | `UC-04` | Kanvas 3 panel (pohon seksi templat, editor sub-field + regenerasi, panel rujukan *chunk*/halaman), riwayat versi, dan penguncian *Approve Outline*. |
| `SYS-SCR-08` | Section Draft Workspace & Source Citation Inspector | `UC-05` *(Direncanakan)* | Ruang kerja penulisan draf per bagian berbekal kerangka `Approved`, pemeriksaan kutipan terhadap *chunk* sumber, penanda `[NEEDS INPUT]`, penyuntingan langsung, dan regenerasi per subbab. |
| `SYS-SCR-09` | Manuscript Review & ICICoS Export View | `UC-06` *(Direncanakan)* | Pratinjau kelengkapan akhir seluruh bagian artikel, verifikasi pemenuhan format ICICoS, dan pengunduhan berkas naskah (DOCX / LaTeX). |

---

## 2. Alur Navigasi Antarmuka Tingkat Sistem

```mermaid
flowchart TD
    S01["SYS-SCR-01: Landing / Login View"] -->|"Login Google OAuth"| S02["SYS-SCR-02: OAuth Consent & Drive Warning"]
    S02 -->|"Sesi Aktif"| S03["SYS-SCR-03: Workspace Dashboard & Document Library"]
    S03 -->|"Tambah Dokumen Drive"| S04["SYS-SCR-04: Drive Browser, Confirm & Import Progress"]
    S04 -->|"Status = extracted -> auto trigger UC-03"| S03
    S03 -->|"Tinjau Indeks / Re-index"| S05["SYS-SCR-05: Indexing Detail & Similarity Test"]
    S05 --> S03
    S03 -->|"Mulai Penyusunan Kerangka (Dokumen Indexed)"| S06["SYS-SCR-06: Outline Setup, Progress & Diagnostic"]
    S06 -->|"Kerangka Siap Ditinjau"| S07["SYS-SCR-07: Academic Outline Editorial Canvas & Versions"]
    S07 -->|"Outline Approved -> Susun Draf Artikel"| S08["SYS-SCR-08: Section Draft Workspace & Source Inspector"]
    S08 -->|"Draf Terverifikasi Peneliti"| S09["SYS-SCR-09: Manuscript Finalization & ICICoS Export"]
    S03 -->|"Logout"| S01
```

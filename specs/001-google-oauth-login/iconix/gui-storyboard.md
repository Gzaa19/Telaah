# GUI Storyboard & Screen Navigation: Google OAuth Login & Drive Access Authorization

**Feature**: `001-google-oauth-login`
**Main Use Case ID**: `UC-01` (with session termination `UC-01b`)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3 & Ch. 4)

---

## 1. Screen Inventory

| Screen ID | Screen / Boundary Name | Key UI Elements | Next Screen / Action Trigger |
| --- | --- | --- | --- |
| `SCR-01` | Landing / Login View | Tombol "Login with Google", ringkasan manfaat aplikasi Telaah, penjelasan akses scope Google Drive (`drive.readonly`) | Klik "Login with Google" $\rightarrow$ `SCR-02` |
| `SCR-02` | Google OAuth Consent Screen (External) | Pemilihan akun Google, daftar izin scope (`openid`, `email`, `profile`, `drive.readonly`), tombol Allow / Cancel | Izin diberikan lengkap $\rightarrow$ `SCR-03`<br/>Batal $\rightarrow$ `SCR-01`<br/>Izin Drive ditolak $\rightarrow$ `SCR-04` |
| `SCR-03` | Main Workspace Dashboard | Header profil peneliti (nama, email, avatar), badge status koneksi Google Drive, tombol "Logout", navigasi pustaka dokumen | Klik "Logout" $\rightarrow$ `SCR-01`<br/>Token/akses dicabut eksternal $\rightarrow$ `SCR-04` |
| `SCR-04` | Drive Access Warning & Consent Recovery Modal | Pesan edukatif bahwa akses Google Drive ditolak/terputus, tombol "Hubungkan Ulang Google Drive", tombol "Lanjutkan Tanpa Drive" | Klik "Hubungkan Ulang" $\rightarrow$ `SCR-02`<br/>Klik "Lanjutkan Tanpa Drive" $\rightarrow$ `SCR-03` (mode terbatas) |

---

## 2. Screen Navigation Flow

```mermaid
flowchart TD
    SCR01["SCR-01: Landing / Login View"] -->|"Klik 'Login with Google'"| SCR02["SCR-02: Google OAuth Consent Screen"]
    SCR02 -->|"Izin Profil + Drive Diberikan"| SCR03["SCR-03: Main Workspace Dashboard"]
    SCR02 -->|"Consent Dibatalkan"| SCR01
    SCR02 -->|"Izin Drive Ditolak"| SCR04["SCR-04: Drive Access Warning Modal"]
    SCR04 -->|"Klik 'Hubungkan Ulang Google Drive'"| SCR02
    SCR04 -->|"Klik 'Lanjutkan Tanpa Drive'"| SCR03
    SCR03 -->|"Klik 'Logout'"| SCR01
    SCR03 -->|"Refresh Token Dicabut / Kedaluwarsa"| SCR04
```

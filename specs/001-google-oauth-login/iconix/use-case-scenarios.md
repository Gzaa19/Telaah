# Use Case Scenarios: Google OAuth Login & Drive Access Authorization

**Feature**: `001-google-oauth-login`
**Diagram Reference**: [`./use-case.puml`](./use-case.puml)
**Vocabulary Sources**: [`./domain-model.mmd`](./domain-model.mmd) & [`./gui-storyboard.md`](./gui-storyboard.md)
**Phase**: Requirements Analysis (Rosenberg & Stephens, Ch. 3, Ch. 4 & Ch. 13)

---

## UC-01.1: Authenticate via Google OAuth and Authorize Drive Access

- **Actor**: Peneliti
- **UML Relations**: Diperluas oleh pemulihan izin akses Drive (`<<extend>>` pada `SCR-04`)
- **Referenced Screens**: `SCR-01: Landing / Login View`, `SCR-02: Google OAuth Consent Screen`, `SCR-03: Main Workspace Dashboard`, `SCR-04: Drive Access Warning Modal`
- **Referenced Domain Objects**: `ResearcherAccount`, `OAuthCredential`, `UserSession`

### Basic Course (Sunny Day)

1. Peneliti membuka `SCR-01: Landing / Login View` dan menekan tombol "Login with Google". Sistem membentuk URL otorisasi OAuth beserta parameter *state* pengaman dan mengarahkan peramban peneliti ke `SCR-02: Google OAuth Consent Screen` untuk meminta izin profil dasar serta akses baca Google Drive (`drive.readonly`).
2. Peneliti memilih akun Google dan menyetujui permintaan izin pada `SCR-02: Google OAuth Consent Screen`. Google OAuth Server mengembalikan kode otorisasi dan *state* ke aplikasi; sistem memverifikasi *state*, menukar kode dengan pasangan token, mengenkripsi token ke dalam `OAuthCredential`, membuat atau memperbarui `ResearcherAccount`, menerbitkan `UserSession` aktif berdurasi 24 jam, lalu menampilkan `SCR-03: Main Workspace Dashboard` dengan status Google Drive terhubung.

### Alternate Courses (Rainy Days)

- **A1 — Peneliti Membatalkan Consent Google (pada Langkah 2)**: Apabila peneliti menekan tombol Cancel atau menutup `SCR-02: Google OAuth Consent Screen`, sistem menangkap pembatalan dari callback OAuth dan mengarahkan peneliti kembali ke `SCR-01: Landing / Login View` dengan pemberitahuan bahwa proses login dibatalkan.
- **A2 — Peneliti Menolak Izin Akses Google Drive (pada Langkah 2)**: Apabila peneliti menyetujui akses profil dasar tetapi menolak centang izin Google Drive, sistem tetap menyimpan `ResearcherAccount`, menandai status izin Drive tidak aktif pada `OAuthCredential`, menerbitkan `UserSession`, lalu menampilkan `SCR-04: Drive Access Warning Modal` agar peneliti dapat menghubungkan ulang Google Drive atau melanjutkan dalam mode terbatas.
- **A3 — Access Token Kedaluwarsa dan Refresh Token Dicabut (setelah Langkah 2)**: Apabila masa berlaku *access token* pada `OAuthCredential` habis saat sistem hendak mengakses layanan Drive, sistem menjalankan pembaruan token otomatis menggunakan *refresh token*; jika *refresh token* telah kedaluwarsa atau dicabut oleh peneliti melalui pengaturan akun Google, sistem menandai koneksi Drive terputus pada `OAuthCredential` dan menampilkan `SCR-04: Drive Access Warning Modal`.
- **A4 — Akun Google Baru Belum Terdaftar (pada Langkah 2)**: Apabila alamat email dari profil Google belum tercatat sebagai `ResearcherAccount`, sistem mendaftarkan entitas `ResearcherAccount` baru secara otomatis dan mengaitkannya dengan `OAuthCredential` serta `UserSession` yang baru dibuat.

---

## UC-01.2: Terminate Session (Logout)

- **Actor**: Peneliti
- **Referenced Screens**: `SCR-03: Main Workspace Dashboard`, `SCR-01: Landing / Login View`
- **Referenced Domain Objects**: `UserSession`

### Basic Course (Sunny Day)

1. Peneliti menekan tombol "Logout" pada header profil di `SCR-03: Main Workspace Dashboard`. Sistem menonaktifkan `UserSession` aktif milik peneliti, menghapus kuki sesi peramban, dan mengarahkan tampilan kembali ke `SCR-01: Landing / Login View`.

### Alternate Courses (Rainy Days)

- **A1 — Sesi Sudah Kedaluwarsa Saat Logout (pada Langkah 1)**: Apabila `UserSession` sudah tidak aktif atau kuki sesi tidak ditemukan, sistem tetap membersihkan kuki peramban dan mengarahkan peneliti secara aman ke `SCR-01: Landing / Login View` tanpa pesan galat teknis.

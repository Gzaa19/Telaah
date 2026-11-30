# Katalog Identifikasi Use Case Utama Menyeluruh — Aplikasi Telaah

**Sumber Penurunan**: Lane *Telaah* dan titik interaksi dengan lane *Peneliti* pada Diagram BPMN Proses Bisnis *To-Be* serta ketentuan templat konferensi internasional IEEE ICICoS
**Diagram Sistem**: [`./use-case.puml`](./use-case.puml) (PlantUML Hitam-Putih Monokrom, Aktor Manusia Tunggal `PENELITI`, Notasi `<<include>>` & `<<extend>>`)

---

## 1. Daftar Use Case Utama Tingkat Sistem (Hulu ke Hilir)

Setiap kelompok *use case* utama di bawah ini mewakili satu sasaran fungsional utuh dengan aktor tunggal **`PENELITI`** (tanpa memodelkan layanan/API eksternal sebagai aktor) dan menjadi satuan satu iterasi *Spec-Driven Development* (SDD) di bawah `specs/`:

| Kode UC | Nama Use Case Utama | Aktor | Relasi UML (`<<include>>` / `<<extend>>`) | Ringkasan Cakupan Layanan | Direktori Fitur (`specs/`) | Status Iterasi |
| --- | --- | --- | --- | --- | --- | --- |
| **`UC-01`** | **Autentikasi Google OAuth & Sesi Pengguna** | Peneliti | `LoginOAuth <.. Memulihkan Izin Drive : <<extend>>` | Login akun Google peneliti, permintaan izin `drive.readonly`, enkripsi token OAuth, penerbitan sesi lokal 24 jam, pemulihan penolakan/pencabutan izin Drive, dan *Logout*. | [`../001-google-oauth-login/`](../001-google-oauth-login/spec.md) | Selesai |
| **`UC-02`** | **Koneksi Google Drive & Impor Dokumen Penelitian** | Peneliti | `Menelusuri Drive <.. Mengimpor Dokumen : <<extend>>`<br/>`Mengimpor Dokumen <.. Mengulang Impor : <<extend>>`<br/>`Mengimpor Dokumen ..> Mengindeks Dokumen : <<include>>` | Penelusuran folder & pencarian berkas PDF/DOCX di Google Drive (`UC-02a`), konfirmasi impor & cek duplikasi, unduhan teralir, ekstraksi teks per halaman/seksi, *retry* gagal (`UC-02b`), dan pemicuan otomatis `UC-03`. | [`../002-drive-document-import/`](../002-drive-document-import/spec.md) | Selesai |
| **`UC-03`** | **Pengindeksan Dokumen & Embedding Lokal** | Peneliti | Di-`<<include>>` dari `UC-02`;<br/>`Memantau Indeks <.. Uji Kemiripan / Retry / Re-index : <<extend>>` | Pembersihan teks ekstraksi, pemotongan *chunk* + metadata halaman/seksi, pembuatan embedding lokal (`intfloat/multilingual-e5-base`, 768 dimensi), penyimpanan ke `pgvector`, pemantauan & uji kemiripan (`UC-03a`), *retry* (`UC-03b`), serta pengarsipan *re-index* (`UC-03c`). | [`../003-document-indexing-embedding/`](../003-document-indexing-embedding/spec.md) | Selesai |
| **`UC-04`** | **Penyusunan Kerangka Artikel Berbasis Templat ICICoS** | Peneliti | `Menyusun Kerangka <.. Diagnosis Templat / Sunting Kerangka : <<extend>>`<br/>`Sunting Kerangka <.. Regenerasi / Riwayat / Setujui : <<extend>>` | Pembacaan templat statis ICICoS (`docx`, `tex`, `outline-sections.yaml`), pengambilan *chunk* terarah per *sub-field*, sintesis kerangka berbantuan LLM dengan `[NEEDS INPUT]` & rujukan sumber (`UC-04.1`), penyuntingan (`UC-04.2`), regenerasi berproteksi editan (`UC-04.3`), persetujuan imutabel (`UC-04.4`), dan diagnosis templat (`UC-04.5`). | [`../004-paper-outline-generation/`](../004-paper-outline-generation/spec.md) | Tahap Implementasi |
| **`UC-05`** | **Penyusunan & Peninjauan Draf Artikel per Bagian** | Peneliti | `Menyusun Draf <.. Meninjau & Menyunting Draf : <<extend>>`<br/>`Meninjau & Menyunting Draf <.. Meregenerasi Bagian : <<extend>>` | Pembangkitan draf awal per subbab berdasarkan kerangka `Approved` dan pengambilan *chunk* relevan `UC-03`, penanda `[NEEDS INPUT]`, verifikasi kutipan ke berkas sumber, penyuntingan langsung, serta regenerasi per subbab. | `../005-section-rag-drafting/` *(Direncanakan)* | Belum Dimulai |
| **`UC-06`** | **Finalisasi & Ekspor Naskah ICICoS** | Peneliti | `Meninjau & Menyunting Draf <.. Memfinalisasi & Mengekspor Naskah : <<extend>>` | Pemeriksaan kelengkapan seluruh bagian wajib draf artikel terhadap ketentuan format ICICoS, penguncian draf akhir, dan ekspor naskah siap telaah (DOCX / LaTeX). | `../006-manuscript-export/` *(Direncanakan)* | Belum Dimulai |

---

## 2. Konvensi Pemodelan Use Case Tingkat Sistem & Fitur

1. **Aktor Manusia Tunggal**: Hanya pengguna manusia (`PENELITI`) yang dimodelkan sebagai `actor`. Komponen atau API eksternal (Google OAuth, Google Drive API, penyedia LLM) dimodelkan sebagai objek `boundary` pada *Robustness*/*Sequence Diagram*, bukan sebagai `actor`.
2. **Notasi Relasi UML Standar**: Menggunakan `<<include>>` (`Base ..> Included : <<include>>`) untuk perilaku yang selalu dieksekusi bersama *use case* dasar dan `<<extend>>` (`Base <.. Extension : <<extend>>`) untuk alur opsional, kondisional, atau tindak lanjut.
3. **Gaya Visual Hitam-Putih Akademik**: Seluruh berkas `.puml` menggunakan `skinparam monochrome true` dan `skinparam backgroundColor #FFFFFF` tanpa pewarnaan latar kotak.

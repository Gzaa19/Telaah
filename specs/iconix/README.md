# Integrated System-Wide ICONIX Models (`specs/iconix/`)

Folder ini menyimpan **artefak pemodelan ICONIX Process tingkat sistem secara menyeluruh** untuk aplikasi **Telaah**. Berbeda dari subfolder per fitur (`specs/001-.../iconix/`, `specs/002-.../iconix/`, dst.) yang memodelkan irisan satu *use case* utama beserta *Robustness Diagram* dan *Sequence Diagram*-nya, folder `specs/iconix/` menyatukan konteks keseluruhan sistem dalam dua kelompok siklus hidup:

---

## 1. Artefak Awalan & Patokan Sistem (*Upfront Baseline — Sebelum Iterasi Fitur*)

Disusun di tingkat proyek berdasarkan Analisis Proses Bisnis *To-Be* dan pedoman konferensi IEEE ICICoS sebelum iterasi SDD per fitur dimulai, serta menjadi acuan tunggal istilah, batas cakupan, dan penamaan layar bagi setiap `specs/00X-.../`:

| Artefak | Berkas | Format & Peran Metodologis |
| --- | --- | --- |
| **Identifikasi Use Case Menyeluruh** | [`./use-case-catalog.md`](./use-case-catalog.md) & [`./use-case.puml`](./use-case.puml) | Katalog dan diagram *Use Case* tingkat sistem dari hulu ke hilir (`UC-01` s.d. `UC-06`) beserta batas tanggung jawab agar antar-iterasi tidak tumpang tindih. |
| **GUI Storyboard Menyeluruh** | [`./gui-storyboard.md`](./gui-storyboard.md) | Peta layar menyeluruh aplikasi Telaah (rujukan prototipe Figma) yang menjangkarkan penamaan objek *Boundary* di seluruh fitur. |
| **Initial Domain Model Menyeluruh** | [`./domain-model.mmd`](./domain-model.mmd) | Mermaid `classDiagram` konsep domain seluruh sistem Telaah (**murni nama kelas + relasi `has-a` `o--` / asosiasi dasar, tanpa atribut, tanpa method, tanpa multiplisitas** — Rosenberg & Stephens, 2007, Bab 2). |

---

## 2. Artefak Konvergensi Struktur Sistem (*Cumulative & Finalized at Project End*)

Diselaraskan secara bertahap setiap kali suatu iterasi fitur lulus *review gate*, lalu **difinalisasi secara utuh pada akhir iterasi terakhir** sebagai representasi struktur akhir aplikasi Telaah (rujukan Subbab 4.4.2 laporan penelitian):

| Artefak | Berkas | Titik Pembaruan & Finalisasi |
| --- | --- | --- |
| **Updated Domain Model Menyeluruh** | [`./updated-domain-model.mmd`](./updated-domain-model.mmd) | Mermaid `classDiagram` seluruh entitas domain beserta **atribut** hasil *object discovery* lintas fitur (**tanpa method**). Diperbarui pasca-**PDR** dan difinalisasi penuh pada iterasi fitur terakhir. *(Saat ini: mencakup `UC-01` s.d. `UC-04` terintegrasi).* |
| **Class Diagram Menyeluruh** | [`./class-diagram.mmd`](./class-diagram.mmd) | Mermaid `classDiagram` terintegrasi yang memadukan seluruh kelas `<<boundary>>`, `<<control>>`, dan `<<entity>>` lintas modul beserta **atribut bertipe, method/operasi, dan multiplisitas**. Diperbarui pasca-**CDR** dan difinalisasi penuh setelah seluruh fitur selesai dirancang dan diimplementasikan. *(Saat ini: mencakup `UC-01` s.d. `UC-04` terintegrasi).* |

> **Catatan**: *Robustness Diagram* (`robustness.puml`) dan *Sequence Diagram* (`sequence.puml`) bersifat dinamis per *use case*, sehingga tetap disimpan di dalam masing-masing folder fitur (`specs/00X-[nama-fitur]/iconix/`).

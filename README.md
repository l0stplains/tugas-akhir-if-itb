# Evaluasi Pendekatan Integrasi Analisis Statis dan *Large Language Model* untuk Deteksi *Behavioral Breaking Changes* Antarversi Pustaka Perangkat Lunak

Tugas Akhir · Program Studi Teknik Informatika, Institut Teknologi Bandung

**Penulis:** Refki Alfarizi (13523002)\
**Pembimbing:** Dr. Satrio Adi Rukmono, S.T., M.T.

[Unduh proposal TA-I (PDF)](https://github.com/l0stplains/tugas-akhir-if-itb/releases/download/v0.1.0/proposal.pdf) · [Rilis v0.1.0](https://github.com/l0stplains/tugas-akhir-if-itb/releases/tag/v0.1.0) · Desember 2026

## Penelitian

Setelah pustaka diperbarui, sebuah API masih dapat dipanggil dengan cara yang sama, tetapi hasilnya dapat melanggar kontrak versi lama. Perubahan semacam ini disebut *behavioral breaking change*. Penyebabnya bisa berada di metode lain yang dipanggil oleh API tersebut.

Penelitian ini mengkaji sejauh mana analisis statis membantu *large language model* (LLM) mendeteksi pelanggaran kontrak tersebut. Eksperimen akan membandingkan empat pendekatan pada kasus yang sama.

| Pendekatan | Tanpa dukungan analisis statis | Dengan dukungan analisis statis |
| --- | --- | --- |
| Tanpa agen | LLM menilai kode API, perubahannya, dan informasi kontrak. | Program melengkapi konteks tersebut dengan kode yang dipilih berdasarkan hubungan pemanggilan. |
| Berbasis agen | Agen dapat mencari dan membaca kode. | Agen juga dapat menelusuri hubungan pemanggilan melalui alat analisis statis. |

Efektivitas deteksi akan diukur dengan *precision*, *recall*, dan F1. Perbandingan kedua cara integrasi analisis statis dengan LLM juga mencakup jumlah token dan waktu analisis.

## Dokumen

Proposal TA-I mencakup Bab I–IV, termasuk rancangan eksperimen dan rencana pelaksanaan. Laporan tugas akhir masih berupa draf.

Untuk mengompilasi dokumen dari direktori utama repositori, gunakan GNU Make dan TeX Live yang mencakup `latexmk`, `pdflatex`, BibTeX, serta dukungan bahasa Indonesia. Daftar paket untuk Ubuntu tersedia di [konfigurasi GitHub Actions](.github/workflows/build.yml).

| Perintah | Hasil |
| --- | --- |
| `make build-proposal` | Proposal TA-I di `dist/proposal.pdf` |
| `make build` | Draf laporan tugas akhir di `dist/thesis.pdf` |
| `make validate` | Pemeriksaan berkas LaTeX dengan ChkTeX |

## Template Credits

Menggunakan [templat LaTeX IF ITB](https://github.com/petrabarus/if-itb-latex) oleh Petra Novandi Barus.

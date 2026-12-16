# 🎨 Membuat Gambar Paper dengan Bantuan AI

Panduan ini menjelaskan satu cara membuat diagram paper (arsitektur, pipeline, alur verifikasi, dan sejenisnya) dengan bantuan *AI agent* seperti Claude Code. Cara ini adalah **alternatif dari [PaperBanana](https://github.com/dwzhu-pku/PaperBanana)**, *tool* berbasis AI yang sudah disebut di [Paper Writing Guide](paper_writing.md#12-figures-diagrams-and-captions).

Aturan umum tentang figure (format vektor, ukuran font, *layout* satu/dua kolom, caption, dan sumber gambar) sudah dibahas di Paper Writing Guide dan tidak diulang di sini. Panduan ini hanya membahas **alur kerjanya**: agent diarahkan oleh *skill* berisi aturan gaya figure paper riset, menggambar di Figma, lalu memindahkan hasilnya ke Overleaf.

## 📑 Daftar Isi

1. [Alur Kerja Singkat dan Bedanya dengan PaperBanana](#1-alur-kerja-singkat-dan-bedanya-dengan-paperbanana)
2. [Langkah 1: Pasang Skill `academic-figure-drawing`](#2-langkah-1-pasang-skill-academic-figure-drawing)
3. [Langkah 2: Sambungkan Agent ke Figma MCP Server](#3-langkah-2-sambungkan-agent-ke-figma-mcp-server)
4. [Langkah 3: Biarkan Agent Menggambar dan Memindahkan ke Overleaf](#4-langkah-3-biarkan-agent-menggambar-dan-memindahkan-ke-overleaf)
5. [Langkah 4: Periksa dan Tuning Ulang](#5-langkah-4-periksa-dan-tuning-ulang)
6. [Bagaimana Skill Ini Dibangun](#6-bagaimana-skill-ini-dibangun)
7. [Daftar Periksa](#7-daftar-periksa)

---

## 1. Alur Kerja Singkat dan Bedanya dengan PaperBanana

```
Skill academic-figure-drawing  →  Agent menggambar di Figma (via MCP)
        →  Ekspor PDF vektor  →  Masuk ke proyek Overleaf  →  Cek & tuning ulang
```

### Kapan memakai cara ini, kapan PaperBanana?

[PaperBanana](https://github.com/dwzhu-pku/PaperBanana) adalah *framework multi-agent* (Retriever, Planner, Stylist, Visualizer, Critic) yang membuat ilustrasi akademik dari teks *method section* dan caption. Ia mengambil contoh figure dari kumpulan referensi (PaperBananaBench), lalu menggambar dengan **model generasi gambar** (via API Gemini atau OpenRouter). Cara di panduan ini mirip dalam satu hal, yaitu sama-sama berbasis referensi, tetapi hasil akhirnya berbeda:

| | PaperBanana | Skill + Figma (panduan ini) |
| --- | --- | --- |
| Cara menggambar | Model generasi gambar menghasilkan gambar utuh | Agent menyusun kotak, panah, dan teks satu per satu di Figma |
| Hasil | Gambar raster (PNG, resolusi 1K/2K/4K) | File Figma yang bisa diedit, diekspor sebagai PDF vektor |
| Merevisi | Generate ulang, atau "Refine Image" yang mengedit gambar secara keseluruhan | Ubah bagian tertentu saja (geser kotak, ganti label, tambah padding), atau edit manual di Figma |
| Referensi gaya | Kumpulan figure bawaan (PaperBananaBench, fokus ilmu komputer) | Paper yang Anda pilih dan baca sendiri, bisa ditambah kapan saja |
| Kebutuhan | API key Gemini atau OpenRouter (berbayar sesuai pemakaian) | Agent (misalnya Claude Code) + akun Figma (ada limit MCP) |
| Cocok untuk | Draf cepat, eksplorasi beberapa kandidat tata letak sekaligus | Figure final yang teksnya harus tajam dan konsisten dengan figure lain di paper |

Keduanya bisa dipakai bersama: misalnya PaperBanana untuk menghasilkan beberapa kandidat tata letak, lalu kandidat terbaik dijadikan acuan bagi agent untuk menggambar ulang versi finalnya di Figma.

### Kenapa Figma?

Kenapa lewat Figma, bukan langsung LaTeX (TikZ) atau Mermaid? Dari pengalaman penulis, agent menghasilkan tata letak yang jauh lebih rapi ketika menggambar di Figma. Di TikZ, agent harus "menebak" koordinat tanpa melihat hasilnya, sehingga kotak sering bertumpuk dan panah menyilang. Mermaid lebih mudah, tetapi gayanya kaku dan tidak terlihat seperti figure paper. Di Figma, agent bisa mengambil *screenshot* hasil gambarnya sendiri lalu memperbaikinya.

Catatan: untuk **plot data** (bar chart, line plot, boxplot), tetap gunakan skrip (matplotlib, pgfplots). Figma hanya untuk diagram.

## 2. Langkah 1: Pasang Skill `academic-figure-drawing`

Skill ada di folder [`skills/academic-figure-drawing/`](../skills/academic-figure-drawing/) di repositori ini. Skill berisi:

- `SKILL.md`: aturan utama (jenis figure, palet warna, ukuran font, komposisi, caption, dan alur Figma ke Overleaf).
- `references/literature-survey.md`: ringkasan gaya figure dari paper referensi, termasuk contoh yang layak ditiru dan anti-pola.
- `evals/`: kasus uji untuk mengecek apakah skill bekerja sesuai harapan.

Untuk Claude Code, salin folder skill ke salah satu lokasi berikut:

```bash
# Untuk semua proyek Anda
cp -r skills/academic-figure-drawing ~/.claude/skills/

# Atau hanya untuk satu proyek paper
cp -r skills/academic-figure-drawing <proyek-paper>/.claude/skills/
```

Setelah terpasang, agent akan memakai skill ini secara otomatis ketika diminta membuat figure, diagram, atau arsitektur untuk paper. Anda juga bisa memintanya secara eksplisit, misalnya: *"Pakai skill academic-figure-drawing, buatkan figure overview sistem untuk Section III."*

**Tips:** beri agent konteks paper Anda (folder Overleaf atau file `.tex`). Skill meminta agent mengecek figure yang sudah ada supaya palet warna, bentuk kotak, dan gaya panah konsisten antar-figure.

## 3. Langkah 2: Sambungkan Agent ke Figma MCP Server

Agent butuh akses ke Figma melalui *Figma MCP server*. Untuk Claude Code:

```bash
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

Lalu jalankan `/mcp` di Claude Code untuk login ke akun Figma. Untuk agent lain, lihat [dokumentasi Figma MCP server](https://help.figma.com/hc/en-us/articles/32132100833559) tentang cara menyambungkannya.

> ⚠️ **Hati-hati dengan limit.** Sejauh pengetahuan penulis, Figma MCP server memiliki batas jumlah pemanggilan *tool*, dan batasnya bergantung pada jenis akun dan *seat* Figma Anda. Akun gratis bisa sangat cepat habis. Supaya hemat:
> - Tulis permintaan yang jelas sejak awal (pesan figure, komponen, alur) agar tidak banyak iterasi sia-sia.
> - Kumpulkan beberapa perbaikan dalam satu permintaan, jangan satu per satu.
> - Jika limit habis, rancang dulu struktur figure dalam teks, lalu lanjutkan menggambar ketika limit kembali.
>
> Cek batas terbaru di dokumentasi resmi Figma karena kebijakannya dapat berubah.

## 4. Langkah 3: Biarkan Agent Menggambar dan Memindahkan ke Overleaf

Setelah skill dan Figma MCP siap, biarkan agent mengerjakan seluruh alurnya:

1. **Jelaskan pesan figure.** Contoh: *"Figure ini menunjukkan alur request dari user melewati Planner, Tool Router, dan Verifier. Request yang ditolak kembali ke Planner."* Skill meminta pesan figure bisa ditulis dalam satu kalimat.
2. **Agent menggambar di Figma** dengan ukuran frame sesuai lebar cetak (misalnya IEEE satu kolom 252 px, dua kolom 516 px) dan teks 7–9 px, sesuai aturan di skill.
3. **Agent mengekspor figure sebagai PDF vektor**, bukan PNG, lalu menyimpannya ke folder figure proyek Overleaf (misalnya `figures/<nama>.pdf`).
4. **Agent memasang figure di LaTeX** lengkap dengan `\caption{}` dan `\label{}`.

Agar agent bisa memindahkan file sendiri ke Overleaf, proyek Overleaf perlu bisa diakses dari komputer Anda, misalnya:

- **Git/GitHub sync Overleaf**: *clone* proyek Overleaf ke lokal, agent menaruh file dan meng-*commit*, lalu Anda *push*/*sync*.
- **Salinan lokal**: jika tidak ada integrasi git, agent menyimpan PDF di folder lokal, lalu Anda unggah manual ke Overleaf.

Menyalin (*copy-paste*) gambar langsung dari Figma ke Overleaf tidak didukung. Selalu lewat file PDF.

## 5. Langkah 4: Periksa dan Tuning Ulang

Hasil iterasi pertama **hampir selalu belum pas**. Masalah yang sering muncul:

- Sisi gambar mepet atau terpotong oleh *container* luar (tidak ada *padding*).
- Teks keluar dari kotak atau bertumpuk dengan panah.
- Panah menyilang, atau loop tidak diberi label.
- Font terlalu kecil setelah figure dikecilkan dengan `width=\columnwidth`.
- Warna atau bentuk tidak konsisten dengan figure lain di paper.

Karena itu, **selalu lihat hasil akhirnya di PDF Overleaf**, bukan hanya di Figma, lalu minta agent memperbaiki secara spesifik. Contoh permintaan yang baik:

> *"Kotak Verifier terlalu mepet dengan border kanan, beri padding minimal 8 px. Label 'replan' tumpang tindih dengan panah, pindahkan ke atas panah."*

Ulangi sampai figure rapi. Biasanya butuh dua sampai empat iterasi. Ingat bahwa setiap iterasi memakai kuota Figma MCP (lihat [Langkah 2](#3-langkah-2-sambungkan-agent-ke-figma-mcp-server)).

## 6. Bagaimana Skill Ini Dibangun

Skill `academic-figure-drawing` tidak ditulis dari nol berdasarkan selera, tetapi dibangun dari paper referensi:

1. **Kumpulkan paper referensi.** Penulis mengumpulkan sekitar 20 paper (PDF) dari bidang yang relevan dengan riset (agent security, verifikasi, ZK), termasuk paper dari venue IEEE/ACM yang figure-nya dianggap bagus.
2. **Agent membaca dan menganalisis figure-nya.** Claude membaca setiap paper, melihat langsung halaman yang berisi figure, lalu mencatat pola yang berulang: palet warna, bentuk kotak, gaya panah, ukuran teks, penggunaan ikon, dan cara menulis caption. Hasil survei ini disimpan di [`references/literature-survey.md`](../skills/academic-figure-drawing/references/literature-survey.md).
3. **Pisahkan contoh baik dan buruk.** Dari survei terlihat dua kelompok gaya: paper riset venue (hemat warna, rapi, padat informasi) yang dijadikan acuan, serta paper survei/jurnal (warna jenuh, ikon kartun, infografis) yang banyak dijadikan contoh anti-pola.
4. **Rangkum menjadi aturan di `SKILL.md`.** Pola yang konsisten diubah menjadi aturan yang bisa diikuti agent, misalnya "ukuran teks efektif 7–9 pt" atau "merah hanya untuk blok, hijau hanya untuk aman".
5. **Uji dengan kasus nyata.** Folder `evals/` berisi contoh permintaan beserta kriteria penilaian untuk mengecek apakah agent yang memakai skill menghasilkan figure sesuai aturan.

### Mengembangkan skill sesuai kebutuhan Anda

Skill ini **tidak final** dan bisa dikembangkan sesuai kebutuhan. Gaya figure yang ada sekarang hanya mencerminkan paper yang dibaca penulis (agent security, verifikasi, ZK). Jika Anda membaca paper lain yang figure-nya bagus, minta agent meniru gayanya dan menambahkannya ke skill. Contoh permintaan:

> *"Baca figure di paper ini (lampirkan PDF), catat gaya diagramnya (palet, bentuk kotak, panah, ikon, caption), lalu tambahkan ke `references/literature-survey.md` dan perbarui aturan di `SKILL.md` jika ada pola baru."*

Beberapa ide pengembangan:

- **Tambah referensi dari bidang Anda.** Misalnya paper jaringan, sistem terdistribusi, atau *machine learning* dari venue target Anda.
- **Tambah jenis figure baru** yang belum dibahas, misalnya diagram *sequence*, topologi jaringan, atau arsitektur *hardware*.
- **Buat varian per venue**, misalnya gaya IEEE, ACM, atau USENIX, karena tiap venue punya kebiasaan figure yang sedikit berbeda.
- **Tambah kasus uji di `evals/`** setiap kali menambah aturan, agar perubahan bisa dicek.

Jika belum punya skill sama sekali, Anda bisa membuat skill serupa dari nol dengan cara yang sama: kumpulkan 20+ paper dari venue target, minta agent menyurvei figure-nya, lalu minta agent menyusun skill (misalnya dengan bantuan skill `skill-creator`). Semakin relevan paper referensinya dengan venue target, semakin cocok gaya figure yang dihasilkan.

Jika pengembangan Anda berguna untuk anggota lab lain, kirimkan *pull request* ke repositori ini. Cukup sertakan ringkasan gaya di `literature-survey.md`. **Jangan meng-*commit* file PDF paper** karena hak cipta tetap milik penerbit atau penulisnya.

## 7. Daftar Periksa

Daftar periksa umum untuk figure ada di [Paper Writing Guide](paper_writing.md#12-figures-diagrams-and-captions). Khusus alur kerja ini:

- [ ] Skill `academic-figure-drawing` sudah terpasang dan dipakai agent.
- [ ] Pesan figure bisa ditulis dalam satu kalimat sebelum agent mulai menggambar.
- [ ] Frame Figma seukuran lebar cetak target, dan figure diekspor sebagai PDF (bukan PNG).
- [ ] Figure sudah dilihat di PDF Overleaf, bukan hanya di Figma.
- [ ] Tidak ada sisi yang mepet ke border, teks yang keluar kotak, atau panah yang bertumpuk.
- [ ] Palet dan bentuk konsisten dengan figure lain di paper.

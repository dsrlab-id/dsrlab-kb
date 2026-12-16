---
name: academic-figure-drawing
description: Cara menggambar figure/diagram akademik (overview sistem, pipeline, lifecycle verifikasi, multi-panel, contoh kode, taksonomi, plot hasil) dengan gaya paper riset IEEE/ACM di bidang agent security, verifikasi, dan ZK. Pakai skill ini setiap kali user minta gambar, diagram, figure, arsitektur, pipeline, flowchart, ilustrasi, atau plot untuk paper, slide, atau laporan, termasuk kalau mau dibuat di Figma, TikZ, SVG, atau draw.io, kalau mau dipasang di Overleaf, atau kalau user minta figure terlihat "seperti paper" atau minta caption figure.
---

# Menggambar Figure Akademik

Tujuan: figure yang terbaca dalam 5 detik, tetap jelas saat dicetak
hitam-putih, dan caption-nya bisa dipahami tanpa membaca teks utama.

Aturan di sini diambil dari survei visual 19 paper di `literature/`. Ringkasan
per paper, contoh yang layak ditiru, dan anti-pola ada di
`references/literature-survey.md`. Baca file itu kalau butuh contoh konkret
untuk jenis figure tertentu.

**Acuan gaya:** ikuti paper riset venue (VIGIL, SkillSpec, SkillTrace,
ZKTorch, ChangeGuard, MAGE), bukan paper survei/jurnal yang penuh warna dan
infografis. Paper user (`overleaf/`, IEEEtran conference) termasuk kelompok
riset venue.

## Langkah kerja

1. **Tulis pesan figure dalam satu kalimat.** Contoh: "data mengalir dari mana
   ke mana" atau "bagian mana yang diverifikasi". Kalau perlu dua kalimat,
   pecah jadi dua figure atau jadikan multi-panel.
2. **Pilih jenis figure** dari tabel di bawah.
3. **Cek konvensi proyek dulu.** Kalau paper sudah punya figure (misal TikZ
   di `overleaf/bab/*.tex`), samakan palet, bentuk kotak, dan gaya panah.
   Konsistensi antar-figure lebih penting dari selera.
4. **Susun layout.** Alur kiri ke kanan (input di kiri, verdict di kanan),
   atau atas ke bawah untuk trajektori per langkah waktu.
5. **Pakai label pendek.** Kotak berisi 1-3 kata. Detail masuk caption atau
   teks.
6. **Render lalu lihat hasilnya.** Ekspor/render ke PNG, buka dengan Read,
   cari teks yang tumpang tindih, teks yang keluar kotak, panah tanpa kepala,
   dan teks yang terlalu kecil. Perbaiki, lalu render ulang.
7. **Jalankan daftar periksa** di bagian akhir.

## Jenis figure

| Jenis | Kapan | Pola dari literatur |
|---|---|---|
| **Overview** (Fig. 1/2) | Seluruh sistem | Lebar dua kolom (`figure*`, atas halaman). 2-4 tahap kiri ke kanan. Tiap tahap kontainer berjudul "1. Unified Graph Construction" / "Stage 1. Trace Extraction" (SkillSpec, SkillTrace, ZKTorch) |
| **Lifecycle / verifikasi** | Langkah berurutan dengan verdict | Kotak bernomor 1-4. Cabang aman hijau dan cabang blok merah. Witness/counterexample ditulis di cabang blok. Trust boundary pakai kontainer putus-putus berlabel "(untrusted)" (VIGIL Fig.2) |
| **Trajektori per waktu** | Agent multi-turn | Vertikal "Turn 0 ... Turn T". Kolom per komponen (eksekusi, memori, judge). Simbol $m_t$, $d_t$ di kotak (MAGE Fig.2/8) |
| **Multi-panel** | Satu sistem dari beberapa sudut | Panel (a), (b), (c) dengan judul pendek di atas panel. Caption merujuk tiap label (MAGE, VIGIL Fig.1, SkillSpec Fig.5) |
| **Contoh kode / diff** | Motivating example, case study | Monospace. Baris dihapus diberi highlight merah (`-`), baris ditambah hijau (`+`). Old/new bisa side-by-side. Label sudut kanan "SKILL.md" / "Script" (ChangeGuard, SkillSpec Fig.10, Partial Contracts) |
| **Example box** | Prompt atau trace contoh | Kotak dengan header strip abu bertuliskan judul "Example 1.1: ...", isi teks kecil, bagian penting digarisbawahi atau merah (MAGE) |
| **Taksonomi / tree** | Klasifikasi | Hitam-putih atau satu warna, garis siku, daftar item di bawah tiap cabang (SoK PETs, TRiSM Fig.7) |
| **Plot hasil** | Angka eksperimen | Lihat bagian "Plot hasil" di bawah |

## Palet

Paper riset di literatur memakai fill pucat dan satu warna aksen per arti.

| Arti | Hex (Figma/SVG) | TikZ (xcolor) |
|---|---|---|
| Proses utama | `#F2F2FF` s.d. `#DCEBF7` | `blue!5` s.d. `blue!12` |
| Input/output, artefak | `#EBEBEB` | `gray!8` |
| Komputasi berat / LLM / proving | `#FFEDD9` | `orange!15` |
| Transformasi / aman / lolos | `#EBF5EB` | `green!8` |
| Baseline / blok / bahaya | `#FFF2F2` | `red!5` |
| Garis aman (aksen) | `#2E7D32` | `green!50!black` |
| Garis blok (aksen) | `#C62828` | `red!70!black` |
| Garis dan teks | `#222` / `#555` | `black` / `gray!60!black` |

- Satu arti, satu warna, konsisten di semua figure dalam satu paper.
- Merah dan hijau hanya untuk blok dan aman. Jangan dipakai untuk dekorasi.
- Bedakan juga dengan bentuk, garis, atau posisi supaya tetap terbaca
  hitam-putih.

## Tipografi dan ukuran

- Ukuran teks efektif di PDF akhir 7-9 pt. Jangan pernah di bawah 6 pt.
  ZK-Flex dan diagram mind map adalah contoh teks yang tidak terbaca.
- `\resizebox{\textwidth}` dan `width=` mengubah ukuran font. Kalau gambar
  asli lebih lebar dari target, teks ikut mengecil. Gambar sedekat mungkin
  dengan ukuran cetak.
- Sans-serif (Helvetica/Arial) di Figma/SVG. Di TikZ, font dokumen (serif)
  juga lazim (VIGIL, TRiSM Fig.7). Pilih satu dan konsisten.
- Nama kode, file, dan fungsi pakai monospace (`SKILL.md`, `main()`).
- Notasi matematika di figure harus sama persis dengan teks paper ($m_t$,
  $\mathcal{J}$, $\mathrm{sim}$), ditulis miring seperti LaTeX.
- Judul tahap dibuat tebal. Sub-label di bawahnya lebih kecil dan abu-abu
  (gaya `\scriptsize` / `[LLM: 1]` di paper user).

## Komposisi

- Kotak bersudut membulat, garis tipis 0.75-1 pt. Kontainer grup pakai garis
  putus-putus dengan judul di kiri atas.
- Pipeline kecil maksimal sekitar 8 kotak. Overview boleh lebih padat asal
  dikelompokkan, dengan tiap kontainer maksimal sekitar 6 elemen.
- Semua panah punya arah. Panah balik (loop) diberi label kecil, misalnya
  "replan" atau "repeat k times".
- Angka langkah (1., 2., 3.) dipasang di kotak atau judul tahap kalau ada
  urutan.
- Ikon boleh dipakai: satu set flat garis tipis satu warna, ukuran seragam,
  satu per komponen, selalu dengan label teks (SkillTrace, ZKTorch). Jangan
  pakai ikon kartun, glossy, robot, foto, atau gambar AI.
- Kalau warna atau bentuk mewakili kategori, beri legenda kecil di pojok
  (SkillSpec, ZK-Flex).
- Teks anotasi di luar kotak ditulis miring kecil abu-abu (ZK training
  verification, VIGIL Fig.7).

## Plot hasil

Untuk aturan chart yang lengkap, pakai skill `dataviz`. Pola yang terlihat
di literatur:
- Bar chart dengan nilai di atas bar (ChangeGuard). Boxplot untuk distribusi.
- Hasil yang dibandingkan disusun multi-panel (a)(b)(c) sejajar dengan
  legenda bersama di atas (Skillsets, MAGE training dynamics).
- Line plot dengan marker. Dual y-axis hanya kalau dua metrik memang
  berbagi sumbu x (MAGE Fig.4).
- Tidak ada judul di dalam plot, karena judul adalah tugas caption. Tidak
  ada latar gelap, tidak ada pie/donut untuk sedikit kategori.
- Di paper user, plot dibuat dengan pgfplots dari skrip
  (`figures/cost_per_skill.tex` dihasilkan `data/build_cost_figure.py`).
  Ikuti jalur itu, jangan gambar plot di Figma.

## Caption

- Format IEEE: LaTeX membuat "Fig. N.". Caption ditulis di `\caption{}`,
  bukan di dalam gambar.
- Figure kecil cukup satu kalimat. Overview: kalimat pertama berupa judul,
  lalu 1-2 kalimat alur (SkillTrace Fig.1, MAGE Fig.2). Multi-panel: sebut
  "(a) ..., (b) ...".
- Caption harus bisa dipahami tanpa teks utama. Istilahnya sama persis
  dengan istilah di paper.

## Alur Figma ke Overleaf

Figma cocok untuk diagram (overview, lifecycle, multi-panel ikon). Untuk
plot data, pakai pgfplots/matplotlib.

1. Buat frame seukuran cetak. Ekspor PDF Figma memetakan 1 px ke 1 pt.
   IEEE: satu kolom 252 px (3.5 in), dua kolom 516 px (7.16 in). Tinggi
   biasanya 120-260 px.
2. Teks di frame 7-9 px. Itu sama dengan 7-9 pt di paper.
3. Pakai palet hex di atas supaya sama dengan figure TikZ yang sudah ada.
4. Ekspor frame sebagai **PDF** (vektor, bukan PNG). Simpan ke
   `overleaf/figures/<nama>.pdf`, lalu unggah ke Overleaf atau sinkronkan
   lewat git.
5. Pasang di LaTeX:
   ```latex
   \begin{figure*}[t]  % figure* = dua kolom; figure = satu kolom
     \centering
     \includegraphics[width=\textwidth]{figures/<nama>.pdf}
     \caption{...}
     \label{fig:<nama>}
   \end{figure*}
   ```
   Untuk satu kolom: `figure` dan `width=\columnwidth`.
6. "Copas" langsung dari Figma ke Overleaf tidak didukung. Selalu lewat
   file PDF.

### Tool Figma MCP

- Diagram di FigJam: muat skill `figma-generate-diagram`, lalu panggil
  `generate_diagram`.
- Desain di file Figma: `create_new_file` (kalau perlu), lalu
  `create_session`. Muat skill `figma-use`, lalu `use_figma`.
- Setelah selesai, `get_screenshot` dan lihat hasilnya (langkah 6).

## Kalau output SVG atau TikZ

- **SVG:** caption jangan ditaruh di dalam SVG. Kepala panah digambar
  eksplisit dengan `<polygon>`, karena sebagian renderer mengabaikan
  `<marker>`. Lebar teks kira-kira jumlah karakter × 0.55 × font-size,
  ditambah padding 8 px. Konversi dengan
  `rsvg-convert -f pdf -o fig.pdf fig.svg`, render cek pakai
  `convert -density 150 fig.svg out.png`.
- **TikZ:** definisikan style di awal (`box`, `io`, `base`) seperti paper
  user. Panah `>={Stealth[round]}`. Render cek dengan
  `pdflatex` + `pdftoppm -r 120 -png`.

## Slide

Font minimal 18 px pada kanvas 1280×720, detail dikurangi, dan tidak ada
caption "Fig. N.". Gaya warna tetap mengikuti palet di atas.

## Daftar periksa

- [ ] Pesan figure bisa ditulis dalam satu kalimat.
- [ ] Palet dan bentuk sama dengan figure lain di paper.
- [ ] Teks efektif ≥ 7 pt di PDF akhir. Tidak ada teks yang tumpang tindih
      atau keluar kotak.
- [ ] Semua panah punya arah dan kepala. Loop diberi label.
- [ ] Merah hanya untuk blok, hijau hanya untuk aman. Terbaca hitam-putih.
- [ ] Notasi dan istilah sama persis dengan teks paper.
- [ ] Ikon (kalau ada) dari satu set flat, berlabel, tanpa kartun atau foto.
- [ ] Caption di `\caption{}`, bukan di gambar, dan berdiri sendiri.
- [ ] Diekspor sebagai PDF vektor, dan ukuran frame sama dengan lebar target.
- [ ] Sudah dirender dan dilihat sebelum diserahkan.

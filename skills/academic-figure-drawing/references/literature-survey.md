# Survei figure di `literature/`

Dilihat langsung (render halaman), 2026-12-05. 19 paper, 82+ halaman figure.
SS-ZKR dan ZK-SR117 tidak punya figure (tabel saja). CV/cover letter diabaikan.

## Dua kelompok gaya

**A. Paper riset venue (IEEE/ACM conf, arXiv preprint): CONTOH YANG DIIKUTI**
VIGIL, SkillSpec, SkillTrace, ZKTorch, ChangeGuard, MAGE, Partial Contracts,
ZK training verification, ZK-Flex, Certified-but-Private, SoK PETs.
Ciri: hemat warna, fill pucat, garis tipis, figure padat informasi tapi rapi,
notasi sama dengan teks.

**B. Survei/jurnal (Springer, MDPI Algorithms, AI Open, IEEE Access survey)**
01 From-threat-to-trust, 02 Research landscape, 05 TRiSM, 03 Agentic security.
Ciri: warna jenuh, ikon kartun/robot, infografis, mind map, chart Excel dengan
latar navy, kadang gambar hasil AI. Banyak contoh buruk (lihat Anti-pola).

## Katalog per paper

| Paper | Figure penting | Pola yang layak ditiru |
|---|---|---|
| VIGIL | Fig.2 lifecycle, Fig.3 framework, Fig.1 multi-panel, Fig.7 error boundary | Abu-abu dominan; merah muda = block, hijau = safe; kontainer putus-putus "agent workflow (untrusted)"; label sisi vertikal (VIGIL); simbol matematika di kotak; panel (a)(b)(c); "Takeaway" box dengan border |
| SkillSpec | Fig.4 overview 3 tahap, Fig.2 heatmap+line, Fig.3 spec contoh, Fig.5 4 panel visibility, Fig.10 case study kode | Header tahap "1. Unified Graph Construction" di atas kontainer; legenda kecil (Structural/Operation node, Contain/Dependency edge); kode dengan baris highlight merah; label "SKILL.md"/"Script" pojok kanan |
| SkillTrace | Fig.1 at a glance, Fig.2 SOG, Fig.3 radar | Kotak tahap dengan header abu "Stage 1. Trace Extraction"; tiap trace kotak berwarna pucat beda (oranye/biru/hijau) + ikon kecil + rumus skor; output "Audit Report" dengan ikon dokumen |
| ZKTorch | Fig.1 arsitektur, Fig.2 graf transformasi | Empat kontainer berwarna pucat (biru, hijau, oranye, abu) dengan judul besar; kotak kecil kuning untuk operator; ikon garis tipis; centang/silang di Verifier |
| ChangeGuard | Fig.2 overview, Fig.1/4/6 code diff, Fig.5/7 plot | Overview minimalis: 2 kotak biru solid muda + panel kode; diff kode dengan baris merah (-) hijau (+); bar chart dengan nilai di atas bar; boxplot; subcaption (a)(b)(c) |
| MAGE | Fig.2 arsitektur 3 panel, Fig.4/6/7 plot, Fig.8/9 trace, Example box | Panel (a)(b)(c) dengan judul; trajektori vertikal "Turn 0..T"; simbol $m_t$, $d_t$ di kotak; dual y-axis line plot dengan marker; 4 subplot training dynamics sejajar; Example box tcolorbox header abu |
| Partial Contracts | Fig.1 kode old/new, Fig.2-4 bar | Kode side-by-side monospace dengan highlight; bar chart warna matplotlib default + judul di dalam plot (kurang ideal) |
| ZK training verif. | Fig.1 protokol, Fig.2 proof gen | Kontainer membulat biru/hijau/oranye pucat bernomor "1. Pre-commit", "2.A Training", "3. Proof"; kotak monospace kecil untuk komitmen $R(\cdot)$; anotasi teks miring di luar kotak |
| ZK-Flex | Fig.4 framework, Fig.2/8 plot | Diagram hardware padat; label langkah biru miring "Step 1: ..."; legenda kotak; plot multi-panel dengan header strip biru. Teks terlalu kecil (anti-pola) |
| Certified-but-Private | Fig.1 relaksasi ReLU/tanh | Plot fungsi bersih: hitam solid + hijau/merah putus-putus, area abu, legenda kiri atas |
| SoK PETs | Fig.1 fase ML, Fig.2 tree | Line-art hitam tanpa fill; tree taksonomi hitam-putih dengan garis siku |
| Skillsets on Chain | Fig.1-3 arsitektur, Fig.5-9 hasil | Diagram sangat padat dengan banyak ikon dan foto (terlalu ramai); hasil 3 panel (a)(b)(c) log-scale stacked bar dengan legenda bersama di atas (bagus) |
| 03 IEEE Access security | Fig.1 arsitektur, Fig.2 taksonomi, Fig.3-9 skenario serangan | Skenario: ikon User/Attacker/Agent + bubble pesan merah muda/biru, label "Blocked" merah; taksonomi tree horizontal dengan daun hijau dan konektor lengkung |
| 01 Threat-to-trust | Fig.5 layer x risk, Fig.7 risk matrix, Fig.2 proses | Tabel-figure 3 kolom (Layers/Purpose/Risks) dengan header berwarna; heat matrix L/M/H/C |
| 05 TRiSM | Fig.7 taksonomi, Fig.11 layer, Fig.8-10 infografis | Fig.7/11 polos serif rapi; Fig.8-10 infografis ikon glossy (anti-pola untuk paper riset) |
| 02 Research landscape | Fig.1-8 chart, Fig.4 mind map | Hampir semua anti-pola: latar navy, donut chart, mind map teks tak terbaca, banner warna |

## Anti-pola yang terlihat

- Teks lebih kecil dari ~6 pt setelah figure diskalakan (ZK-Flex, 02 mind map, Skillsets).
- Latar gelap/navy di chart, donut/pie untuk 4 kategori (02).
- Infografis ikon glossy atau gambar AI-generated (05 Fig.8-10).
- Judul chart di dalam plot yang mengulang caption (Partial Contracts, 02).
- Terlalu banyak ikon dan foto dalam satu diagram (Skillsets Fig.8).
- Warna dipakai tanpa makna, tiap kotak beda warna (01 Fig.6).

---
tags: [academic-figure-drawing]
max_turns: 25
timeout_seconds: 900
allowed_tools: [Read, Write, Edit, Bash, Skill]
---

Buat figure untuk paper gue soal verifikasi skill agent. Alurnya: 1) parse SKILL.md dan script jadi graph, 2) ground policy ke fakta trace, 3) SMT check, 4) kalau aman dieksekusi, kalau tidak diblok dan keluar counterexample. Mau tampilan step bernomor, jalur aman hijau, jalur blok merah. Simpan sebagai outputs/figure.svg dengan caption.

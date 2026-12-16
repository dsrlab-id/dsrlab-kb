---
tags: [academic-figure-drawing]
max_turns: 25
timeout_seconds: 900
allowed_tools: [Read, Write, Edit, Bash, Skill]
---

Gue lagi nulis paper IEEE 2 kolom. Tolong gambarin figure arsitektur sistem agent ini: Planner bikin plan dan kirim ke Tool Router. Tool Router kirim tiap langkah ke Sandbox Executor. Hasil Sandbox dicek Verifier. Kalau Verifier nolak, balik ke Planner untuk replan. Kalau lolos, hasil dikirim ke User. Output SVG, simpan ke outputs/figure.svg, plus caption-nya.

# 🎓 Panduan Menulis Naskah Skripsi, Tesis, dan Disertasi

Panduan ini merangkum praktik baik (*best practice*) yang sering muncul saat bimbingan di DSR Lab. Gunakan panduan ini sebagai pelengkap pedoman resmi universitas. Jika ada perbedaan, pedoman resmi universitas yang berlaku.

## 📑 Daftar Isi

1. [Prinsip Utama: Benang Merah](#1-prinsip-utama-benang-merah)
2. [Intisari (Abstrak)](#2-intisari-abstrak)
3. [Pendahuluan](#3-pendahuluan)
4. [Rumusan Masalah dan Tujuan](#4-rumusan-masalah-dan-tujuan)
5. [Hipotesis](#5-hipotesis)
6. [Hasil dan Pembahasan](#6-hasil-dan-pembahasan)
7. [Kesimpulan dan Saran](#7-kesimpulan-dan-saran)
8. [Gambar](#8-gambar)
9. [Gaya Bahasa Ilmiah](#9-gaya-bahasa-ilmiah)
10. [Alat Bantu: Manajemen Referensi dan AI](#10-alat-bantu-manajemen-referensi-dan-ai)
11. [Daftar Periksa Sebelum Mengumpulkan Naskah](#11-daftar-periksa-sebelum-mengumpulkan-naskah)

---

## 1. Prinsip Utama: Benang Merah

Naskah yang baik punya **benang merah** yang jelas dari awal sampai akhir:

```
Rumusan Masalah  ──►  Tujuan  ──►  Kesimpulan
     (1)                (1)            (1)
     (2)                (2)            (2)
     (3)                (3)            (3)
```

- Setiap poin rumusan masalah punya **tepat satu** poin tujuan yang menjawabnya (pemetaan 1-1).
- Setiap poin tujuan punya **tepat satu** poin kesimpulan yang menyimpulkan hasilnya.
- Jika ada 3 rumusan masalah, berarti ada 3 tujuan dan 3 poin kesimpulan.

> 💡 Setiap kali rumusan masalah atau tujuan diperbaiki, periksa juga kesimpulan supaya ketiganya tetap selaras.

## 2. Intisari (Abstrak)

Intisari adalah versi singkat dari seluruh naskah. Gunakan struktur berikut:


| Bagian                 | Panjang     | Isi                                                                                                             |
| ---------------------- | ----------- | --------------------------------------------------------------------------------------------------------------- |
| **Masalah**            | 1–2 kalimat | Masalah yang diangkat dan mengapa penting.                                                                      |
| **Upaya terkini**      | 1 kalimat   | Apa yang sudah dilakukan penelitian sebelumnya dan apa yang masih kurang. Sering diawali dengan *"Namun, ..."*. |
| **Usulan atau metode** | 2–3 kalimat | Apa yang diusulkan dan bagaimana cara kerjanya.                                                                 |
| **Hasil**              | 2–3 kalimat | Hasil utama, sebisa mungkin dengan angka (misalnya *"menurunkan latensi sebesar 35%"*).                         |


Tulis intisari paling akhir, setelah isi naskah sudah stabil.

## 3. Pendahuluan

Susun latar belakang dari yang umum ke yang khusus, seperti corong:


| No  | Bagian                      | Isi                                                                                |
| --- | --------------------------- | ---------------------------------------------------------------------------------- |
| 1   | **Konteks umum**            | Gambaran singkat bidang atau domain penelitian agar pembaca memahami situasinya.   |
| 2   | **Masalah teknis**          | Permasalahan teknis spesifik yang muncul dari konteks tersebut.                    |
| 3   | **State of the art (SOTA)** | Uraian penelitian terkini yang relevan, dengan rujukan ke makalah-makalah terbaru. |
| 4   | **Celah penelitian**        | Apa yang masih kurang atau masih bisa ditingkatkan dari SOTA.                      |
| 5   | **Usulan**                  | Apa yang diusulkan dalam penelitian Anda untuk mengisi celah tersebut.             |


Pembaca seharusnya bisa langsung memahami **mengapa** penelitian Anda perlu dilakukan setelah membaca bagian ini.

## 4. Rumusan Masalah dan Tujuan

- **Tulis rumusan masalah sebagai kalimat berita (pernyataan), bukan kalimat tanya.**
  
  | ❌ Kurang tepat                                                         | ✅ Lebih tepat                                                                                                                                                                                                        |
  | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | Bagaimana cara meningkatkan akurasi deteksi intrusi pada jaringan IoT? | Akurasi deteksi intrusi pada jaringan IoT masih rendah karena keterbatasan sumber daya perangkat, sehingga serangan dapat lolos tanpa terdeteksi dan membahayakan layanan kritis yang bergantung pada perangkat IoT. |
  
- **Rumusan masalah yang baik memuat tiga unsur:**
  1. **Masalah**: kondisi yang belum ideal (contoh: *akurasi deteksi intrusi masih rendah*).
  2. **Penyebab**: mengapa kondisi tersebut terjadi (contoh: *karena keterbatasan sumber daya perangkat*).
  3. **Urgensi**: dampak jika masalah tidak diselesaikan (contoh: *sehingga serangan dapat lolos tanpa terdeteksi dan membahayakan layanan kritis*).
- **Pastikan tujuan dipetakan 1-1 dengan rumusan masalah** (lihat [Bagian 1](#1-prinsip-utama-benang-merah)).

## 5. Hipotesis

Hipotesis adalah bagian dari metode ilmiah, jadi **Anda wajib memahami** hipotesis penelitian Anda. Namun, hipotesis **tidak wajib dituliskan dan diuji secara formal** di dalam naskah.

## 6. Hasil dan Pembahasan

Hasil dan pembahasan boleh berada dalam satu bab, tetapi pisahkan keduanya dalam subbab atau paragraf yang berbeda:

- **Hasil:** laporkan apa yang diamati, misalnya angka, tabel, dan grafik hasil pengujian.
- **Pembahasan:** jelaskan **mengapa** hasil tersebut terjadi dan **apa artinya** terhadap rumusan masalah.

Awali dengan temuan utama, lalu tunjukkan buktinya. *"Metode yang diusulkan menurunkan latensi sebesar 35% dibandingkan metode X (Gambar 4.3)"* lebih baik daripada *"Gambar 4.3 menunjukkan hasil pengujian latensi."* Jika ada hasil yang tidak sesuai harapan, bahas penyebabnya, jangan disembunyikan.

## 7. Kesimpulan dan Saran

### Kesimpulan

- Kesimpulan berisi simpulan untuk **masing-masing** poin rumusan masalah dan tujuan.
- Jumlah poin kesimpulan sama dengan jumlah poin tujuan.

### Saran

- Saran berisi uraian pengembangan yang dapat dilakukan **di luar batasan masalah** penelitian Anda.
- Hindari saran yang terlalu umum, misalnya "penelitian dapat dikembangkan lebih lanjut". Sebutkan apa yang bisa dikembangkan dan mengapa.

## 8. Gambar

- **Sumber:** Jika gambar diambil atau diadaptasi dari sumber lain, **wajib** mencantumkan rujukan. Gambar buatan sendiri tidak perlu rujukan.
- **Ukuran:** Hindari gambar yang terlalu besar. Sesuaikan ukurannya agar proporsi halaman tetap terjaga dan teks di dalam gambar tetap terbaca.
- **Keterangan gambar (*caption*):** Tulis keterangan yang dapat dipahami tanpa harus membaca teks di sekitarnya, dan sampaikan poin utamanya, bukan hanya apa yang digambarkan.
  
  | ❌ Kurang informatif        | ✅ Lebih informatif                                                                                               |
  | -------------------------- | ---------------------------------------------------------------------------------------------------------------- |
  | Gambar 4.3 Grafik latensi. | Gambar 4.3 Latensi pada beban yang meningkat. Metode yang diusulkan tetap di bawah 100 ms hingga 1.000 pengguna. |
  

## 9. Gaya Bahasa Ilmiah

- **Tulis dengan jelas, tidak ambigu, dan sederhana.** Berbeda dengan novel atau cerita, tulisan ilmiah tidak memerlukan kalimat berbunga-bunga. Satu kalimat sebaiknya menyampaikan satu gagasan.
- Lain halnya dengan gaya bahasa penulisan artikel ilmiah berbahasa Inggris, gaya bahasa penulisan ilmiah berbahasa Indonesia biasanya  **tidak menggunakan sudut pandang orang pertama.** Hindari "saya", "kami", atau "kita". Gunakan kalimat pasif atau sudut pandang netral. 
  
  | ❌ Kurang tepat                              | ✅ Lebih tepat                              |
  | ------------------------------------------- | ------------------------------------------ |
  | Saya menggunakan dataset X untuk pengujian. | Pengujian dilakukan menggunakan dataset X. |
  
- **Hati-hati dengan frasa "penelitian ini".** Frasa ini sering ambigu karena bisa merujuk pada penelitian Anda atau pada penelitian lain yang baru saja dibahas. Gunakan rujukan yang lebih eksplisit, misalnya "penelitian yang diusulkan", "skripsi ini", atau "penelitian oleh [Penulis, Tahun]".
  
  | ❌ Ambigu                                                               | ✅ Jelas                                                                                   |
  | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
  | Ahmad dkk. mengusulkan metode A. Penelitian ini menggunakan dataset B. | Ahmad dkk. mengusulkan metode A menggunakan dataset B. Skripsi ini menggunakan dataset C. |
  
- **Hindari nominalisasi** (mengubah kata kerja menjadi kata benda). Nominalisasi membuat kalimat lebih panjang dan kurang lugas.
  
  | ❌ Nominalisasi                                              | ✅ Lebih lugas                                   |
  | ----------------------------------------------------------- | ----------------------------------------------- |
  | Dilakukan analisis terhadap hasil pengujian.                | Hasil pengujian dianalisis.                     |
  | Proses implementasi sistem dilakukan menggunakan bahasa Go. | Sistem diimplementasikan menggunakan bahasa Go. |
  
- **Parafrasakan, jangan menyalin.** Tulis ulang gagasan dari sumber lain dengan kalimat sendiri dan cantumkan rujukannya. Menyalin kalimat, walaupun disertai rujukan, tetap dapat terdeteksi sebagai plagiarisme saat naskah diperiksa.
- **Tulisan ilmiah bukan pesan WhatsApp.** Gunakan kalimat lengkap dan baku, tanda baca yang benar, dan hindari singkatan informal (misalnya "yg", "dgn", "2" sebagai pengulangan kata).

## 10. Alat Bantu: Manajemen Referensi dan AI

### Manajemen referensi

Gunakan pengelola referensi sejak awal. Kami merekomendasikan [**Zotero**](https://www.zotero.org/): kelompokkan makalah dalam *collection* (folder) per topik, beri *tag* sesuai status bacaan, dan gunakan *plugin* Word atau berkas `.bib` untuk sitasi. Jangan mengetik daftar pustaka secara manual.

### Alat bantu penulisan dan AI


| Alat                                    | Kegunaan                                                      | Rekomendasi              |
| --------------------------------------- | ------------------------------------------------------------- | ------------------------ |
| [Writefull](https://www.writefull.com/) | Pemeriksaan tata bahasa untuk teks akademik berbahasa Inggris | Sangat direkomendasikan  |
| [QuillBot](https://quillbot.com/)       | Parafrase dan tata bahasa                                     | Direkomendasikan         |
| ChatGPT dan sejenisnya                  | Memoles teks yang sudah Anda tulis sendiri                    | Gunakan dengan hati-hati |


Aturan penggunaan:

- **Anda bertanggung jawab atas setiap kalimat** di dalam naskah. Periksa kebenaran hasil AI dan pastikan maknanya tidak berubah.
- **Jangan pernah memakai referensi dari AI** tanpa memastikan makalahnya benar-benar ada dan isinya sesuai. *Chatbot* dapat mengarang sitasi.
- **Gunakan AI untuk memoles tulisan Anda**, bukan untuk menuliskan naskah.
- **Patuhi kebijakan universitas** tentang penggunaan AI dalam karya tugas akhir. Panduan AI Generatif di UGM: [**DKIA**](https://dkia.ugm.ac.id/id/panduan-ai-generatif/).

## 11. Daftar Periksa Sebelum Mengumpulkan Naskah

- [ ] Intisari memuat masalah, upaya terkini, usulan, dan hasil.
- [ ] Pendahuluan mengikuti alur: konteks → masalah teknis → SOTA → celah → usulan.
- [ ] Rumusan masalah ditulis sebagai kalimat berita dan memuat masalah, penyebab, dan urgensi.
- [ ] Rumusan masalah, tujuan, dan kesimpulan dipetakan 1-1 dan jumlahnya sama.
- [ ] Hasil dan pembahasan dipisahkan, dan pembahasan menjelaskan mengapa hasil tersebut terjadi.
- [ ] Saran membahas pengembangan di luar batasan masalah.
- [ ] Semua gambar dari sumber lain sudah diberi rujukan.
- [ ] Ukuran gambar proporsional dan teks di dalamnya terbaca.
- [ ] Keterangan gambar dapat dipahami tanpa membaca teks di sekitarnya.
- [ ] Kalimat jelas, sederhana, dan tidak ambigu.
- [ ] Tidak ada kata ganti orang pertama.
- [ ] Frasa "penelitian ini" tidak menimbulkan ambiguitas.
- [ ] Tidak ada nominalisasi yang tidak perlu.
- [ ] Gagasan dari sumber lain diparafrasakan dan dirujuk, bukan disalin.
- [ ] Bahasa baku, tanpa singkatan informal.
- [ ] Semua referensi dikelola dengan Zotero dan sudah diperiksa keberadaannya.
- [ ] Penggunaan AI sesuai kebijakan universitas.

---

*Panduan ini akan terus diperbarui. Jika ada masukan, sampaikan kepada pembimbing atau anggota DSR Lab.*
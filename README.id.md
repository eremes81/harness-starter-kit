# Harness Starter Kit

**🌐 Bahasa:** [한국어 — Asli](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [ไทย](README.th.md) · **Bahasa Indonesia** · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

📖 Buku gratis yang membangun struktur ini (memori, hook, retrospektif) dari awal → [AI dan Claude Code untuk Praktik Game Design](https://github.com/eremes81/game-design-ai-practice-id)

🧭 Harness lengkap yang benar-benar dipakai penulis (Claude Code · Codex · Gemini CLI · Grok Build) → [personal-harness-kit](https://github.com/eremes81/personal-harness-kit/blob/main/README.id.md)

<!-- translator-note -->
> **Catatan penerjemah** — Panduan ini diterjemahkan dari [README.md](README.md) berbahasa Korea dengan bantuan AI. Naskah asli berbahasa Korea tetap tersimpan di repositori ini, dan kode, jalur (*path*), serta angka tidak diubah.
> Kit ini merupakan kode pendamping buku berbahasa Korea [『직장인을 위한 AI 업무 설계의 기술』](https://www.yes24.com/product/goods/196815993) (Hanbit Media, bahasa Korea). Oleh karena itu, seluruh isi kit tetap berbahasa Korea, yaitu nama folder seperti `2장/` … `13장/` (satu folder berisi kode yang dapat dijalankan untuk setiap bab buku; 장 = "bab"), contoh memori, `CLAUDE.md`, komentar kode, dan pesan yang ditampilkan skrip.
>
> - **Contoh prompt tetap berbahasa Korea.** Sebuah memori hanya dipanggil jika prompt memuat salah satu kata pada baris `keywords:` memori tersebut, sedangkan contoh memori hanya memiliki kata kunci berbahasa Korea. Oleh karena itu, ketikkan kalimat berbahasa Korea persis seperti yang tertulis. Untuk bertanya dalam bahasa Indonesia, tambahkan kata bahasa Indonesia ke daftar tersebut, misalnya `keywords: [회고, 주간, 돌아보기, 한 주, 정리, retrospektif]`, lalu katakan "Buat ulang manifest". Pencocokan dilakukan dengan pencarian teks biasa sehingga dapat digunakan untuk bahasa apa pun.
> - **Bahasa jawaban.** Aturan dasar dalam `CLAUDE.md` memuat `언어: 한국어 기본` ("Bahasa: bahasa Korea sebagai bawaan"). Ubah baris tersebut ke bahasa Anda, lalu katakan "Buat ulang manifest" agar `AGENTS.md` dan `GEMINI.md` ikut diperbarui.
> - Jika isi halaman ini berbeda dengan naskah asli berbahasa Korea, ikuti naskah asli berbahasa Korea.
<!-- /translator-note -->

> Lampiran buku. *Harness* minimal yang **langsung berjalan begitu seluruh foldernya dibuka dengan agen pemrograman AI**.
> Penjelasannya berpatokan pada Claude Code, tetapi **folder yang sama juga berjalan apa adanya di OpenAI Codex · Gemini CLI · Grok Build** (§6).
> Inilah kerangka terkecil yang mengubah *chatbot* yang dipakai "sesekali saja"
> menjadi **rekan kerja yang mengingat aturan Anda dan menerapkannya secara otomatis**.

Fungsi kit ini dalam satu kalimat: **setiap kali Anda berbicara kepada AI, kit ini secara otomatis mencari aturan, keputusan, dan umpan balik Anda
yang berkaitan dengan percakapan saat ini, lalu memberitahukannya kepada AI terlebih dahulu.**

---

## 0. Yang diperlukan (persiapan)

| Persiapan | Alasan | Cara memeriksa |
|--------|------|-----------|
| **Agen pemrograman AI** — Claude Code (bawaan), atau OpenAI Codex · Gemini CLI · Grok Build | Alat untuk membuka folder ini | Jalankan aplikasi → buka folder ini (untuk alat selain Claude Code, lihat §6) |
| **Python 3** (3.8 atau lebih baru) | *Hook* dan skrip ditulis dalam Python | Tanyakan kepada AI: "Apakah Python sudah terpasang?" |

> Jika Python belum ada, mintalah kepada Claude Code, "Bantu saya memasang Python", dan Claude Code akan memandu Anda.
> (Di Windows, langkah terpenting saat memasang dari [python.org] adalah mencentang "Add to PATH".)

---

## 1. Pemasangan (3 langkah, 5 menit)

1. Letakkan **seluruh folder ini** di lokasi yang Anda inginkan. (Contoh: `문서\내-하네스\`, artinya "Dokumen\harness-saya")
2. Buka **aplikasi desktop Claude Code** → **pilih folder ini sebagai folder kerja**.
3. Pada percakapan pertama, katakan:
   > "Baca CLAUDE.md di folder ini, lalu periksa apakah *harness* berfungsi."

Selesai. Folder ini berisi `.claude/settings.json` sehingga
**hook injeksi memori otomatis langsung aktif begitu folder dibuka.**

---

## 2. Memeriksa cara kerja (30 detik)

Tanyakan kepada Claude:

> "이번 주 회고 좀 도와줄래?" ("Bisakah kamu membantu retrospektif minggu ini?")

Pemeriksaan berhasil jika aturan `memory/decisions/주간회고-금요일오후.md` ikut masuk secara otomatis
dan Claude menjawab dengan **sudah mengetahui lebih dahulu** bahwa "kita sepakat mencatatnya di `retro/weekly/` setiap Jumat sore".

> Jika tidak berhasil: katakan kepada Claude, "Buat ulang manifest", lalu coba lagi.
> (Di balik layar, perintah ini menjalankan `python scripts/build_manifest.py`.)
>
> Untuk pemeriksaan yang lebih teliti, katakan **"Jalankan pemeriksaan mandiri kit"** → `python scripts/kit_selfcheck.py`.
> Perintah ini memeriksa 10 hal sekaligus, mulai dari sintaksis, pengaturan, cara kerja *hook* yang sebenarnya (konvensi 4 agen), gerbang publikasi, hingga daftar isi dokumen, lalu menampilkan hasilnya sebagai ✅/❌.

---

## 3. Menjadikannya milik Anda

### (1) Mengisi CLAUDE.md
Ganti bagian `[[대괄호]]` (kurung siku ganda) pada `CLAUDE.md` (nama, peran, pekerjaan) dengan data Anda sendiri.
Anda juga dapat meminta kepada Claude, "Isi CLAUDE.md sesuai dengan situasi saya."

### (2) Menambahkan aturan Anda sebagai memori
Setiap kali muncul aturan pribadi yang berulang, katakan kepada Claude:
> "Buatkan memori aturan baru — aturan bahwa email harus dibalas dalam 24 jam."

Setelah itu, berkas baru dibuat di `memory/rules/`, manifest diperbarui,
dan sejak saat itu aturan tersebut muncul secara otomatis dalam percakapan yang berkaitan.

### (3) Menghapus contoh memori
Setelah terbiasa, hapus atau ubah 3 contoh di `memory/` (laporan, retrospektif, penjelasan).
Setelah menghapusnya, cukup katakan "Buat ulang manifest".

---

## 4. Panduan folder

```
harness-starter-kit/
├─ README.md               ← (naskah asli berbahasa Korea dari berkas ini)
├─ CLAUDE.md               ← Panduan yang dibaca AI secara otomatis saat sesi dimulai (naskah asli)
├─ AGENTS.md · GEMINI.md   ← Salinan otomatis CLAUDE.md (dibaca Codex·Grok / Gemini, jangan diubah langsung)
├─ .claude/
│  ├─ settings.json        ← Pengaturan yang menyalakan hook saat folder dibuka (Claude Code · Grok Build)
│  └─ hooks/
│     ├─ inject_memory.py  ← Hook yang menyuntikkan memori terkait secara otomatis (mesin inti, dipakai bersama keempat agen)
│     └─ retro_check.py    ← Memberi tahu saat sesi dimulai jika retrospektif tertunda (rekayasa siklus)
├─ .codex/hooks.json       ← Menghubungkan hook yang sama ke OpenAI Codex
├─ .gemini/settings.json   ← Menghubungkan hook yang sama ke Gemini CLI
├─ memory/                 ← Aturan, keputusan, umpan balik, dan konsep saya
│  ├─ rules/ decisions/ feedback/ concepts/
│  └─ _jit_manifest.json   ← Indeks yang dibaca hook (dibuat secara otomatis)
├─ team_memory/            ← (opsional) Untuk penggunaan tim: aturan bersama + ruang untuk setiap anggota
│  ├─ shared/              ← Aturan bersama tim (diubah hanya setelah ada kesepakatan)
│  ├─ atoms/               ← Memori bersama tim (disuntikkan otomatis bersama memori pribadi)
│  └─ <이름>/              ← Per anggota (이름 = nama): gaya kolaborasi, catatan, retrospektif
├─ governance/             ← (opsional) Saat sudah mapan dan diperluas: pengendali biaya + pelacakan keputusan
│  ├─ cost/prices.json     ← Tabel harga satuan (diisi langsung dari daftar harga resmi)
│  └─ decisions/           ← Kartu keputusan (owner · rationale · penelusuran balik)
├─ scripts/
│  ├─ build_manifest.py    ← Memindai memori dan membuat ulang indeks (pribadi + tim)
│  ├─ new_memory.py        ← Membuat satu memori baru
│  ├─ price_check.py       ← Menghitung biaya panggilan (pengendali biaya)
│  ├─ decision_track.py    ← Mencatat kartu keputusan dan menelusuri balik dampaknya
│  ├─ sync_agent_docs.py   ← Menyinkronkan salinan CLAUDE.md → AGENTS.md·GEMINI.md (dipanggil otomatis)
│  └─ kit_selfcheck.py     ← 10 pemeriksaan mandiri integritas dan portabilitas (apakah berjalan seperti saat diterima?)
└─ retro/                  ← Retrospektif harian dan mingguan (bahan bakar siklus)
```

> **Jika bekerja sendiri**, Anda dapat mengabaikan `team_memory/`. **Jika digunakan beberapa orang**, aktifkan lapisan ini.
> Penjelasan lengkapnya ada di `team_memory/README.md`.

---

## 5. Mengapa dibuat seperti ini (prinsip)

- **CLAUDE.md** = hanya memuat konteks minimum yang selalu diperlukan (siapa saya). Dimuat secara otomatis.
- **Memori + hook** = selebihnya hanya dikeluarkan "ketika relevan". Token tidak terbuang, dan hal penting tidak tertimbun.
- **Siklus retrospektif** = pelajaran yang berulang dinaikkan menjadi aturan → diterapkan otomatis sejak berikutnya → *harness* tumbuh dengan sendirinya.

Ketika ketiganya saling terkait, *chatbot* berubah dari **alat yang setiap kali terasa seperti baru pertama kali ditemui**
menjadi **rekan kerja yang mengingat diri Anda kemarin**.

---

## 6. Menggunakan agen AI lain (Codex · Gemini CLI · Grok Build)

Mesin *hook* (`.claude/hooks/*.py`) hanya **satu set**. Keempat alat menggunakan **konvensi yang sama**, yaitu "mengirim prompt sebagai JSON melalui stdin,
lalu melampirkan `hookSpecificOutput.additionalContext` dari stdout sebagai konteks". Karena itu, yang berbeda antaralat
**hanya berkas pengaturan koneksi dan nama berkas instruksi**. Cukup buka foldernya apa adanya.

| Alat | Berkas instruksi yang dibaca | Pengaturan koneksi *hook* | Yang dilakukan sekali di awal |
|---|---|---|---|
| **Claude Code** | `CLAUDE.md` | `.claude/settings.json` | Buka folder → selesai |
| **OpenAI Codex** (CLI·aplikasi) | `AGENTS.md` | `.codex/hooks.json` | Jalankan `codex` di akar kit → setujui pertanyaan "Percayai *hook* proyek ini?" |
| **Gemini CLI** | `GEMINI.md` | `.gemini/settings.json` (hanya nama *event*-nya yang berbeda: `BeforeAgent`) | Jalankan `gemini` di akar kit |
| **Grok Build** (xAI) | `AGENTS.md` | **Membaca `.claude/settings.json` apa adanya** (kompatibel secara resmi) | Jalankan `grok` → setujui *hook* proyek dengan `/hooks-trust` |
| Cursor dan alat lain yang membaca `AGENTS.md` | `AGENTS.md` | (*hook* memerlukan pengaturan per alat) | Hanya instruksi yang diterapkan otomatis; injeksi memori dilakukan manual |

- `AGENTS.md` · `GEMINI.md` adalah **salinan otomatis** dari `CLAUDE.md`. Saat mengubah, ubah `CLAUDE.md` saja,
  lalu jalankan "Buat ulang manifest" (= `python scripts/build_manifest.py`); salinannya akan mengikuti.
- Perintah *hook* mencoba `python` lebih dahulu, dan jika tidak ada, mencoba lagi dengan `python3` (untuk macOS/Linux).
- Codex menjalankan perintah *hook* berdasarkan folder tempat sesi dibuka, jadi bukalah **dari akar kit**.
- Pemeriksaan cara kerja sama di semua alat: "이번 주 회고 좀 도와줄래?" → berhasil jika aturan Jumat sore muncul lebih dahulu.
- Verifikasi melalui pengukuran nyata (2026-09-05): `kit_selfcheck.py` memasukkan 4 jenis masukan yang dibuat sesuai konvensi dokumentasi resmi keempat alat ke dalam *hook* yang sebenarnya untuk memastikannya.
  Claude Code adalah lingkungan kerja nyata penulis, sedangkan tiga alat lainnya diverifikasi berdasarkan konvensi. Jika konvensi pada alat berubah, mohon perbarui tabel ini.

---

## 7. Lisensi · Hal yang perlu diperhatikan sebelum publikasi

- Kode dan dokumen kit ini menggunakan **Lisensi MIT** (lihat berkas `LICENSE`). Silakan gunakan, ubah, dan bagikan dengan bebas.
- Isi contoh boleh diubah dengan bebas.
- **Pemeriksaan sebelum publikasi (git push)**: pastikan tidak ada informasi pribadi atau rahasia perusahaan yang masuk ke `memory/` dan `retro/`.
  Kit ini menangani "ingatan Anda", sehingga apa yang Anda tulis ke dalam ingatan itulah yang menjadi cakupan publikasi.

---

## 8. Pengembangan lebih lanjut (Obsidian · Notion, dll.)

Memori sudah berbentuk **Markdown + tag (*frontmatter*) + `[[링크]]` (tautan)** sehingga cocok dengan aplikasi catatan.
Namun, cara menghubungkannya berbeda-beda menurut alatnya.

### Obsidian — cukup buka folder sebagai *vault*

Buka folder `memory/` di Obsidian dengan **"Open folder as vault"**, dan folder itu langsung terbuka apa adanya. Tidak perlu konversi.
Tautan `[[링크]]` antarkartu langsung tergambar di tampilan grafik (*graph view*), sehingga Anda dapat melihat sendiri bagaimana pengetahuan Anda saling terhubung.

> ⚠️ **Obsidian saja tidak menjalankan injeksi otomatis.** Yang menjalankan *hook* adalah agen AI, bukan Obsidian.
> Kombinasi yang tepat adalah **"lihat dengan Obsidian · jalankan dengan agen"**, yaitu membuka folder yang sama dari kedua sisi.

> ⚠️ Jika Anda mengubah tag dengan editor Properti (*Properties*) Obsidian, `keywords: [a, b]` dapat
> ditulis ulang menjadi daftar beberapa baris. Setelah mengubahnya, jalankan **"Buat ulang manifest"** sekali.

### Notion dan alat web lainnya — hanya "tarik masuk", jangan panggil dari dalam *hook*

Notion tidak berada di dalam berkas, tetapi di balik API. **Jangan memanggil API dari dalam *hook*.**
*Hook* berjalan setiap kali Anda berbicara sehingga, jika ada jaringan di tengahnya, prosesnya melambat, dan jika layanan berhenti, **semua masukan ikut berhenti.**

Bentuk yang disarankan adalah **penarikan satu arah**.

```
Notion atau alat eksternal lain  ──(skrip yang sesekali dijalankan)──▶  memory/*.md  ──(hook tetap seperti sekarang)──▶  AI
```

Dengan cara ini, *hook* tidak perlu diubah satu baris pun, dan alat eksternal hanya menjadi **tempat menyimpan naskah asli**, bukan ketergantungan saat sistem berjalan.
Jangan menulis kunci API di dalam kode; simpanlah di variabel lingkungan (periksa `.gitignore` — §7).

### Yang tidak disarankan

- **Sinkronisasi dua arah** — kedua sisi akan berselisih tentang mana yang terbaru, dan jika terjadi kesalahan, memori akan terhapus.
- **Panggilan jaringan di dalam hook** — dengan alasan yang sama seperti di atas.
- **Mengunduh skrip pemasangan otomatis lalu langsung menjalankannya** — hal ini bertentangan dengan "pemeriksaan sebelum publikasi" yang diajarkan kit ini.
  Berkas yang diterima seharusnya dalam bentuk yang dapat dibuka dan dibaca.

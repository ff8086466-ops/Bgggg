# Perang Babi (1859) — Cartoon Short untuk GitHub Actions

Proyek video kartun vertikal **1080×1920, 30 fps** bergaya karakter 2D *bean-head* (outline plum) di dalam dunia 3D Three.js yang dirancang untuk dirender otomatis di **GitHub Actions** menggunakan Chromium headless (SwiftShader) + FFmpeg.

## Ringkasan Proyek
- **Audio voiceover:** `voice/perang_babi_voiceover.wav` (81,48 detik, **tidak diubah / tidak di-retime**)
- **Total frame:** `2444` frame @ 30 fps
- **Audio mix:** Musik march sintetis terkunci tepat di **50% volume suara (-6,0 dB gated RMS)** dan SFX ≤ 50% (peak dibatasi 0,7× peak suara), tanpa ducking/kompresi per-track.
- **Jumlah adegan:** 14 shot lengkap (termasuk papan "$10" → "$100", 5 kapal perang, lelucon dua raksasa bertetangga memegang pot bunga, peta garis batas Jerman, dan nisan "R.I.P. SI BABI").

## Cara Render di GitHub (Gratis via GitHub Actions)

1. Buat repository baru di GitHub (mis. `perang-babi-short`).
2. Upload seluruh isi folder proyek ini ke repository tersebut (atau push via Git):
   ```bash
   git init
   git add .
   git commit -m "Initial Perang Babi cartoon short"
   git branch -M main
   git remote add origin https://github.com/USERNAME/perang-babi-short.git
   git push -u origin main
   ```
3. Buka tab **Actions** di repository GitHub kamu.
4. Pilih workflow **Render Cartoon Short** → klik **Run workflow**.
5. Pilih mode:
   - **`stills`** → cepat (±1–2 menit), menghasilkan contact sheet preview (`preview-stills-sheet`) dari tengah ke-14 adegan.
   - **`full`** → merender paralel di **4 shard**, lalu menggabungkan audio & video menjadi `out/perang-babi-short.mp4` + `out/qa_sheet.jpg`.
6. Setelah workflow selesai, buka run-nya dan unduh hasilnya di bagian **Artifacts** (`final-video`).

## Struktur Folder
- `.github/workflows/render.yml` — Workflow GitHub Actions (paralel 4 shard + mode preview)
- `voice/perang_babi_voiceover.wav` — Audio narasi asli
- `script.txt` — Naskah penuh untuk sinkronisasi
- `work/PLAN.md` — Rencana 14 adegan (waktu, frame, cahaya, kamera, SFX)
- `web/` — Scene Three.js r160 (`main.js`, `story.js`, `toon.js`, `paint.js`, `index.html`)
- `tools/` — Skrip otomatisasi (`timing.py`, `audio.py`, `mix.py`, `render.mjs`, `sheet.py`, `finish.sh`)

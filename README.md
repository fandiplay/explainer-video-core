# explainer-video — core-only

Branch ramping dari `fandiplay/explainer-video`: hanya inti mesin render,
tanpa folder `docs/` (galeri thumbnail/kartu/trailer ±206 MB).

Isi branch ini:

- `core/` — mesin render: runtime Canvas/Three.js, renderer headless Chrome,
  readcheck, audio prosedural, CLI, MCP server
- `styles/` — 132 style demo
- `skills/` — skill/playbook untuk AI agent
- `package.json` — dependensi npm: `three`, `playwright-core`

## Clone ramping

```bash
git clone --depth 1 --single-branch -b core-only https://github.com/fandiplay/explainer-video
cd explainer-video
npm install
```

## Syarat tambahan di luar npm

- Chrome/Chromium terpasang (playwright-core hanya driver, browser tidak dibundel)
- FFmpeg untuk menyusun frame menjadi MP4
- Python 3 + `numpy`, `scipy`, `Pillow` untuk audio prosedural
  (`edge-tts` hanya bila memakai narasi TTS bawaan)

## Render

```bash
node core/build-film.mjs styles/<style-id>/demo/index.html --aspect 16:9 --no-voice --out out/video.mp4
```

Galeri lengkap dan dokumentasi visual ada di branch `main`, folder `docs/`.
Lisensi: MIT (lihat `LICENSE`).

# MANONE — briefing FMV (Round 4, livello MARGHERITA)

Copie **verbatim** degli asset ROM già estratti (nessuna ricodifica):

| File | Sorgente | Note |
|---|---|---|
| `MANONE.mp4` | `rom/extracted/video/MANONE/MANONE.mp4` | H.264 320×240 (yuvj420p), 30 fps, 235 frame, 7.833 s, **solo video**, `moov` in testa (faststart). MD5 `eca4ec4960846e0171a8a39857dde2e2`. **Usato a runtime** da `src/flow_screens.js` (muto + `audio.startMusic('briefing')`). |
| `MANONE_av.mp4` | `rom/extracted/video/MANONE/MANONE_av.mp4` | H.264 + AAC, 9.44 s (ultimo frame clonato fino a fine audio XA). MD5 `81d713a24b73c5aaf5dbf79de206109f`. Copiato come riferimento/fallback: **non** usato a runtime. |

Audio: `public/audio/music/char1.ogg` (già presente, MD5 `0ed04fff6928acc7543a1e7a8e0d302b` = `rom/extracted/audio/ogg/fmv_manone.ogg`, 9.44 s) è la traccia XA di `MANONE.STR`, riprodotta dal manifest come `music.briefing`.

Sorgente ROM: `rom/iso_files/MANONE.STR` + BIN raw (audio XA, item #34), vedi `docs/rom_video.md` e `rom/extracted/video/MANONE/info.json`. Dettagli: `docs/parity/r4_flow.md`.

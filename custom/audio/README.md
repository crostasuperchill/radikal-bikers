# Audio custom (`public/custom/audio/`)

Questa cartella contiene il **manifest audio custom** (musica, SFX, loop motore)
consumato da `src/sample_audio.js` (`SampleAudioEngine`) e, per i soli percorsi,
da `loadCustomContent()` (`content.audio`).

| File | Ruolo |
|---|---|
| `manifest.example.json` | Esempio completo di manifest audio (copialo in `manifest.json` e referenzialo da `public/custom/manifest.json`). |
| `README.md` | Questa guida. |

Per il manifest **globale** degli asset audio (ROM convertita + custom) vedi
`public/audio/manifest.example.json` e `docs/custom_content.md`.

## Struttura del manifest

Tutti i percorsi sono **relativi a questo file** (`public/custom/audio/`):

```json
{
  "music": {
    "menu":     { "url": "music/menu.ogg", "loop": true, "gain": 0.9 },
    "race":     { "url": "music/race.ogg", "loop": true, "gain": 1.0, "loopStart": 0, "loopEnd": 57.1 },
    "results":  "music/results.ogg",
    "briefing": "music/briefing.ogg"
  },
  "sfx": {
    "icon": "sfx/icon.wav",
    "turbo": "sfx/turbo.wav",
    "go": "sfx/go.wav"
  },
  "engine": { "loop": { "url": "loops/engine_loop.ogg", "gain": 1.0 }, "gain": 0.9 },
  "kick":   { "loop": "loops/kick_loop.ogg", "gain": 0.9 },
  "turbo":  { "loop": "loops/turbo_loop.ogg", "gain": 0.85 }
}
```

- **`music`**: modalità `menu`, `race`, `results`, `briefing`, più le varianti
  per tracciato `race<variant>` (es. `racesoverato` per un tracciato con
  `"musicVariant": "soverato"`, vedi `docs/custom_content.md` §6.2). Valore = URL stringa
  oppure oggetto `{ url, loop=true, gain=1, loopStart?, loopEnd?, startOffset? }`
  (`loopStart`/`loopEnd` in secondi, per loop su brani con intro).
- **`sfx`**: nome effetto → URL o `{ url, gain }`. I nomi riconosciuti sono quelli
  di `AudioEngine` (`docs/audio_api.md`): `select`, `confirm`, `back`, `icon`,
  `sec`, `target`, `turbo`, `kick`, `crash`, `crash_boom`, `jump`, `land`, `skid`,
  `horn`, `siren`, `bell`, `countdown`, `go`, `finish`, `win`, `lose`.
  Alias: `coin→icon`, `powerkick→kick`, `crashboom→crash_boom`, `checkpoint→target`, `start→go`.
- **`engine` / `kick` / `turbo`**: loop continui. Forme accettate:
  `"loops/engine.ogg"`, `{ "loop": "loops/engine.ogg" }` oppure
  `{ "loop": { "url": "…", "gain": 1, "loopStart": 0, "loopEnd": 1.0 }, "gain": 0.9 }`.
  Per il motore il pitch segue velocità e acceleratore (`playbackRate` 0.62–1.92).

Qualsiasi file può essere `.ogg`, `.mp3`, `.wav`, `.m4a`/`.aac`, `.flac`: decide il
browser con `decodeAudioData`. Consigliato **OGG Vorbis** (o MP3 per massima
compatibilità iOS) per la musica e **WAV/OGG** per gli SFX brevi.

## Formati consigliati

| Uso | Canali | Sample rate | Bitrate | Loudness | Durata |
|---|---|---|---|---|---|
| Musica (`music`) | stereo | 44.1 / 48 kHz | OGG q4–q5 (~128 kbps) | −16 … −14 LUFS | loop senza silenzi iniziali/finali (o `loopStart`/`loopEnd`) |
| SFX (`sfx`) | mono | 44.1 kHz | OGG q4 o WAV PCM16 | −14 … −10 LUFS, picco ≤ −1 dBFS | 0.05–2.5 s |
| Loop motore | mono, seamless | 44.1 kHz | OGG q3–q4 / WAV | −18 LUFS | 0.5–2 s, primo/ultimo campione continui |
| Loop kick/turbo | mono, seamless | 44.1 kHz | OGG q4 / WAV | −16 LUFS | 0.3–1.5 s |

## Da file ROM o registrazioni a file pronti

```bash
# Da asset grezzi (es. rom/extracted/audio/... o un tuo WAV) a OGG normalizzato:
tools/cck/convert_audio.sh input.wav public/custom/audio/sfx/icon.wav --sfx
tools/cck/convert_audio.sh brano.wav public/custom/audio/music/menu.ogg --music --loudness -16
# Loop con punti esatti (secondi) e crossfade:
tools/cck/convert_audio.sh motore.wav public/custom/audio/loops/engine_loop.ogg --loop 0.02:1.0 --fade 0.01
# Solo ispezione:
tools/cck/convert_audio.sh --probe rom/extracted/audio/menu.wav
```

Vedi `tools/cck/README.md` per tutte le opzioni (`--trim`, `--fade`, `--loudness`,
`--mono`, `--bitrate`, `--mp3`, `--strip-silence`).

## Come il gioco sceglie tra file ROM e custom

`SampleAudioEngine` accetta un manifest unico (`public/audio/manifest.json`):
metti prima i percorsi dei file custom, poi quelli della ROM convertita; le
chiavi presenti vincono. In alternativa puoi creare due engine e usare il
custom come `fallback` di quello ROM o viceversa.

## Senza file audio: fallback

- Se un file manca o non si decodifica, `SampleAudioEngine` chiama il metodo
  corrispondente dell'engine di riserva passato in `new SampleAudioEngine({ fallback: new AudioEngine() })`.
- Senza `fallback`, usa una sintesi minima interna (`synth: true`) per SFX, motore,
  kick e turbo; la musica mancante resta muta.
- Vedi `docs/custom_content.md` per l'integrazione completa.

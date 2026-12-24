# Icone custom (`public/custom/icone/`)

Segnaposto per le icone custom (personaggi, tracciati, ingredienti, badge HUD).

- `segnaposto.svg` — icona segnaposto 128×128 in stile pixel/PS1 (usala come
  riferimento di stile o sostituiscila).
- Formato consigliato per il gioco: **PNG 64×64** (o 128×128), palette limitata
  (≤ 32 colori), bordi netti, nessun anti-aliasing; sfondo trasparente oppure
  riquadro pieno con bordo giallo `#ffe24a`. Le icone vengono mostrate con
  filtro Nearest, quindi i pixel devono essere leggibili 1:1.

## Dove collegarle

- **Skin/personaggi**: `public/custom/skins/skins.json` supporta `portrait`
  (percorso relativo a `/custom/`), risolto dal loader in `content.skins[i].portrait`.
  Esempio: `{ "characterId": "giulia", "name": "GIULIA", "portrait": "icone/giulia.png", "model": { ... } }`.
- **Tracciati**: nel JSON del tracciato puoi aggiungere campi descrittivi
  (`"icon": "icone/torino.png"`) — non usati dal motore ma disponibili per la UI.
- **Ingredienti/power-up**: le texture predefinite sono generate in
  `src/textures.js` / `src/models.js`; per sostituirle servono modelli custom
  (`public/custom/models/`).

Nota: la cartella non è referenziata da `manifest.json` di default per non
generare richieste 404; aggiungi i percorsi quando carichi le tue icone.

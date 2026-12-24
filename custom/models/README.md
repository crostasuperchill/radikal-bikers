# Modelli 3D custom (`public/custom/models/`)

Qui metti i tuoi modelli **.glb** (consigliato) o **.gltf** (+ `.bin` e texture
nella stessa cartella). Il gioco li carica con `src/custom_models.js` e li adatta
alle stesse convenzioni dei modelli procedurali di `src/models.js`.

Contenuto di questa cartella:

| File | Ruolo |
|---|---|
| `esempio_scooter.glb` | Scooter di esempio LOW-POLY (616 triangoli) con TUTTI i nodi convenzionali nominati correttamente: usalo come reference/template. |
| `manifest.example.json` | Esempio di manifest modelli (copialo in `manifest.json` e referenzialo da `public/custom/manifest.json`). |
| `README.md` | Questa guida. |

Validazione: `node tools/cck/check_model.mjs public/custom/models/mio.glb --kind scooter`

## Convenzioni obbligatorie

| Aspetto | Regola |
|---|---|
| Unità | **metri** (scooter ≈ 1,92 m di lunghezza, auto ≈ 3,7–4,3 m, figura ≈ 1,78 m) |
| Assi | **+Y su**, **davanti = −Z** (come i modelli del gioco) |
| Origine | a terra (`y = 0`) al centro dell'ingombro (XZ). `normalizeCustomModel` corregge automaticamente grounding e centratura, ma è meglio esportare già a posto |
| Luci/camere | nessuna nel file (vengono rimosse automaticamente) |
| Materiali | pochi, senza trasparenze inutili; il loader converte in `MeshLambertMaterial` (`materials: "lambert"`, default) per lo stile PS1 |
| Texture | 64–256 px, potenze di due, filtro **Nearest**; il loader forza `NearestFilter` e `generateMipmaps = false` |
| Poligoni | budget PS1: scooter ≤ 2500 triangoli, auto ≤ 1800, figura ≤ 1500, prop ≤ 1200 |

## Nomi dei nodi (case-insensitive, `_`/`.` ignorati, suffissi `.001` ammessi)

Il loader riconosce i nodi per nome e riempie `userData` con gli stessi campi
di `createScooter` / `createVehicle` di `src/models.js`.

### Scooter (`kind: "scooter"`)

| Nodo | Obbligatorio | Uso in gioco |
|---|---|---|
| `LeanGroup` | consigliato | gruppo che contiene tutto; viene inclinato in curva (`rotation.z`). Se manca viene creato automaticamente |
| `WheelFront`, `WheelRear` | **sì** | ruote: `rotation.x` per rotolare (`userData.wheels = [frontWheel, rearWheel]`) |
| `Body` | no | scocca/telaio (`userData.body`) |
| `Rider` | consigliato | radice del pilota (`userData.rider`) |
| `Torso` | **sì** | busto, pivot alla vita (`rotation.x` si inclina col turbo) — `userData.torso` |
| `Head` | consigliato | testa+casco, figlia di `Torso`, pivot al collo (`userData.head`) |
| `LegL` | consigliato | gamba sinistra (`userData.legL`) |
| `LegR` (o `KickLegR` / `KickPivot`) | **sì** | gamba destra, pivot all'anca: è il `userData.kickPivot` del Power Kick (`rotation.x` positivo = calcio in avanti) |
| `PizzaBox` (o `Box`) | consigliato | scatola consegna (`userData.box`) |
| `Exhaust` | consigliato | scarico (`userData.exhaust`) |

> Trucco: le **origini (pivot)** dei nodi sono importanti. `WheelFront`/`WheelRear`
> devono avere l'origine al centro della ruota; `LegR` all'anca; `Torso` alla vita;
> `Head` al collo. In Blender: seleziona l'oggetto → *Origin to Geometry* (o
> posiziona il 3D Cursor sul pivot) → *Set Origin*.

### Veicoli (`kind: "vehicle"`)

| Nodo | Uso |
|---|---|
| `WheelFL`, `WheelFR`, `WheelRL`, `WheelRR` | 4 ruote (auto). In alternativa puoi nominarle `WheelFront`/`WheelRear` o qualsiasi nome contenente `wheel`/`ruota`: in tal caso vengono classificate per posizione Z (davanti = −Z) con un warning |
| `Body` | carrozzeria (`userData.body`) |
| `Trailer` | solo camion (`userData.trailer`) |

`userData`: `{ kind: 'car'|'van'|'truck'|'ape'|'bus'|'motorino'…, wheels, frontWheels, rearWheels, body, dimensions:{w,h,l} }`.
I camion possono avere 6/10 ruote: basta che i nomi contengano `Wheel` + `F`/`R` (es. `WheelFL2`, `WheelRL3`).
Per i **kind di traffico custom** (`ape`, `bus`, `motorino`, o altri aggiunti a
`TRAFFIC_KINDS`) imposta `"options": { "vehicleKind": "ape" }`: il loader accetta
qualsiasi `vehicleKind` e assegna `userData.kind`. Ruote attese: `ape` 3
(`WheelFront`, `WheelRL`, `WheelRR`), `bus` ≥4 (`WheelFL/FR/RL/RR` +
`WheelRL2/RR2`), `motorino` 2 (`WheelFront`, `WheelRear`). I nodi-mesh figli di
una ruota già mappata vengono ignorati. In `public/custom/models/` ci sono i GLB
di esempio per Soverato (`ape_blu/verde/bianco.glb`, `bus.glb`,
`motorino_rosso/azzurro/bianco.glb`).

### Figure (`kind: "figure"`) e arredi (`kind: "prop"`)

Nessun nome obbligatorio: il modello viene normalizzato (origine a terra,
centrato su XZ, altezza ≈ 1,78 m per le figure se usi `autoScale: "height"`).
`userData`: `{ kind, dimensions, height }`.

## Esportare da Blender (3.6 / 4.x)

1. **Modella in metri** con il davanti verso **+Y di Blender**: l'esportatore glTF
   ruota gli assi e in Three.js il modello guarda **−Z** (oppure esporta come
   preferisci e passa `"rotateY": 3.14159` nelle opzioni del manifest).
2. Applica trasformazioni: *Object → Apply → All Transforms* (`Ctrl+A`), scala `1`.
3. Nomi esatti dei nodi (case-insensitive) — vedi tabelle sopra.
4. Materiali: *Principled BSDF* con **Base Color** e **Image Texture** (niente
   nodi complessi: il loader legge `map`, `color`, `emissive`). Un materiale per
   mesh, pochi in totale; texture 64–256 px, *Nearest*, senza mipmap.
5. Nessuna luce, camera, animazione o armature nel file.
6. *File → Export → glTF 2.0*: formato **glTF Binary (.glb)**, includi
   *Normals* (e *Colors* se usi vertex color), **senza** luci/camere/animazioni.
   Compressione **Draco NO** (il loader non ha il decoder Draco configurato).
7. Verifica: `node tools/cck/check_model.mjs public/custom/models/mio.glb --kind scooter`.
8. Registra il modello in `public/custom/models/manifest.json` (vedi
   `manifest.example.json`) e aggiungi `"models": "models/manifest.json"` in
   `public/custom/manifest.json`.

## Opzioni di normalizzazione (`options` nel manifest)

| Opzione | Default | Descrizione |
|---|---|---|
| `scale` | `1` | scala moltiplicativa (modelli già in metri) |
| `autoScale` | `false` | `true` = adatta ingombro tipico (lunghezza per scooter/veicoli, altezza per figure); oppure `"length"`, `"height"`, `"width"` |
| `targetSize` | per tipo | ingombro bersaglio in metri per `autoScale` (es. `1.92`) |
| `rotateX` / `rotateY` / `rotateZ` | `0` | rotazioni in radianti applicate prima di centrare |
| `ground` | `true` | appoggia l'ingombro a `y = 0` |
| `centerXZ` | `true` | centra l'ingombro sull'origine |
| `keepOrigin` | `false` | non sposta nulla (rispetta l'origine del file) |
| `materials` | `"lambert"` | `"lambert"` (stile PS1), `"basic"` (non illuminato), `"keep"` (lascia i materiali glTF) |
| `flatShading` | `false` | forca facce piatte |
| `pixelTextures` | `true` | filtri Nearest + SRGB sulle texture |
| `vehicleKind` | `"car"` | per `kind: "vehicle"`: `car`, `van`, `truck` |
| `name` | `custom_<kind>` | nome del Group radice |

## Chiavi override (`key`) e manifest

```json
{
  "models": [
    { "kind": "scooter", "key": "player", "url": "scooter_torino.glb", "options": { "materials": "lambert" } },
    { "kind": "scooter", "key": "rival", "url": "scooter_rivale.glb" },
    { "kind": "vehicle", "key": "car:taxi", "url": "taxi.glb", "options": { "vehicleKind": "car", "autoScale": true } },
    { "kind": "vehicle", "key": "van:pizza", "url": "van_pizza.glb" },
    { "kind": "vehicle", "key": "ape:ape", "url": "ape_blu.glb", "options": { "vehicleKind": "ape" } },
    { "kind": "vehicle", "key": "ape:verde", "url": "ape_verde.glb", "options": { "vehicleKind": "ape" } },
    { "kind": "vehicle", "key": "bus:bus", "url": "bus.glb", "options": { "vehicleKind": "bus" } },
    { "kind": "vehicle", "key": "motorino:motorino", "url": "motorino_rosso.glb", "options": { "vehicleKind": "motorino" } },
    { "kind": "vehicle", "key": "motorino:azzurro", "url": "motorino_azzurro.glb", "options": { "vehicleKind": "motorino" } },
    { "kind": "figure", "key": "paolo", "url": "paolo.glb", "options": { "autoScale": "height" } },
    { "kind": "prop", "key": "mole", "url": "mole.glb" }
  ]
}
```

- `scooter`: `player`, `rival` (o qualsiasi chiave passata a `resolveModel`).
- `vehicle`: `car:hatch`, `car:sedan`, `car:taxi`, `van:plain`, `van:poste`,
  `van:pizza`, `truck:px`, `truck:garbage`, `truck:orange` (vedi `vehicleKey()`).
- `figure`: id personaggio (`paolo`, `sofia`, `albert`, `mbelle`, `gus`).
- `key: "*"` = fallback per tutte le chiavi di quel `kind`.

## Uso da codice

```js
import { loadCustomContent } from './custom_content.js';
import { installModelItems, resolveModel, resolveModelSync, vehicleKey } from './custom_models.js';
import * as Models from './models.js';

const content = await loadCustomContent();            // legge /custom/manifest.json
await installModelItems(content.models.items);        // registra gli override (lazy)

// nei punti di creazione (game.js, showcase.js) — versione asincrona:
const player = await resolveModel('scooter', 'player', () => Models.createScooter({ rider, isRival: false }));
const rival  = await resolveModel('scooter', 'rival',  () => Models.createScooter({ isRival: true }));
const taxi   = await resolveModel('vehicle', vehicleKey('car', { variant: 'taxi' }), () => Models.createVehicle('car', { variant: 'taxi' }));

// dopo un preloadCustomModel(kind, key, url) la versione sincrona usa la cache:
const sc = resolveModelSync('scooter', 'player', () => Models.createScooter({ rider }));
```

`resolveModel` non lancia mai: se il modello custom manca o è rotto torna al
fallback procedurale. `userData.source` vale `'custom'` o `'procedural'`.
Per il preload: `await preloadCustomModel('scooter', 'player', '/custom/models/mio.glb')`.

## Asset ROM

I `.glb` in `rom/extracted/data/models/` sono conversioni dei modelli originali
PS1: puoi ispezionarli con `check_model.mjs` come reference di stile/studiare
la geometria. **Non ridistribuirli**: uso personale, vedi note copyright in
`docs/custom_content.md`.

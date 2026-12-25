# Radikal Bikers — Audit Forense di Parità (Margherita Stage 1) & Piano `/spawn` Ultra-Dettagliato

> **Scope confermato:** **Percorso 1 — `MARGHERITA` (World 1 / Stage 1, `e0` = `r212..r229`)**. Gli altri 6 mondi (`Capricciosa..Americana`), le 6 arene bonus (`e28..e33`) e le 4 mappe test (`r676..r688`) sono documentati per completezza ma **esclusi** dalle wave operative di questo piano.
>
> **Stato verificato live:**
> - **Remake web:** pulled fino a [`5099013`](../index.html) (*commit message: "Round 8.11 build 63"*, ma il bundle [index-x2EYOQt3.js](../assets/index-x2EYOQt3.js) dichiara **`v0.8.11 · build 64 · 7973eb6 · 25/12 15:28`**), avviato e giocato via Chrome headless CDP (desktop `640×480` + mobile portrait `390×844`, tutti i 6 personaggi in selezione e in gara, 189 asset caricati, 0 errori HTTP).
> - **Gioco PS1 originale:** estratto da `Radikal Bikers (Europe) (En,Fr,De,Es,It).7z` (`SLES_019.43` + `DATA.BIN` 59,082,772 B + `WAVE.XA` 76,283,904 B + 19 `*.STR`), avviato e giocato realmente in **Mednafen 1.32.1** con BIOS `SCPH7502.BIN` in **Italiano → RADIKAL → Albert → MARGHERITA** (più `CAPRICCIOSA` per conferma incrociata dei veicoli `obj_1`/`obj_2`/`obj_5` e di Paolo in gara).
> - **Repository:** **0 file modificati** nel repo; solo analisi read-only + artefatti temporanei in scratch.

---

## 1. Diagnosi Root-Cause: perché eravate in un vicolo cieco

Il blocco non deriva da "mancanza di impegno" né da limiti di Three.js/WebGL: deriva da **5 errori strutturali** che hanno costretto i vostri modelli AI a lavorare alla cieca per 15+ round:

1. **Si stavano indovinando dati che esistono già integri in `DATA.BIN` e `SLES_019.43`:**
   - **Animazioni:** mancano **43 animazioni in-game** (`r36..r78`) + **14 animazioni scooter/fiamme** (`r117..r173`). L'AI ha scritto a mano angoli di Eulero (`seated`, `go`, `push`, `kickA/B`, `landA/B`), ha fatto *curve-fitting su screenshot* per i runner (`rms_px: 12.66`), e ha fatto oscillare un cane statico con `sin(s*2)*0.1`.
   - **Audio:** i **2 banchi ADPCM raw senza header** (`r35` = 41 sample in-game incl. **3 loop hardware motore/turbo/secondario**, `r816` = 23 sample menu/frontend) e le loro **tabelle offset esatte in `SLES_019.43`** (`0x38994` e `0x38a38`) non sono mai stati estratti. In compenso quasi tutti gli `.ogg` in `audio/sfx/` sono **incollaggi errati di 2–5 sample adiacenti** (es. `bonus.ogg` inizia col suono dello **schianto auto `r35[2]`**!), e la "Regola Assoluta R9" (*nessun wavdump PCSX-Redux = MUTO*) ha azzerato motore, skid, freno, salto, atterraggio, turbo, clacson, vetri e pickup.
   - **Veicoli:** `r176..r211` sono **shell low-LOD da 5–17 quad senza ruote**. I veri veicoli PS1 full-detail (**3×–10× più poligoni**, passaruota, gonne, riferimenti alle ruote `p216_r000` e sottoscocca `p216_r118`) sono dentro `r218/r219` (`obj_1..obj_143`).
2. **Matematica rotta sul rig e sulle animazioni (e bug `mM()` che decapita 4 personaggi su 6):**
   - Tutte le 66 clip PS1 hanno matrici 3×3 con **`det(R) ≈ -1.007`** (spazio PS1 Y-down riflesso). Il codice JS in `l1` (`@955093`) usa `makeScale(.003,-.003,-.003) * R1` → **`det = -1`** (personaggi **specchiati destra↔sinistra e triangoli invertiti inside-out!**) e fa lerp lineare elemento-per-elemento sulla matrice 3×3 invece di **SLERP su quaternioni**.
   - In gara, `mM()` (`@784529`) filtra con `/^p(\d\d)$/.exec(a.name) && a.isMesh`: **`GLTFLoader` trasforma ogni parte multi-materiale in un `THREE.Group`** (`p00` con figli `p00_1`, `p00_2`...), quindi scarta silenziosamente **`p00` (testa)** di **Paolo, Gus, Mbelle e Noodles**, oltre a **`p03` (bacino)** e **`p06/p07` (avambracci)** di Gus!
3. **Caos di asset, patch sovrapposte e drift tra repo sorgente e deploy:**
   - Questo repo è **solo build statica** (mancano `src/`, `tools/`, `docs/`, `package.json`, CI, test, source map): ogni round AI finisce per "patchare alla cieca" o mergiare cartelle isolate (`opencode` `/tmp` path leak in [manifest.json](../rom-assets/r8/rival/manifest.json)).
   - **436 file su 707 (62%, 7.78 MB)** sono **orfani** (mai caricati): inclusi `r8/npcs/` (100% morto — il JS usa mesh inline!), `r9/npcs/`, `r8/traffic/traffic_r184_truck_full.glb` (100% morto!), `r7/pickups_v/` (resuscitato per errore nell'Hotfix `0.8.8` `c2417b0`), `r6/rider/`, `models/riders/`, 136/138 file di `r6/textures/`, 14/28 `traffic_*.glb`, 6/7 scooter GLB, 9/9 `pickup_*.glb`, `menu.ogg`/`results.ogg`.
   - I commit **dichiarano fix non veri**: es. `5099013` scrive *"build 63"* mentre il bundle è **`build 64`**; `c2417b0` parla solo di *"camion slot069 nero"* ma committa 29 file orfani; 4 round consecutivi dichiarano *"fix ruote"* ma **`qM()` forza ancora `wheels:[]`** e tutti i 15 `traffic_*.glb` patchati hanno **1 solo nodo** e **zero `NORMAL`**.
4. **Fattori di scala incompatibili fra loro (`0.003` → `0.010 m/unit`, fino a +150% di errore!)** e `COLOR_0` sovraesposto (`4.555` lineare per `0xff`) + **`lv()` che moltiplica il blu del tunnel ×`7.0`**.
5. **Mancanza di un gate visivo/audio automatizzato side-by-side** (PS1 Mednafen vs Remake Chrome sugli stessi frame/timestamp di Margherita).

---

## 2. Confronto Diretto Live: PS1 Originale (Mednafen) vs Remake Web (`v0.8.11 build 64`)

![PS1 originale — Titolo italiano (i_30)](./comparisons/i_30.png)

![Remake web — Titolo (02_title)](./comparisons/02_title.png)

![PS1 originale — Sottomenu RADIKAL italiano (i_33)](./comparisons/i_33.png)

![Remake web — Iniziali dietro alle gambe (05_initials)](./comparisons/05_initials.png)

![PS1 originale — Albert char select animato (i_36)](./comparisons/i_36.png)

![PS1 originale — Box 3D MARGHERITA (i_43)](./comparisons/i_43.png)

![Remake web — Sofia cosce fuse e gomiti staccati (c1_sofia)](./comparisons/c1_sofia.png)

![Remake web — Noodles buchi sui gomiti (c4_noodles)](./comparisons/c4_noodles.png)

![PS1 originale — Partenza LET'S GO!! Margherita (i_54)](./comparisons/i_54.png)

![Remake web — PAOLO senza testa in gara (inrace_paolo)](./comparisons/inrace_paolo.png)

![Remake web — GUS senza testa, senza bacino, senza avambracci + LET'S GON (inrace_gus)](./comparisons/inrace_gus.png)

![Remake web — MBELLE senza testa (inrace_mbelle)](./comparisons/inrace_mbelle.png)

![PS1 originale — Rettilineo iniziale Margherita con bus, furgone POSTA, cane, rivale (i_55)](./comparisons/i_55.png)

![Remake web — Rettilineo iniziale Margherita con maniche punteggiate e collo staccato (w_s0026_dog)](./comparisons/w_s0026_dog.png)

![PS1 originale — Furgone verde POSTA, ambulanza, cane in salto (i_56)](./comparisons/i_56.png)

![PS1 originale — Crash frontale con ribaltamento scooter e pizza morsa (i_58)](./comparisons/i_58.png)

![Remake web — Scooter che penetra dentro il bus arancione (12_race_3s_left)](./comparisons/12_race_3s_left.png)

![PS1 originale — Auto gialla obj_6 con ruote 3D e ombra (i_59)](./comparisons/i_59.png)

![PS1 originale — Tunnel dorato Margherita con luci coniche e pizza spezzata in due (i_60)](./comparisons/i_60.png)

![PS1 originale — Taxi giallo e 4 barriere oblique bianche/rosse (i_63)](./comparisons/i_63.png)

![Remake web — Tunnel con tint blu sballato (b*7.0) e taglio nero sull'asfalto (16_race_12_5s)](./comparisons/16_race_12_5s.png)

### Elenco Esaustivo delle Differenze Riscontrate (PS1 Originale vs Remake Web)

> **Correzioni di onestà ottenute SOLO avviando la PS1 originale** *(cose da NON "fixare" per errore!)*:
> - L'**ombra nera triangolare sotto la ruota posteriore** dello scooter **esiste davvero su PS1** (`i_54`, `i_55`, `i_60`, `i_65`).
> - Il **riquadro rosso semitrasparente dietro `SCORE / BEST LAP / LAP TIME`** **esiste davvero su PS1**.
> - L'**icona circolare pizza in basso a sinistra** **esiste davvero su PS1 in modalità `RADIKAL`** (`i_54..i_65`, assente solo in `ARKADE`!).
> - La voce **`ARKADE`** è scritta con la `K` anche sull'originale (`i_30`); la `X` rossa sul logo `BIKERS` sfiora il bordo nero anche sull'originale.
> - La camicia bianca interna di Albert in char select ha quel motivo anche sull'originale (`i_36`).

| Area | Severity | PS1 Originale (Mednafen, Margherita / Italiano) | Remake Web (`v0.8.11 build 64`, Chrome headless) | Causa Esatta (File / Offset) |
|---|---|---|---|---|
| **Personaggi in gara (4/6 decapitati)** | **P0** | Tutti i 6 piloti hanno testa, casco, busto, bacino, braccia e gambe integri (`i_54`, `g_37`). | **Paolo, Gus, Mbelle, Noodles sono senza testa** (solo un moncherino di collo!). **Gus** ha anche un **buco trasparente in vita** e **avambracci mancanti/staccati**. | `mM()` (`@784529`) usa `/^p(\d\d)$/.exec(a.name) && a.isMesh`, scartando ogni `THREE.Group` multi-materiale (`p00` per Paolo/Gus/Mbelle/Noodles, `p03/p06/p07` per Gus). |
| **Personaggio Albert in gara** | **P1** | Maniche bianche a righe orizzontali grigie nitide; testa/capelli/casco arancioni uniti al gilet senza buco; ginocchia aperte in sella (`i_55..i_65`). | Maniche **puntellate di statica nera/grigia**; **gap/puntino collo** tra casco piatto arancione e gilet; gambe chiuse/rigide; su portrait mobile **triangolo piatto sporgente dal gomito sinistro**. | `rider_r702_albert_rig_r9.json` + remap UV sbagliato + `head_scale`/`arm_scale` riapplicati due volte + `hideHands:true`. |
| **Selezione personaggio (mesh + anim)** | **P1** | Modelli uniti senza buchi e **animati in idle** (`i_36`, `g_33`: postura viva, spostamento bacino, pugno al petto). | **Statici come cartonato** (A-pose rigida!). **Sofia/Mbelle**: cosce fuse insieme, gomiti contorti, mano sx sparita. **Noodles**: buchi neri sui gomiti (22 quad skippati). **Gus**: braccia staccate a tubo. | `l1` (`@955093`) ha `det = -1` (mirror L↔R + winding invertito); `U1` (`@955962`) fa lerp lineare sulla 3×3 invece di SLERP; `r699` (1 quad) e `r700` (22 quad) scartano `vf0_lo ∈ {55, 79, 81}`; `COLOR_0` mancante. |
| **Ruota Iniziali** | **P1** | Ruota lettere davanti/attorno ai piedi leggibile e pilota che reagisce. | Le lettere `A B C` passano **dietro alle gambe arancioni di Paolo** (`05_initials.png`), illeggibili. | Z-order/layering errato in `D_` (`@947k`). |
| **Animazioni in-game (partenza, piega, calcio, crash, consegna)** | **P0** | Start `i_54`: gamba destra **slanciata alta sopra la sella** (`r49 INICIO`). Crash `i_58`: **ribaltamento violento dello scooter in aria** + pilota a gambe all'aria (`r43 CFRENTE`). Rimbalzo laterale `i_59` (`r44/r45`). | **100% angoli di Eulero inventati a mano!** Zero ribaltamento in crash (`12_race_3s_left.png` entra dentro il bus!), start bloccato `2.1 s` (`Rw=2.1`) con curva `launchAuto` finta. | Tutte le **43 clip `r36..r78` + 14 `r117..r173` non sono state estratte**; `xM/m5/yM/vM` (`@787470..793003`) usano solo Eulero e `Pt.assets.rig` (Albert) per tutti. |
| **Mappatura `ok_anim` char select** | **P1** | Ogni personaggio ha la sua esultanza (`r775 ok`, `r778 SofiOK`, `r779 GusOK`, `r780 WolfOK`, `r781 BelleOK`). | `ok_anim` in `anims.json` e `C_` (`@947439`) usano `{paolo:776, sofia:778, gus:776, mbelle:778, noodles:776, albert:776}` (`r776 rtyr` finisce accovacciato!). | Errori in `anims.json` e `C_`. |
| **Rivale in gara** | **P1** | Rivale con livrea propria (rosso/verde/bianco), posturaPulita e animazione start sincronizzata (`i_54`, `i_55`). | Sempre `albert` ricolorato via UV-mask (`r8/rival`), con una **stecca/braccio grigio rigido** che spunta di traverso (`inrace_paolo.png`, `mobile_portrait_inrace.png`). | `SM()` (`@794539`) hardcoda `isRival ? "albert"`; `r8/rival` è un recolor da screenshot, non la palette reale (`r818+0x000`). |
| **Veicoli traffico + ruote** | **P0** | **Modelli full-detail `r218/r219`** (3×–10× più poligoni!): Polizia `obj_1` **45 poly** (`m_52`), Auto gialla `obj_6` **30** (`i_59`), Taxi `obj_5` **58** (`i_63`), Bus arancione `obj_143` **51** (`i_55`), Furgone POSTA `obj_15` **30** (`i_56`). Tutti con **ruote 3D rotonde**, passaruota e **ombra a terra**. | Usa shell **low-LOD `r176..r211` (5–17 quad!)** senza ruote native. **ZERO ruote che girano** (`qM()` hardcoda `wheels:[]`; 1 solo nodo per GLB!). 15 GLB patchati a mano hanno **zero `NORMAL`**. **Bus arancione `r188`** affonda col paraurti e ha **quadrati neri opachi** al posto delle ruote (`p216_r000` RGB senza alpha). **`r184_camion_beige`** doppio-caricato, ruote a metà rimorchio e nessuna ruota sulla cabina! 8 veicoli attivi (`r178,185,187,193,197,207,209,210`) **senza ruote affatto**. | `U8`/`FM()`/`qM()` (`@810900..819400`) + `fw` (`@1522536`); `r8/traffic/traffic_r184_truck_full.glb` è orfano e mai usato. |
| **Collisioni veicoli** | **P0** | Rimbalzo fisico + scintille/flip senza compenetrare (`i_58`, `i_59`). | Lo scooter **penetra fisicamente dentro il bus arancione**, camera dentro la mesh (`12_race_3s_left.png`). | Bounding box/risposta urto + camera clipping (`Sb`). |
| **NPC (Cane, Runner, Pedoni, Caffè)** | **P0** | Cane arancione (`r219` blk 10, **11 parti**) che **salta e corre animato** con `r72/r73` (`i_56`). Runner/pedoni **16 parti** con `r55..r64, r76..r77`. | `r8/npcs/*.glb` e `r9/npcs/` **mai caricati** (appiattiti a 1 nodo statico!). Cane **scivola oscillando** (`sin(s*2)*0.1`). Runner swap a **omino a cubi procedurale (`Wv`)**. Signora/uomo Caffè immobili. | `Z8`/`Wv`/`qv`/`Xv` (`@1452960..1468962`). |
| **Vetrina Caffè & trasparenze cutout** | **P1** | Trasparenze pulite su vetri, alberi, cartelli, ringhiere, ruote. | In `world1_objects.glb` **tutti i 95 materiali sono `OPAQUE` (`MASK: 0`)** nonostante **22 PNG RGBA con `alpha==0`**. `$y()` imposta `alphaTest: 0` → rettangoli neri opachi! Zero `NORMAL`, `COLOR_0` sovraesposto. | Exporter `world1_objects.glb` + `$y()` (`@1344580`). |
| **Tunnel & Illuminazione mondo** | **P0** | Tunnel Margherita **caldo GIALLO-AMBRA/DORATO** con coni di luce gialla sulle pareti, asfalto marrone caldo e righe gialle (`i_60`, `i_63`, `i_65`). | Tint completamente stravolto: **`lv()` moltiplica il blu di `p212_r008` ×`7.0`**, `wall1` blu ×`2.5`, `road` blu ×`2.45`! Sommato a `Aa*Ea=(1.38,1.421,1.187)` e `COLOR_0` lineare `4.555` (`(rgb/128)^2.2`) + taglio nero netto sull'asfalto (`16_race_12_5s.png`). | `lv()`/`dv()` (`@1352543..1364000`). |
| **Rampe & Barriere oblique** | **P1** | **4 barriere jersey rosse/bianche 3D (`id126`)** con catarifrangenti gialli/rossi ben visibili all'incrocio del tunnel (`i_63`, `i_64`). Rampe/salti coerenti con il tracciato (`finishJump` finale). | `j_.ramps` = **`[]`**. Solo `finishJump: K_` (`s=1412..1441`) con curva solo-fisica (`_updateFinishJump`). Barriere/oggetti statici non-`Jy` (`85,87,94,98,99,103,126`) **21.9% troppo piccoli** (`0.003125` vs `0.004 m/unit`)! | `j_` (`@1201760`), `ov()` (`@1347435`). |
| **Cubi Pickup** | **P1** | Cubi 3D reali (`obj_35/39/40`, `2.0×1.6×2.0 m` @ `0.004`), palette e texture fedeli (`evidence_native_time_pass.png`). | Ignora tutti i `pickup_*.glb` e `r7/pickups_v/`. Usa `BoxGeometry(4,3.2,4)` (**+100% troppo grande!**; GLB addirittura `5×4×5 m`, **+150%**!). **`tile_bonus.png` è in realtà `helmet_visor` nero al 66%** ma ha i tappi bianchi `p6.bonus=[248,248,248]`! Hack `Object.defineProperty(position, "y")` (`cw`). Doppio trigger `extra_time`. | `lw()`/`cw()`/`$8`/`bl` (`@1483057..1486200`). |
| **Fattori di scala unificati** | **P1** | `1 PS1 unit ≈ 1/256 m` (`0.00390625`) ovunque, non `1 cm`. | Caos totale: NPC `0.003` (**-25%**), statici non-`Jy` `0.003125` (**-21.9%**), scooter `r7` `0.00345` (**-13.8%**), mondo `0.00390625`, veicoli `0.004`, pickup runtime `0.008` (**+100%**), pickup GLB `0.010` (**+150%**). | Manifest R6/R7/R8 + `g5` (`@1191213`). |
| **Audio & SFX (MOTORE MUTO + `.ogg` incollati!)** | **P0** | **2 banchi SPU completi (64 sample)**: motore continuo (`r35[23]`), loop rev/turbo/skid (`r35[24]`), loop secondario (`r35[37]`), 61 one-shot puliti @ `0x078D`, musica XA intera (165.8 s per `race.ogg`). | **Motore, kick, turbo, skid, freno, salto, atterraggio, clacson, vetri, chime pickup = COMPLETAMENTE MUTI!** Slider `MOTORE` morto. **`bonus.ogg` (soldi!) inizia col crash auto `r35[2]`**; `power_kick.ogg`, `turbo_voice.ogg`, `win.ogg`, `yeah.ogg`, `ah.ogg`, `high_speed.ogg`, `shout_long_05.ogg` (5 sample!) incollati tra loro; `countdown.ogg` **non esiste in ROM**; `trackname_10_margherita_2.ogg` è `r35[22]` (banco sbagliato!); `loopEnd` taglia **3.8–10.3 s** di musica XA; tutti gli XA/STR piccano **+1.9/+2.9 dBFS**; `_duckMusic` fa risalire il volume prematuramente. | `audio/manifest.json`, `jb` `SampleAudioEngine` (`@1986000..2018500`), `bS` (`@2019469`). |
| **HUD, Font & Icona Pizza** | **P1** | **`LET'S GO!!`** nitido con **2 `!`** (`i_54`, `g_37`). **Icona pizza in basso a sinistra si spacca in due metà** rotanti con briciole (`i_58..i_65`). Niente badge versione. | **`"LET'S GO!"`** con 1 `!` spesso che si legge **`LET'S GON`** (`inrace_gus.png`). **Icona pizza** scurisce solo gli spicchi invece di spaccarsi in due. **Badge `logo_rb_green_frame*.png`** mostra un quadrato verde neon rotto su Boot e Pausa. **`v0.8.11 · build 64`** sopra il titolo. `hud-arrow` `upleft` usa la freccia piatta invece della diagonale. `hud-pause` invisibile (`opacity:0`). | `@1879264`, `@754628`, `index-CVvSTGWb.css`. |
| **Schermata Titolo & Box 3D Margherita** | **P1** | Titolo nitido (senza blur), **`ARKADE` / `RADIKAL` / `2 GIOCATORI` / `OPZIONI`** → sottomenu **`INIZIA / CARICA / PALMARES / INDIETRO`** (`i_33`) → **box 3D `MARGHERITA` che si apre** (`i_43`). | BG sfocato, ombra rossa doppia sulle voci, `D` di `ARKADE` quasi `C` (`ARKACE`), `CONFER MARE` con kerning errato, salta sottomenu/box 3D direttamente a char select e poi frame 2D `margheri`. | `r_` (`@932004`), `Xb` (`@1961624`). |
| **Controlli & `autoGas` / Boot / Debug** | **P2** | `GAS+FRENO` comportamento univoco; `teleport` coerente. | `index.html` hardcoda `#opt-autogas`=`SÌ` e `Gg.autoGas=true` (freno cancella gas, **contraddicendo `#opt-help`!**), mentre `main.js` default `autoGas:false`. `window.__RB.teleport()` **non aggiorna lo yaw della camera** (ti lascia girato contro il muro!). Boot CD CSS tagliato/ruotato male. | `index.html`, `Gg`, `xS`, `debugSetProgress`. |

---

## 3. Specifiche Binarie Definitive (Zero Guesswork per gli Agenti AI)

Queste specifiche sono state verificate byte-per-byte e matematicamente su `DATA.BIN` (59,082,772 B) e `SLES_019.43` (337,920 B):

### 3.1 `DATA.BIN` & Tabelle Master (`SLES_019.43` + `r818` + `r817`)
- **TOC:** `SLES_019.43@0x38bdc..0x3a5dc` → **832 × `{u32 off, u32 size}`** (819 pieni `r0..r818`, 13 vuoti `r819..r831`, 0 gap non-zero).
- **XOR:** **SOLO `r0`** ha i primi `2048 B` XOR'd con `(0x67, 0x70)` (duplicato di `r1`). `r1..r818` sono in chiaro, non compressi.
- **Tabelle in `r818` (overlay codice in-game, 530,452 B):**
  - `r818+0x000000` (7 × 32 B): tabella **piloti/rider in-race** `[r8, body(r1..r7), r9, r10, r11, texA, texB, hiRig(r29..r34)]`.
  - `r818+0x05a490`: 7 `.STR` dei mondi (`\MARGHERI.STR;1`..`\AMERICA.STR;1`).
  - `r818+0x05a854` (34 × `0x6c` B): **Margherita Stage 1 = `e0`** → `g1=[212,213,214,215]`, `g2=[218,216,217,220,221,222,219]`, `g3=[225,223,224,227,228,229,226]`.
  - `r818+0x0609b8` (7 × 36 B): **7 kit scooter `r113..r175`** (9 risorse per kit: `[texA, texB, body, accMulti, anim1, accSmall, anim2, wheelF, wheelR]`). Note: `r754` non è "packed", è uguale a `r139` salvo 515 B con puntatori RAM sporchi.
  - `r818+0x064018` (36 × 16 B): **tabella traffico `r176..r211` ↔ ID oggetto in `r218/r219`**.
- **Tabella in `r817` (overlay frontend, 389,284 B):**
  - `r817+0x0347e0` (30 × 4 B): **font/icone 3D estrusi `r782..r811`** (`r782..r807` = `A`–`Z`, `r808` = `.`, `r809..r811` = 3 icone UI).
- **Path & collision mask di Margherita:**
  - `r214` (e tutti i 38 grafi): **`file_size = 12 + (n1 + n2) * 244 + 120`** (`r214`: `n1=188`, `n2=48`, header `u32(0x20), u32 n1, u32(0)`, footer 120 B zeri).
  - `r215` (collision nibble mask, 405,000 B): **`450 byte × 900 righe = 900 × 900 nibble`** (correlazione verticale `0.5912` a stride 450, `0.0000` altrove).

### 3.2 Formato Rig & Animazioni PS1 (100% Verificato su 19 Rig e 66 Clip)
- **Rig (`r698..r703`, `r767..r772`, `r1..r7`, blocchi NPC in `r219`):**
  - Header `40 B`: `u32 nparts, u32 flags, u32 a2, u32 a3, i32 bbox[6]`.
  - Tabella parti: `nparts × 24 B` da offset `40` (`+0 poly_cnt`, `+20 byte_offset`).
  - Header gruppo `16 B` (`+8 u16 marker` per-file, `+12 u32 next_group_off`).
  - Ogni poligono: `4 × 8 B` vertici (`i16 x,y,z; u16 vf`; **`vf0 & 0xff` = indice texture record**), `4 B` cmd (`0x08/0x0c`), `u32 next_off`, `u32 tex_word`, GPU packet (`0x24` FT3 28B, `0x2c` FT4 36B, `0x34` GT3 40B, `0x3c` GT4 48B).
  - **ORDINE UV QUAD:** sempre PS1 Z-order **`(0, 1, 3, 2)`** (mai euristica bow-tie!).
  - **ESPORTARE SEMPRE `COLOR_0`** (Gouraud `0x3c/0x34` e tint flat `0x24/0x2c`, scala corretta lineare `rgb/128` senza esponente doppiamente applicato!).
  - **Fix `vf0_lo >= 10` (`55, 79, 81`):** risolvere per `r699` Paolo (1 quad `p03`) e `r700` Noodles (22 quad `p00..p13`) usando il pack condiviso/tile globali (`k708_r079`/`r081`).
  - **NPC `r219` da esportare multi-parte (NON flatten!):** `blk 10` dog (11 parti, 56 poly), `blk 26` runner (16 parti, 68 poly), `blk 24` ped_heavy (16 parti, 78 poly), `blk 28` ped_blue (16 parti, 68 poly).
- **Animazioni (`r36..r78` [43], `r117..r173` [14], `r773..r781` [9] = 66 clip):**
  - Header `264 B`: `u32 nframes, u32 n2, char name[256]`.
  - `groups = (nframes // 4) + 1`, stride **4 frame @ 50 Hz**.
  - `nparts = (file_size - 264) // (groups * 16)` (intero esatto su tutte le 66!).
  - Record `16 B`: `struct.unpack('<9b B 3h', rec)` (`R = r/127.0` row-major, ignora `rec[9]`, `t = [tx, ty, tz]`).
  - **Gerarchia PIATTA (no parent-child!):**
    - Spazio PS1 (errore medio giunti `6.13 u` su `r775`, **`4.06 u`** su `r774`, vs `111.48 u` per `R^T` e `378.27 u` per `-t`): `p_ps1 = R @ p_rest + t`.
    - **Conversione glTF Y-up, front `-Z`, `det = +1` (OBBLIGATORIA!):**
      ```
      M_gltf = diag(-s, -s, -s) @ [ R | t ]
      ```
      *(Poiché `det(R) ≈ -1.007` su tutte le 66 clip, `det(diag(-1,-1,-1)) * det(R) = +1`!)*
    - **Interpolazione:** convertire `diag(-1,-1,-1) @ R` in **quaternione** per ogni keyframe e fare **SLERP** (con fix emisfero) + lerp lineare su `t_gltf = -s * t`.
  - **Mappa `ok_anim` corretta:** `paolo: 775`, `albert: 775`, `sofia: 778 (SofiOK)`, `gus: 779 (GusOK)`, `noodles: 780 (WolfOK)`, `mbelle: 781 (BelleOK)`. Idle/hover: `r773 (bjhbj)`, `r774 (select)`. Calcio: `r777` (menu) vs `r52` (in-game).
  - **Clip in-game chiave per Margherita:**
    - Pilota (16p): `r49 INICIO`, `r50 EMPUJA`, `r39 IZQUIERDA`, `r40 DERECHA`, `r41 INCLIN`, `r36 DER_DER`, `r37 DER_IZQ`, `r38 SLT_BIEN`, `r42 DESCALA`, `r43 CFRENTE`, `r44 cizq`, `r45 cder`, `r46 CHOFRESM`, `r47 PATIZQ`, `r48 PATDER`, `r51 BAJAR`, `r52 PATADA`, `r54 ENTREGA`, `r65 lder`, `r66 lizq`, `r67 inicio_ruedaarr`, `r68 bucle_ruedaarr`, `r69 lruedaf`, `r70 ESQUELMOVE`.
    - Pedoni (16p): `r55..r60` (`h_anda/azom/corre/empuja/salta/sent`), `r61..r64` (`h_g_*`), `r76 SALTO_TIO`, `r77 SALTO_GORDO`.
    - Cane (11p): `r72 perro_anda`, `r73 perro_corre`. Box (3p): `r78 CAJAANIM`. Ratto/Pipistrello: `r74/r75`. Fiamme/scooter: `r117..r173`.

### 3.3 Audio SPU Raw (`r35` + `r816`) & `WAVE.XA`
- **Pitch hardware:** `note=0, sample_note=0x0d00 (13 semitoni)` → `round(4096 * 2^(-13/12)) = 1933 = 0x078D` (`0.471923828125 × 44,100 = 20,811.84 Hz`).
- **Bank 0 (`r816`, frontend/menu):** `DATA.BIN@0x03721800` (`351,440 B`), **23 sample**, tabella offset **`SLES_019.43@0x38a38`** (RAM `0x80048238`).
  - Confermati: `r816[0]` = `letter_press_ps1` (NCC `+0.9756`), `r816[1]` = `letter_move_ps1` (`+0.9289`), `r816[9]` = `sofia_ok` (`+0.9906`), `r816[10]` = `woo` (`+0.9869`), `r816[12]` = `margherita_1`.
- **Bank 1 (`r35`, in-game Margherita):** `DATA.BIN@0x00085800` (`495,520 B`), **41 sample**, tabella offset **`SLES_019.43@0x38994`** (RAM `0x80048194`).
  - **3 LOOP HARDWARE (`StartLoops` @ `0x80022330`):**
    - **Voci 0/1 → `r35[23]`** (`0x045f10`, 5,248 B, `0.441 s`) — **loop motore scooter**.
    - **Voce 2 → `r35[24]`** (`0x047390`, 4,032 B, `0.339 s`) — **loop rev/turbo/kick/skid**.
    - **Voce 3 → `r35[37]`** (`0x06b9d0`, 11,824 B, `0.994 s`) — **loop secondario/sirena/ambient**.
  - Confermati: `r35[2]` = `crash_hit_ps1` (`+0.9563` — **erroneamente incollato dentro `bonus.ogg`!**), `r35[8]` = `dog_hit_ps1` (`+0.7127`), `r35[18]` = `crash_graze_ps1` (`+0.9801` — **incollato dentro `ah.ogg`!**), `r35[28]` = `ped_hit_ps1` (`+0.8420`), `r35[31]` = beep puro `3,272 Hz` (`0.231 s`), `r35[32]` = `times_up` (`+0.9666`), `r35[22]` = `yeah` (erroneamente usato anche come `trackname_10_margherita_2`!).
- **`WAVE.XA`:** `ch0` = `race.ogg` (`165.8133 s` — fix `loopEnd` da `155.5` a `165.8`!), normalizzare picchi `≤ -1 dBFS` (attualmente `1.21–1.40`!).

---

## 4. Master Prompt Pronto per la Tua AI (usa `/spawn`!)

> **Come usarlo:** copia e incolla il blocco qui sotto nella sessione della tua AI sul **repository sorgente** (quello che contiene `src/`, `tools/`, `package.json` — NON il repo solo-dist GitHub Pages!). Assicurati che l'AI abbia accesso a:
> - `/Users/davidebarbieri/Downloads/Radikal Bikers (Europe) (En,Fr,De,Es,It).7z`
> - `/Users/davidebarbieri/Downloads/PSX_bios.zip` (usare **`SCPH7502.BIN`**, MD5 `b9d9a0286c33dc6b7237bb13cd46fdee` — *non* `SCPH5502.BIN` che è bad dump!)
> - `mednafen` (già installato via Homebrew in `/opt/homebrew/bin/mednafen`) + `ffmpeg` + Google Chrome.

```text
OBIETTIVO: Parità totale 1:1 tra Radikal Bikers PS1 originale (SOLO Percorso 1: MARGHERITA, World 1 / Stage 1, e0 = r212..r229, lingua Italiana, modalità RADIKAL) e il nostro remake web.

PRIMA DI TUTTO — REGOLE ASSOLUTE (anti-vicolo cieco):
1. Usa "/spawn" per lanciare agenti multipli in parallelo con ownership esclusiva dei file (nessuna sovrapposizione!).
2. VIETATO inventare angoli di Eulero a mano, VIETATO fare curve-fitting su screenshot per NPC/pilota/camion, VIETATO applicare recolor UV-mask se esistono dati reali in DATA.BIN, VIETATO applicare la vecchia "Regola R9: nessun wavdump = MUTO". La fonte di verità è DATA.BIN + SLES_019.43 + catture reali Mednafen (SCPH7502.BIN).
3. Scala UNIFICATA ovunque: 1 PS1 unit = 1/256 m (0.00390625 m) oppure 0.004 m/raw (differenza 2.4%, scegli UNA costante globale PS1_TO_M e applicala a mondo, oggetti, veicoli, scooter, rider, NPC e pickup!).
4. Ogni agente deve pubblicare script riproducibili in tools/ps1_extract/ (zero path /Users/crosta o /tmp/opencode nei manifest!), nessun file orfano lasciato in public/rom-assets/, e zero claim "fatto" senza evidenza automatica (test + screenshot side-by-side Mednafen vs Chrome).
5. Non toccare mondi 2..7 (Capricciosa..Americana) né custom/tracks/ in questa wave: parità prima su MARGHERITA e0!

---

WAVE 0 — FONDAMENTA (1 agente master, blocca Wave 1 solo per l'estrattore base):
/spawn extract-core
- Estrai in una dir scratch gitignored: SLES_019.43, DATA.BIN, WAVE.XA e *.STR dal .7z originale.
- Scrivi tools/ps1_extract/toc.py che legge la tabella TOC SLES_019.43@0x38bdc (832 x {u32 off, u32 size}), gestisce l'XOR di r0 (solo primi 2048 B ^ 0x67,0x70) ed espone helper per:
  - tabelle r818 (+0x000000 rider, +0x05a854 stage e0, +0x0609b8 scooter kit, +0x064018 traffic IDs)
  - tabelle SPU SLES_019.43 (+0x38994 Bank 1 r35 [41 sample], +0x38a38 Bank 0 r816 [23 sample])
  - r817+0x0347e0 font 3D (r782..r811).
- Aggiungi un check SHA-1 / count che fallisca se qualche file sorgente manca.

---

WAVE 1 — 6 AGENTI IN PARALLELO CON /spawn (ownership disgiunta!):

/spawn anim-pipeline
Scope esclusivo: tools/ps1_extract/extract_anims.py, public/rom-assets/ps1/anims/, src/ps1_anim_player.js
- Estrai TUTTE le 66 clip PS1 da DATA.BIN: r36..r78 (43 in-game), r117..r173 (14 scooter/fiamme), r773..r781 (9 menu).
- Formato esatto: header 264 B (<II 256s -> nframes, n2, name), groups = (nframes // 4) + 1, nparts = (sz - 264) // (groups * 16), record <9b B 3h (R = r/127.0 row-major, ignora rec[9], t = [tx,ty,tz]). Verifica assert intero esatto su tutte le 66 clip.
- Crea src/ps1_anim_player.js con gerarchia PIATTA (zero parent-child!):
  - M_gltf = diag(-PS1_TO_M, -PS1_TO_M, -PS1_TO_M) * [R | t]  (OBBLIGATORIO: det(R) ≈ -1.007 => det(M_gltf) = +1! Elimina il bug det=-1 di l1 @955093 che specchia L<->R e inverte il winding!).
  - Converti ogni keyframe R_gltf in Quaternione e fai SLERP (fix emisfero) + lerp lineare su t_gltf = -PS1_TO_M * t a 50 Hz.
- Fix mappa ok_anim: paolo:775, albert:775, sofia:778, gus:779, noodles:780, mbelle:781 (idle: 773, hover: 774, calcio menu: 777, calcio gara: 52).
- Gate: script test matematico che verifica errore giunti medio <= 12 u su tutti i 6 piloti, cane (r72/r73), runner (r55), ped_heavy (r61), e det(M_gltf) == +1 su tutte le 66 clip.

/spawn rider-rigs
Scope esclusivo: tools/ps1_extract/extract_riders.py, public/rom-assets/ps1/riders/, src/r7_rider.js (o modulo rider)
- Estrai TUTTI i 6 personaggi sia high-poly char-select (r698..r703, pack 697) sia in-race (r1..r7 + tex r15..r28 + r29..r34 via tabella r818+0x000000, più varianti r767..r772 per confronto). Verifica r697 vs r15..r28 in VRAM Mednafen anche per determinare la vera palette del RIVALE (basta UV-mask recolor r8/rival!).
- Parser rig esatto: header 40 B, part table nparts*24 B, group header 16 B (marker dinamico a +8 per ogni file!), poligoni con vf0_lo = tex record index, ordine vertici quad PS1 Z-order (0,1,3,2) senza euristica bow-tie, esporta COLOR_0 Gouraud/flat RGB (normalizzato rgb/128!) e DoubleSide.
- Risolvi vf0_lo in {55, 79, 81} (tile globali/condivisi k708_r079/r081) così Paolo perde 0 quad (non 1) e Noodles perde 0 quad (non 22: spariranno i buchi sui gomiti!).
- BUG P0 OBBLIGATORIO da fixare in mM(): supportare THREE.Group multi-materiale (ricorsione dentro i figli Mesh di ogni nodo /^p(\d\d)$/ invece di `&& a.isMesh`!). Questo restituisce istantaneamente la testa a Paolo, Gus, Mbelle, Noodles, più bacino p03 e avambracci p06/p07 a Gus!
- Rimuovi Albert r702 condiviso per tutti, rimuovi doppio head_scale/arm_scale, rimuovi hideHands:true, rimuovi maniche punteggiate di Albert (usa il rig/tex reale r818+0x000000 + r3/r34 -> niente buco sul collo!).
- Collega il pilota e il rivale a src/ps1_anim_player.js usando le clip reali: r49 INICIO, r50 EMPUJA, r39/r40 IZQUIERDA/DERECHA, r41 INCLIN, r36/r37 DER_DER/IZQ, r38 SLT_BIEN, r42 DESCALA, r43 CFRENTE (flip scooter!), r44/r45 cizq/cder, r46 CHOFRESM, r47/r48 PATIZQ/DER, r51 BAJAR, r52 PATADA, r54 ENTREGA, r65/r66 lder/lizq, r67..r69 wheelie, r70 ESQUELMOVE.
- Gate: screenshot Chrome dei 6 piloti sia in char select sia in gara a t=0.6s, t=1.8s (INICIO), t=4s (guida), crash frontale (CFRENTE). 0 parti mancanti, 0 personaggi senza testa!

/spawn vehicles-wheels
Scope esclusivo: tools/ps1_extract/extract_vehicles.py, public/rom-assets/ps1/vehicles/, loader veicoli/traffico
- Sostituisci le shell low-LOD r176..r211 (5–17 quad!) con i VERI modelli full-detail di Margherita da r218/r219 usando la tabella r818+0x064018 (3x–10x più poligoni: obj_1 polizia 45p, obj_2 auto_verde 36p, obj_3 bianca 40p, obj_4 rossa 51p, obj_5 taxi 58p, obj_6/7 gialla/viola 30p, obj_13 ambulanza 35p, obj_15/17 posta/securita 30p, obj_18 tow truck rampa 46p, obj_21 tony pizza 41p, obj_134 cotrex 64p, obj_135 bus_bianco_px 34p, obj_139 rimorchio 44p, obj_140 cab_giallo 34p, obj_141/142 bus 43/46p, obj_143 bus_arancione 51p)!
- Estrai separatamente le ruote reali (p216_r000..r003) con CANALE ALPHA RGBA reale (CLUT 0x0000 trasparente -> alphaMode MASK, MAI RGB opaco nero come il vecchio r188!) e crea veri nodi figli `WheelFL`, `WheelFR`, `WheelRL`, `WheelRR` + ombra di contatto piatta sotto ogni veicolo.
- Estrai il camion completo slot069/086 (cabina r185/obj_140 + rimorchio r184/obj_139) con ruote sia anteriori sulla cabina sia posteriori sul rimorchio. Elimina traffic_r184_camion_beige.glb doppio-caricato e rimuovi il vecchio workaround `fw` che sporcava il custom loader iM() con regex PS1!
- Tutti i materiali veicoli: unlit MeshBasicMaterial con COLOR_0 preservato (e esporta comunque le NORMAL coerenti così nessun materiale può diventare nero!), alphaTest 0.5 solo dove ci sono texel alpha==0.
- Aggiorna qM() per NON hardcodare `wheels:[]`: aggancia i veri nodi ruota e falli ruotare in base alla velocità lineare!
- Allinea anche la scala di scooter_113 (kit r113..r121 completo, inclusi accessori/fiamme r116/r118/r119) a PS1_TO_M.
- Gate: test JSON sui GLB (node count ruote, alphaMode MASK, 0 normali mancanti, poly count == r219) + screenshot side-by-side di polizia, taxi, furgone POSTA, auto verde/gialla, bus arancione e camion slot069.

/spawn npcs-world-props
Scope esclusivo: tools/ps1_extract/extract_world_e0.py, public/rom-assets/ps1/world_e0/, public/rom-assets/ps1/npcs/, world/prop/pickup loader
- Mondo e0 (r213 + tex212): esporta con COLOR_0 normalizzato fedelmente a PS1 (NO linear=(rgb/128)^2.2 che spara 0xff a 4.555!). RIMUOVI gli hack di tint in lv() (b*7.0 sul tunnel p212_r008, b*2.5 wall1, b*2.45 road!) e `Aa*Ea=(1.38,1.421,1.187)`. Il tunnel di Margherita DEVE apparire caldo GIALLO-AMBRA/DORATO con coni di luce sulle pareti esattamente come i frame Mednafen!
- Oggetti r218/r219 (world1_objects): correggi l'exporter così i 22 materiali con texel alpha==0 abbiano alphaMode: MASK (e `$y()` usi alphaTest: 0.5 — fix vetrina Caffè, alberi, cartelli, ringhiere!). Unifica la scala di TUTTI gli oggetti statici (fix -21.9% per ID non-Jy: barriere id126, pali, bidoni, panchine).
- Barriere rosse/bianche id126 (4 all'ingresso tunnel) e collisioni: usa r215 decodificato (450 B x 900 righe = 900x900 nibble) e il framing esatto di r214 (12 + (n1+n2)*244 + 120) per validare corsie, bordi stradali e salti/rampe invece di magic number hardcoded. Verifica anche collisioni veicoli: zero penetrazione nel bus arancione!
- NPC multi-parte (ELIMINA gli NPC inline Z8, il runner box-man Wv, e i vecchi r8/npcs/ flat!): esporta da r219 come rig p00..p{N-1}:
  - cane (blk 10, 11 parti) -> animato con r72 perro_anda / r73 perro_corre (niente oscillazione statua!).
  - runner (blk 26, 16 parti) -> animato con r55 h_anda / r57 h_corre / r59 h_salta / r76 SALTO_TIO.
  - ped_heavy (blk 24, 16 parti) -> r61..r64, r77 SALTO_GORDO.
  - ped_blue (blk 28, 16 parti) -> r55..r60.
  - Verifica anche signora/uomo Caffè + rottura vetrina (slot 74/75, i6=104 -> Ri=106 + s6=53..70).
- Cubi pickup reali: usa i veri mesh obj_35/39/40 scalati a PS1_TO_M (~2.0 x 1.6 x 2.0 m, NON 4x3.2x4 né 5x4x5!), correggi l'icona `bonus` (r2c1 = helmet_visor nero al 66%, togli tappi bianchi!), rimuovi l'hack Object.defineProperty(position, "y"), e rimuovi il doppio play extra_time.
- Gate: screenshot side-by-side di rettilineo iniziale (cane in salto + bus + POSTA), tunnel dorato, barriere id126, Caffè, cubo pickup TIME.

/spawn audio-spu
Scope esclusivo: tools/ps1_extract/extract_audio.py, public/audio/, src/audio/SampleAudioEngine.js, audio/manifest.json
- Estrai TUTTI i 64 sample standalone direttamente da DATA.BIN usando le tabelle ESATTE di SLES_019.43 (decoded @ pitch 0x078D / 4096 = 0.471923828125 * 44100 = 20811.84 Hz, normalizzati <= -1 dBFS):
  - Bank 1 r35 (DATA.BIN@0x00085800, 495,520 B, 41 offset @ SLES+0x38994)
  - Bank 0 r816 (DATA.BIN@0x03721800, 351,440 B, 23 offset @ SLES+0x38a38)
- QUESTO RISOLVE IN UN COLPO SOLO tutti gli .ogg incollati/corrotti:
  - bonus.ogg NON contiene più il crash auto r35[2]!
  - power_kick.ogg, turbo_voice.ogg, win.ogg, yeah.ogg, ah.ogg, high_speed.ogg, shout_long_05.ogg (5 sample!), trackname_05/07, track_margherita vengono tutti separati nei veri sample standalone.
  - Elimina il falso countdown.ogg (non esiste in ROM; verifica r35[31] beep 3272 Hz).
  - Verifica tramite disassembly r818 (76 chiamate PlaySFX 0x80021ac8) e r817 (64 chiamate) lo slot esatto di ogni evento: collisione, graze, cane (r35[8]), pedone (r35[28]), salto/atterraggio, frenata/skid, vetro Caffè, clacson, pickup soldi/tempo/turbo/kick, voci pilota OK (bS: basta trackname_10 = r35[22] per Albert/Gus!).
- Cabla i 3 LOOP HARDWARE di r35 (StartLoops @ 0x80022330) nel motore audio con pitch/volume dinamico:
  - r35[23] (0x045f10, 0.441 s) -> loop motore scooter (collega finalmente lo slider #opt-engine "MOTORE"!)
  - r35[24] (0x047390, 0.339 s) -> loop rev/turbo/kick/skid
  - r35[37] (0x06b9d0, 0.994 s) -> loop secondario/sirena/ambient
- WAVE.XA: aggiorna loopEnd di race.ogg a 165.81 s (no taglio di 10.3 s!), normalizza picchi a -1 dBFS (ora 1.21–1.40), allinea gain briefing/char2..7, rimuovi fade 6/14 ms distruttivi sui loop seamless, e cancella menu.ogg/results.ogg morti.
- Fix SampleAudioEngine: `_duckMusic` usa `Math.min(currentTarget, newTarget)` invece di far risalire la musica prematuramente; fix return value async di `play()` e coda iOS Safari.
- Gate: report automatico che elenca tutti i 64 sample mappati/usati, verifica ZERO sample incollati (NCC cross-check < 0.3 tra file distinti) e verifica attiva in headless Chrome che `engineBus`, `r35[23/24/37]`, crash, cane, pedone e pickup riproducano i buffer reali.

/spawn ui-flow-parity
Scope esclusivo: src/title_screen.js, src/charselect.js, src/flow_screens.js, src/hud.js, index.html, src/style.css
- Titolo italiano: togli blur sullo sfondo, togli ombra rossa doppia sui testi menu, fixa il glyph `D` di `ARKADE` (non `ARKACE`!), fixa kerning `CONFERMARE`, aggiungi il vero sottomenu RADIKAL (`INIZIA / CARICA / PALMARES / INDIETRO`, `INDIETRO Δ`), rimuovi o nascondi di default il badge `v0.8.11` sopra la UI.
- Scelta personaggio + iniziali: porta la ruota delle lettere `A..Z / END / Spc / DEL` DAVANTI o sotto la linea dei piedi (mai dietro le gambe del pilota!). Fix performance U1 (zero allocazione di 2 array/parte/frame).
- Box 3D `MARGHERITA` (opzionale rapido ma fedele): replica almeno transizione apertura scatola pizza con mini-città 3D invece del rettangolo blu `#000059` (e rimuovi frame non-Margherita / dead code Qx).
- HUD in-race:
  - Cambia `"LET'S GO!"` -> `"LET'S GO!!"` e fixa il bitmap font dei `!` così NON si legge `"LET'S GON"`.
  - Icona pizza in basso a sinistra (modalità RADIKAL): su danno mostra morso + **spaccatura in due metà rotanti con briciole** come PS1 (`i_58..i_65`), non solo spicchi scuriti.
  - Fix `.rb-badge` (`logo_rb_green_frame*.png`): rimuovi lo sfondo verde neon rotto su Boot e Pausa (estrai il colore trasparente reale o CLUT 0x0000).
  - Fix `hud-arrow` `upleft` (usa glyph diagonale!), allinea `rpm`/`km/h` sul portrait mobile, rendi visibile il bottone pausa su touch.
- Controlli: allinea `#opt-autogas`, `Gg.autoGas`, `main.js` (`xS`) e `#opt-help` così siano 100% coerenti (su PS1 GAS+FRENO vince GAS!). Rimuovi listener `gesturestart` duplicato. Fixa `window.__RB.teleport(s, lat)` perché aggiorni subito tangente/yaw di moto E camera!
- Elimina gli hardcode Race 1 globali (`_arrowForPath`, `_updateShowcaseBreaks`, `_updateVicoloBin`).

---

WAVE 2 — PULIZIA, INTEGRAZIONE & PARITY GATE AUTOMATICO (2 agenti dopo Wave 1):

/spawn cleanup-repo
- Rimuovi tutti i 436 asset orfani (r6/rider, r6/textures non usati, models/riders, r7/pickups_v, r8/npcs, r9/npcs, r8/traffic/truck_full, menu.ogg/results.ogg, previews morti, codice morto Qx, _ensureSkidFx, branch synth morti).
- Rimuovi tutti i path assoluti privati (/Users/crosta, /tmp/opencode) dai manifest e rigenera manifest.json coherenti con SHA-256 reali e fonte in DATA.BIN.
- Sincronizza versione/build badge col commit reale (no "build 63" vs "build 64").

/spawn qa-side-by-side
- Costruisci tools/qa/compare_margherita.py che:
  1) Lancia Mednafen con SCPH7502.BIN + input deterministici su Italiano -> RADIKAL -> Albert -> MARGHERITA (e Paolo/Gus/Mbelle/Noodles/Sofia per smoke test) ed estrae frame chiave: Titolo, Sottomenu, Char Select, Initials, Start t=1.8s, Rettilineo cane t=3.8s, Van POSTA t=5.9s, Crash t=10s, Tunnel t=14s, Barriere id126 t=20s, Taxi t=24s, Pickup cube TIME.
  2) Lancia Chrome headless sul build web sugli stessi momenti/coordinate (incluso portrait mobile 390x844).
  3) Genera side-by-side PNG compositi + check hard PASS/FAIL:
     - 0 errori console, 0 HTTP >= 400
     - 0 personaggi senza testa / parti multi-materiale mancanti (check count Mesh visibili vs primitive GLB)
     - 0 veicoli con normali mancanti o alpha opaco nero sulle ruote; > 0 nodi ruota in rotazione
     - 0 materiali con texel alpha==0 impostati OPAQUE in world1_objects
     - Audio: engineLoop attivo in corsa, 0 sample incollati, 0 picchi > -0.5 dBFS
     - Colore medio pareti tunnel Margherita in fascia caldo-gialla/ambra (no tint blu!)
     - Screenshot side-by-side salvati per revisione visiva umana prima del push finale.
```

---

## 5. Artefatti di Supporto Salvati dai Subagent (in scratch)

Tutti i report e i dump intermedi usati per costruire questo piano sono già pronti in scratch (nessun file toccato nel repo):
- **Catture live PS1 (Mednafen `SCPH7502.BIN`)**: `scratch/ps1_cap/{boot_frames,gp_frames,it_frames}/` (i `.mov` raw da 2–6.8 GB sono già stati eliminati!)
- **Catture live Remake web (Chrome headless)**: `scratch/web_shots/`, `scratch/web_shots2/`, `scratch/web_shots3/`, `scratch/web_shots4/`
- **Immagini chiave incorporate qui**: [comparisons/](./comparisons/)
- **Analisi completa `DATA.BIN` / `r818` / `r817`**: `/Users/davidebarbieri/.gemini/antigravity-cli/brain/b0ff629c-4542-432e-b0d7-ce4700e24f7a/scratch/audit_databin/`
- **Analisi animazioni/rig/NPC**: `/Users/davidebarbieri/.gemini/antigravity-cli/brain/f2384d7a-7214-4604-9787-31f7d8dc07ea/scratch/audit_anim/`
- **Analisi audio SPU/XA (`r35`, `r816`, cross-correlazioni)**: `/Users/davidebarbieri/.gemini/antigravity-cli/brain/ef58db11-1a56-4d1b-863c-7249adc5afd0/scratch/audit_audio/`
- **Audit git & bundle JS**: `/Users/davidebarbieri/.gemini/antigravity-cli/brain/c399e1a8-37ed-45a1-bf2c-5537f732e307/scratch/audit_git/`

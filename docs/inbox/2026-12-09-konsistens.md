# Konsistenskontroll 2026-12-09

Automatisk nattlig jämförelse av planeringsdokumenten mot repots faktiska tillstånd
(`main` @ `c9da692`). Bara avvikelser listas. Föreslagna ändringar är **inte** gjorda.

**Baslinje som stämmer (ingen avvikelse):** `npx vitest run` ger 17 filer, 206/206 gröna.
`// OSÄKER:`-markeringarna som handoff nämner finns kvar i koden (`videoChunkRing.ts`,
`livePoseLoop.ts`, `poseEnvelope.ts`, `poseDetector.ts`, `poseTrajectory.ts`). E-1 är
fortfarande öppen, och `frameExtractor.ts:133` cappar fortfarande bara bredden till 1280.

---

## 1. Dokument som påstår något som koden motsäger

**1.1 Handoff: säkerhetsmodellen säger att quick mode skickar 600.**
`docs/swingcheck-handoff.md` → *Säkerhetsmodell*, punkt 3: "klienten får be om mindre —
quick mode skickar 600". Sedan S-48 räknar `src/lib/api.ts:34` (`maxTokensFor`) fram
`200+120·n` för quick och `400+250·n` för detaljerat, med taket 4096. Värdet 600 finns inte
längre. *Förslag:* hänvisa till `maxTokensFor` i stället för att ange en siffra.

**1.2 Handoff: miljövariabeltabellen säger att `MAX_TOKENS` har default 2000.**
`docs/swingcheck-handoff.md` → *Miljövariabler*: "`MAX_TOKENS` … Default 2000." Kodens
default är `DEFAULT_MAX_TOKENS = 4096` (`worker/worker.ts:23`), och `worker/wrangler.toml`
sätter också 4096. *Förslag:* ändra till 4096. Under *Öppna trådar* (S-48) står att prod
klampar till 2000 fram till nästa deploy. Det kan stå kvar, men det är ett deploy-tillstånd
och inte kodens default.

**1.3 STATUS.md är fem månader gammal och beskriver en arkitektur som har ersatts.**
`STATUS.md` (senast uppdaterad 2026-07-07) påstår tre saker som inte stämmer längre:
- "Tre isolerade strömmar redo att starta (A, B, C)". C-1, hela Ström D, E-2, W-1, UI-1/2
  och S-48 är gjorda sedan dess.
- "rörelsebaserad svingdetektering är implementerad men ännu inte verifierad". Pose-envelopen
  är primär selektor sedan D-3, och pixel-diff är bara fallback (`frameExtractor.ts`
  `selectViaPose`).
- Under *Horisont* står "Pose-estimering som fallback om rörelse-metoden når sin gräns".
  Pose är redan primär.

Filen hänvisar också till handoffens avsnitt *Kritiskt olöst*, som inte finns längre.
*Förslag:* skriv om *Nuvarande fokus* och *Horisont* utifrån BACKLOG och handoff, och ta bort
den döda länken.

**1.4 ROADMAP beskriver D-2/D-3 och jsDelivr som framtid.**
`docs/ROADMAP.md`:
- Beslutsfork 4 säger "Så länge WASM laddas från jsDelivr". `poseDetector.ts:20,55` läser
  `/wasm` från egen origin sedan D-2 pass (a).
- *Prompt 3* beskriver D-2 som en ny uppgift som ska skapa `lib/posePhases.ts`. Den filen är
  borttagen (ersatt av `poseEnvelope.ts`, ADR-002).
- M3 räknar med "10 st" bildrutor i 1080×1920. `ANALYSIS_FRAME_COUNT` är 32
  (`frameExtractor.ts:68`), och sessionsvägen beskärs till ≤ 900 px (E-2).
- Källnoten säger att `docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` "finns inte i repot".
  Filen finns, och R2 är markerad åtgärdad där.

*Förslag:* se 3.1. Det här är egentligen samma sak som att forkarna inte har uppdaterats. Erik
redigerar ROADMAP.

**1.5 Regeln att inte röra `frameExtractor` förrän Ström A är klar bryts i praktiken.**
`CLAUDE.md` → *Parallellitet* och `docs/BACKLOG.md` → *Parallellitet* / Ström D:s
*Konfliktzon* ("Rör INTE `frameExtractor.ts`"). A-3 är fortfarande `[ ]`, men D-3 (cutover)
och bildrutebudgeten 20→32 (`b3b5097`) har ändrat `frameExtractor.ts`. Regeln gäller alltså
inte i verkligheten. *Förslag:* stryk den eller ersätt den med den regel som faktiskt gäller,
till exempel "E-1 rör bara analysbildrutornas dimensionering".

**1.6 `package-lock.json` är osynkad med `package.json`, så `npm ci` fallerar.**
`npm ci` på en ren klon ger `Missing: @fontsource/outfit@5.3.1 from lock file`. UI-1 i
`docs/BACKLOG.md` och handoffen ("Outfit (självhostat + precachat …)") anger bygget som
verifierat, men det fungerar bara med `npm install`, som skriver om låsfilen. En CI- eller
deploy-pipeline som kör `npm ci` går sönder. *Förslag:* kör `npm install` och checka in den
uppdaterade `package-lock.json`.

**1.7 En commit på `main` saknar spår i BACKLOG och handoff.**
`b3e217f` ("batched remote logging for native builds and global error capture") ändrar
`src/lib/logger.ts` (+135 rader) och `worker/worker.ts` (+109 rader, bland annat
origin-hantering för native builds, se `worker.ts:72`). Det finns ingen uppgift och ingen
rad om ändringen i `docs/BACKLOG.md` eller `docs/swingcheck-handoff.md`. Det bryter
arbetsregeln att BACKLOG aldrig ska vara osynkad. Handoffens beskrivning av `/api/log` och
loggpanelen ("visar WARN") är troligen ofullständig. *Förslag:* lägg till en avbockad
uppgift (t.ex. `OBS-1`) med kort beskrivning och uppdatera handoffens *Fungerar* och
*Säkerhetsmodell*.

---

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**2.1 D-2 är `[x]` men börjar med "Delvis", och acceptansen pekar på kod som är borttagen.**
`docs/BACKLOG.md:329-…`: rubriken är `[x]`, men första stycket lyder "**Delvis** (Pass 2, del
b klar)". Acceptansen kräver att "posePhases ger fyra timestamps på normalklipp" och att det
finns "markörer i preview". `src/lib/posePhases.ts` och `poseFrameSelection.ts` finns inte
längre (de ersattes av envelope enligt ADR-002). Kriteriet "pose körs helt utan nätverk
efter första laddning" anges själv som "**ej browser-/offline-fältverifierad**", och ingen
senare rad säger att det har verifierats. *Förslag:* skriv om acceptansraden till det som
faktiskt levererades (envelope + självhost), och markera offline-kriteriet som öppet
(`[~]`) eller notera att det är verifierat, med datum.

**2.2 D-3 är `[x]` men acceptansmetriken är uttryckligen inte uppfylld.**
`docs/BACKLOG.md` → D-3: acceptansen är "≥ 80 % inom ±150 ms på 20 klipp". Avvikelseraden
säger att cutovern gjordes på tre klipp och att metriken "ersätts i praktiken av
fält-instrumenteringen" (`path`-loggen). Ingen senare rad redovisar någon
pose-/motion-fallbackfrekvens från fält. Kriteriet som ersatte det går alltså inte heller att
verifiera. *Förslag:* lägg till en uppföljningsuppgift som läser
`Frame selection {path:'motion'}`-frekvensen ur D1-loggen och sätter ett godkänt-tröskelvärde.

**2.3 W-1 är `[x]` men räknar fortfarande upp deploysteg som återstår.**
`docs/BACKLOG.md` → W-1 → *Kvar för Erik*: sätta `ALLOWED_ORIGINS`, köra
`d1 migrations apply --remote`, kontrollera `cache_read_input_tokens > 0` efter deploy.
`ALLOWED_ORIGINS` är satt (`619e586`), men acceptanskriteriet "appen oförändrad … i prod med
`cache_read_input_tokens` fortfarande > 0" saknar bekräftelse. Det visar sig bara indirekt i
S-48:s mätning ("> 0 på 5/6"), som inte nämner W-1. Migrationen `api_usage` har ingen
avprickning. *Förslag:* bocka av eller ta bort raderna i *Kvar för Erik* som är klara, med
datum.

**2.4 UI-1 och UI-2 är `[x]` men det centrala kriteriet är bara iPhone-verifierbart, och det är inte gjort.**
Båda säger "**Ej sedd på en iPhone**" (safe-area, sveparket, tumträff). Det är ärligt
noterat, men det finns ingen uppföljningsuppgift som bär punkterna, och C-2 (iOS-verifiering)
är fortfarande `[ ]`. *Förslag:* lägg in UI-1/UI-2:s iPhone-punkter i C-2:s manuella
checklista så att de inte försvinner.

---

## 3. Milstolpar vars måldatum har passerat utan statusändring

**`docs/PLAN.md` innehåller inga milstolpar eller måldatum.** Den beskriver bara de
automatiska routinerna, och båda står fortfarande som "TBD". Den här routinen körs alltså
redan utan att vara beskriven. Därför finns inget att rapportera mot PLAN.md i kategori 3.
Motsvarande daterade beslutspunkter ligger i `docs/ROADMAP.md`:

**3.1 ROADMAP beslutsfork 1 (2026-07-31) och 2 (2026-08-15) har passerat utan att utfallen är införda.**
- **Fork 1:** "om D-3 inte är fältkörd senast 2026-07-31 → trim-slider". I praktiken avgjordes
  den annorlunda (cutover 2026-08-05 på tre klipp, se BACKLOG D-3), men ROADMAP har inget
  datum eller utfall. M4 står kvar som framtid, och *Prompt 3* är inte körbar.
- **Fork 2:** "G1-scopefrys … senast 2026-08-15". Inget utfall är noterat. Efter datumet har
  ny G1-funktionalitet ändå tillkommit, till exempel S-48 (2026-10-23) och arbete på
  `stream-shaft` (S-45). Antingen är frysen hävd i tysthet eller så har den brutits.

ROADMAP:s egen sista rad kräver "Uppdatera denna fil när en beslutsfork avgörs (datum +
utfall)". Huvudrubriken är fortfarande daterad 2026-07-07. *Förslag:* Erik för in
datum + utfall för fork 1 och 2, och bestämmer om PLAN.md ska ha milstolpar alls eller
uttryckligen hänvisa till ROADMAP för det.

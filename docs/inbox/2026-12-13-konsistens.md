# Konsistenskontroll 2026-12-13

Nattlig routine. Jämfört: `docs/BACKLOG.md`, `docs/PLAN.md`, `docs/ROADMAP.md`, `STATUS.md`,
`docs/swingcheck-handoff.md`, `docs/decisions/` (+ `docs/oppna-fragor.md` där en uppgift pekar dit)
mot `main` @ `c9da692` (senaste commit 2026-10-23), `npx vitest run` (17 filer, **206/206 gröna**),
`// OSÄKER:`-markeringar och koden. Endast avvikelser. Inga ändringar gjorda — bara förslag.

---

## 1. Dokument som påstår något koden motsäger

**1.1 `package-lock.json` saknar `@fontsource/outfit` — `npm ci` fallerar.**
`package.json:20` deklarerar `@fontsource/outfit` (inlagd i `61a0b46`, 2026-08-10, UI-1) och
`src/index.css:5–9` importerar den, men låsfilen har aldrig uppdaterats (senast rörd `c8e633a`,
2026-08-05). `npm ci` avbryter med `EUSAGE … package.json and package-lock.json … are not in sync`;
först `npm install` (som skriver om låsfilen, +36 rader) gör att `vite`/`vitest` går att köra.
BACKLOG UI-1 och handoffen anger "build + test rena" — det stämmer bara i en miljö där
`node_modules` redan fanns. **Förslag:** kör `npm install` och committa den uppdaterade
`package-lock.json` (eget commit, ingen kodändring).

**1.2 `STATUS.md` är ~5 månader inaktuell.**
"Senast uppdaterad: 2026-07-07". Påstår att Ström A/B/C är "redo att starta" och att
pose-estimering ligger under *Horisont (ej schemalagt)* som fallback. I koden är pose-envelopen
produktionens primära frame-selektor (`src/lib/frameExtractor.ts:154`, `selectViaPose`), och
D-1…D-4, D-5 pass 1–4, E-2, UI-1/2, W-1 och S-48 är gjorda. Även "rörelsebaserad
svingdetektering … ännu inte verifierad" pekar på en väg som nu är fallback. **Förslag:** skriv om
*Nuvarande fokus* till faktisk läge (D-5-fälttest, deploy av Worker, A-3/B nästa) och stryk
pose-raden under Horisont.

**1.3 Handoffen: `MAX_TOKENS`-default och "quick mode skickar 600".**
`docs/swingcheck-handoff.md` → *Miljövariabler* anger `MAX_TOKENS` "Default 2000" och
*Säkerhetsmodell* punkt 3 att "quick mode skickar 600". Koden: `worker/worker.ts:23`
`DEFAULT_MAX_TOKENS = 4096`, och `src/lib/api.ts:34` `maxTokensFor()` skalar med regelantal
(quick `200+120·n`) sedan S-48. Handoffens egen S-48-rad under *Öppna trådar* är korrekt — de två
äldre ställena är inte uppdaterade. **Förslag:** ändra default till 4096 och ersätt "600" med
hänvisning till `maxTokensFor`.

**1.4 Handoffen beskriver Supabase-spegling som aktiv.**
*Tech stack* ("Supabase valfri metadataspegling"), *Fungerar* ("valfri Supabase-spegling av
metadata") och *Öppna trådar* ("RLS … alla läsningar nekas och faller tyst tillbaka") beskriver
ett lager som körs. `src/lib/supabase.ts:22` har `SUPABASE_DISABLED = true` sedan 2026-08-09 →
klienten är alltid `null`, ingen spegling sker oavsett env. BACKLOG noterar avstängningen
(under B-1); handoffen gör det inte. **Förslag:** lägg avstängningen i handoffens *Öppna trådar*
och justera de två andra raderna.

**1.5 `docs/oppna-fragor.md` F1 står ÖPPEN med inaktuell premiss.**
F1 säger att pixel-diff-detekteringen är vägen och att "nästa steg är pose-estimering". Pose är
primär sedan D-3 (2026-08-05), pixel-diff är fallback. D-3:s spec (BACKLOG) kräver att utfallet
skrivs in i `oppna-fragor.md` och "stänger F1-komplexet" — det har inte skett.
**Förslag:** stäng eller omformulera F1 till frågan som faktiskt är öppen (fält-fallback-frekvens
via `Frame selection`-loggens `path`).

**1.6 BACKLOG D-4: "två" kopior av `weightedHands` — det är tre.**
D-4 *Kvar* nämner `poseEnvelope.ts` + `poseSegments.ts` med var sin teckenidentisk
`weightedHands`. En tredje finns nu i `src/lib/livePoseLoop.ts:402` (D-5 pass 2). Tre
odrivna kopior utan låsande test. **Förslag:** uppdatera kvar-raden till tre filer.

**1.7 `docs/PLAN.md`: routines står som "TBD".**
"Routine 1 — TBD … Routine 2 — TBD: beskrivning tillkommer när routinen skapas." Den här
routinen (nattlig konsistenskontroll, varannan dag 03:00) körs och skriver till `docs/inbox/`.
**Förslag:** fyll i beskrivningen (Erik — PLAN.md redigeras inte av routinen).

---

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**2.1 D-2 `[x]` — acceptansen avser kod som inte finns.**
Acceptans: "`posePhases` ger fyra timestamps på normalklipp; markörer i preview; pose körs helt
utan nätverk (noll jsDelivr-requests)". `src/lib/posePhases.ts` finns inte (ersatt av
`poseEnvelope.ts` enligt ADR-002), fasmarkörer i preview är borttagna med A/B-toggeln i D-3, och
offline-delen är uttryckligen "ej browser-/offline-fältverifierad". Statusraden börjar
fortfarande med "**Delvis (Pass 2, del b klar)**" trots `[x]`. Kod-sidan av (a) stämmer
(`poseDetector.ts:55` → lokal `WASM_PATH`, ingen jsdelivr-referens i `src/`). **Förslag:** skriv om
acceptansen till det som faktiskt levererades (envelope + självhost) och markera offline-kravet
som "kräver Eriks enhet", eller sätt `[~]`.

**2.2 D-3 `[x]` — 20-klippsmetriken aldrig körd.**
Acceptansen (≥ 80 % av 20 klipp inom ±150 ms) ersattes av checkpoint 2 (3 klipp) + fält-loggning.
Avvikelsen är ärligt dokumenterad, men ersättningssignalen (`Frame selection` `path`-frekvens) har
ingen rapporterad siffra i något dokument. **Förslag:** antingen notera en fallback-frekvens från
fältloggar eller ändra statusen till "klar på avvikande kriterium — fältsignal saknas".

**2.3 W-1 `[x]` och S-48 `[x]` — kräver deploy som inte är bekräftad.**
W-1:s acceptans inkluderar "appen oförändrad … i prod med `cache_read_input_tokens` > 0", med
"Kvar för Erik": D1-migrering `api_usage` + deploy. S-48 kräver `wrangler deploy` för att taket
4096 ska gälla i prod (handoffen: prod klampar till 2000 tills dess). Inget i repot bekräftar att
någon av dem är deployad. `worker/wrangler.toml:25` har prod-origin satt (`619e586`), så den
delen är gjord. **Förslag:** bekräfta deploy + migration och notera datum, annars `[~]`.

**2.4 D-4 `[x]` / ADR-003 — perceptuell verifiering fortfarande öppen.**
D-4 har "Öppet: Erik verifierar perceptuellt" face-ons flyttade finish-golden (4,83 → 4,70) och
sessionsklippets tre svingtider; `ADR-003-draft.md` status listar samma sak som "Obekräftat i
fält" — oförändrat sedan 2026-08-08. Handoffen säger samtidigt "Ström D — klar … fältverifierad".
**Förslag:** antingen bocka av verifieringen med datum eller låt handoffen säga att D-4:s
golden-ändring är overifierad.

---

## 3. Milstolpar med passerat måldatum utan statusändring

**`docs/PLAN.md` innehåller inga milstolpar eller måldatum** — inget att rapportera där.
Närliggande fynd i `docs/ROADMAP.md` (daterad 2026-07-07, aldrig uppdaterad sedan):

**3.1 Beslutsfork 1 — deadline 2026-07-31 passerad, utfall ej inskrivet.**
Hård trigger: missas D-3-metriken eller är D-3 inte fältkörd 2026-07-31 → bygg trim-slider (F-1)
och degradera pose till overlay. D-3 kördes 2026-08-05 på 3 klipp, inte 20; i stället blev pose
*primär*. Det är ett rimligt beslut men motsatsen till forkens regel, och ROADMAP:s egen
instruktion ("Uppdatera denna fil när en beslutsfork avgörs") är inte följd. **Förslag:** skriv in
utfallet (datum + "pose primär, trim-slider ej byggd, motivering") under fork 1.

**3.2 Beslutsfork 2 — G1-scopefrys senast 2026-08-15, ingen statusändring.**
Datumet har passerat med fyra månader. Efter 2026-08-15 har bara S-48 (fix) landat på `main`, så
frysen verkar i praktiken hållas, men M2 (18/20-metriken) är inte mätt, A-5 är öppen och
M5/B-1 är inte påbörjad (`SUPABASE_DISABLED = true`). Inga commits alls sedan 2026-10-23.
**Förslag:** markera fork 2 som avgjord eller förlängd med nytt datum.

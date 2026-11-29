# Konsistenskontroll 2026-11-29

Automatisk körning. Jämförde BACKLOG, PLAN, ROADMAP, STATUS, handoff och `docs/decisions/`
mot `main` @ `c9da692` (senaste commit 2026-10-23). Repoläge: `npx vitest run` 206/206 gröna,
`tsc -b` rent, `eslint .` 28 problem (20 fel, 8 varningar; samma som baslinjen i UI-2). 11 öppna
`// OSÄKER:` (livePoseLoop 3, poseEnvelope 4, poseDetector 2, poseTrajectory 1, videoChunkRing 1),
alla redan nämnda i handoff/BACKLOG. Här står bara avvikelserna. Inga ändringar är gjorda.

## 1. Dokument som påstår något som koden motsäger

**Klipp-vägen skickar 32 obeskurna bildrutor, inte "orörd".** `docs/swingcheck-handoff.md`
(*Bildrutebudget 20 → 32*) och commit `b3b5097` säger att klipp-vägen "står orörd" och att
budgeten 32 är "köpt ur beskärningen" (~220 tokens/bild). Men `src/components/Camera/CameraView.tsx:116`
anropar `extractFrames(blob, ANALYSIS_FRAME_COUNT, …)`, och `ANALYSIS_FRAME_COUNT` är 32
(`src/lib/frameExtractor.ts:68`). Klipp-vägen beskärs inte (handoff, E-2-avsnittet). Den skickar
alltså 32 bilder à ~1 229 tokens i stället för 20, ungefär 39k input-tokens per sving mot 25k
tidigare. *Förslag:* antingen ge klipp-vägen en egen konstant (20) eller skriva i handoff att
budgethöjningen också gäller klipp-vägen, med kostnadsnoten. Vill man sänka kostnaden gör E-1
mer nytta nu än förut.

**`package-lock.json` är osynkad med `package.json`.** `npm ci` avbryts med
`Missing: @fontsource/outfit@5.3.0 from lock file`. Beroendet lades till i `61a0b46` (UI-1) utan
att låsfilen uppdaterades. Senaste lockfile-commit är `c8e633a` (D-2). BACKLOG UI-1 skriver
"Verifierat: `npm run build`" och "Outfit (självhostat + precachat)". Det stämmer bara med en
lokal `node_modules`. En ren installation med `npm ci` (CI, Cloudflare/Vercel-build) går inte.
*Förslag:* kör `npm install` och committa låsfilen.

**Handoffens Worker-defaults är inaktuella efter S-48.** `docs/swingcheck-handoff.md`
(*Miljövariabler*) anger `MAX_TOKENS` med "Default 2000", och *Säkerhetsmodell* punkt 3 säger
"quick mode skickar 600". I koden gäller `DEFAULT_MAX_TOKENS = 4096` (`worker/worker.ts:23`) och
`maxTokensFor` (`src/lib/api.ts:34`), alltså `200+120·n` för quick, inte ett fast 600-tak.
BACKLOG W-1 nämner också 2000/600 utan not om S-48. *Förslag:* rätta tabellraden till 4096 och
skriv om punkt 3 så att den hänvisar till `maxTokensFor`.

**Handoff och oppna-fragor beskriver ett Supabase-lager som är avstängt.** Handoff säger under
*Fungerar* "Historik i IndexedDB + valfri Supabase-spegling av metadata" och under *Öppna trådar*
att läsningar "faller tyst tillbaka till IndexedDB" på grund av RLS. `src/lib/supabase.ts:22` har
`SUPABASE_DISABLED = true` sedan `ea55c31` (2026-08-09), så ingen spegling sker alls. Det står bara
i BACKLOG (varningen vid B-1). *Förslag:* nämn avstängningen i handoffens *Fungerar* och *Öppna
trådar*.

**STATUS.md beskriver läget 2026-07-07.** Där står "Tre isolerade strömmar redo att starta (A, B,
C)", att den rörelsebaserade detekteringen är "övergripande olöst", och pose ligger under
"Horisont (ej schemalagt)". Koden säger något annat. C-1 är klar. Pose/envelope är primär
frame-selektor (D-3, `frameExtractor.ts` → `selectViaPose`). Ström D, UI, W, E-2 och S-48 är
gjorda, och D-5 pågår. *Förslag:* skriv om *Nuvarande fokus* och flytta pose ut ur *Horisont*.

**KONTEXT.md och oppna-fragor säger att pose inte används.** Rad 42 i `KONTEXT.md` lyder
"Rörelsebaserad bildruteval, ingen pose-estimering". `docs/oppna-fragor.md` har B1 (rörelse
framför pose) som gällande beslut och F1 som ÖPPEN. Enligt ADR-002 och `frameExtractor.ts` är
pixel-diff numera bara fallback. *Förslag:* markera B1 som ersatt av ADR-002, och stäng eller
omformulera F1 (BACKLOG D-3 föreskriver redan att utfallet ska in i oppna-fragor).

**ROADMAP:s källnot påstår att arkitekturreviewn saknas.** I `docs/ROADMAP.md` står att
`docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` "finns inte i repot". Filen finns, och W-1 refererar
till den (R2 markerad åtgärdad). Noten ber själv om en reconciliation när reviewn dyker upp.
*Förslag:* ta bort noten och stäm av *Beslutsforkar* mot reviewn.

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**D-3 `[x]` utan sitt acceptanskriterium.** Enligt acceptansen avgörs uppgiften av ≥ 80 % av 20
klipp inom ±150 ms, och utfallet ska skrivas in i ROADMAP beslutsfork 1 och i oppna-fragor.
Cutovern gjordes på 3 klipp. Avvikelsen står ärligt i BACKLOG, men varken ROADMAP fork 1 eller
oppna-fragor F1 har uppdaterats. Det finns ingen resultattabell som visar hur ofta fältvägen
faller tillbaka till pose-vs-motion. *Förslag:* sätt D-3 till `[~]` tills fallback-frekvensen ur
`Frame selection`-loggen är dokumenterad, eller skriv in utfallet i fork 1.

**W-1 `[x]` med prod-delar som inte går att belägga i repot.** Acceptansen kräver "appen
oförändrad … i prod med `cache_read_input_tokens` fortfarande > 0". BACKLOG listar själv detta
under "Kvar för Erik", tillsammans med D1-migrationen `api_usage --remote`. Ingen post bekräftar
att det är gjort. `ALLOWED_ORIGINS` är däremot satt till prod i `619e586`, vilket varken BACKLOG
eller handoff noterar. *Förslag:* bocka av de kvarvarande stegen med datum, eller markera W-1 `[~]`.

**S-48 `[x]` medan Worker-deployen står öppen.** Fixen verkar i produktion först efter
`wrangler deploy` (handoff, *Öppna trådar*). Repot visar inte om deployen är gjord, och utan den
klipps mer än 7 regler i detaljerat läge fortfarande vid 2000. *Förslag:* notera deploydatum i
S-48 när det är gjort.

## 3. Milstolpar vars måldatum passerat utan statusändring

`docs/PLAN.md` har inga milstolpar eller måldatum, bara routine-platshållare ("TBD"). Där finns
alltså inget att rapportera. Samma typ av fynd finns dock i `docs/ROADMAP.md`, som anger två
datum som passerat:

**Beslutsfork 1 (2026-07-31)** saknar utfallsrad. ROADMAP säger själv "Uppdatera denna fil när en
beslutsfork avgörs (datum + utfall)". I praktiken avgjordes forken av D-3:s cutover (2026-08-05).

**Beslutsfork 2, G1-scopefrys "senast 2026-08-15"**: datumet har passerat med 3,5 månader utan
statusändring. M2-metriken (18/20) är inte mätt, A-5 har inte startat, och ingen frysbedömning är
nedskriven. *Förslag:* skriv in utfall och datum för fork 1 och 2 i ROADMAP. Om frysen gäller ska
A-4 strykas enligt forkens egen regel.

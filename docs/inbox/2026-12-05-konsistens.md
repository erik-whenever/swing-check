# Konsistenskontroll 2026-12-05

Automatisk jämförelse av BACKLOG, PLAN, ROADMAP, STATUS, handoff och `docs/decisions/` mot repots
läge på `main` (`c9da692`). Repo-läge vid körning: `npm test` 206/206 gröna, `tsc -b` rent,
`npm run lint` 28 problem (20 fel, varav 18 i git-spårade `dev-dist/`), 11 `// OSÄKER:`-markeringar
i `src/lib/`. Endast avvikelser listas. Inga ändringar är gjorda. Förslagen är just förslag.

## 1. Dokument som påstår något som koden motsäger

**`npm ci` fallerar på en ren klon. Lockfilen saknar `@fontsource/outfit`.**
`package.json` deklarerar `@fontsource/outfit` (infört i `61a0b46`, UI-1), men `package-lock.json`
nämner det inte. `npm ci` avbryter med *"package.json and package-lock.json … are in sync"*.
`docs/BACKLOG.md` UI-1 påstår att "`npm run build`" är verifierat, och handoffen räknar Outfit som
"självhostat + precachat". Det stämmer bara i en arbetskopia där någon har kört `npm install`.
*Förslag:* kör `npm install` och committa den uppdaterade `package-lock.json` som en egen fix.

**`docs/swingcheck-handoff.md` → *Miljövariabler*: `MAX_TOKENS` har default 2000.**
Koden säger 4096. Se `worker/worker.ts:23` (`DEFAULT_MAX_TOKENS = 4096`) och `worker/wrangler.toml`
(`MAX_TOKENS = "4096"`). Tabellen säger "Default 2000", men samma handoff säger under *Öppna trådar*
att taket redan är höjt. *Förslag:* ändra tabellraden till "Default 4096 (prod 2000 tills Workern
deployats)".

**`docs/swingcheck-handoff.md` → *Säkerhetsmodell* punkt 3: "quick mode skickar 600".**
Det stämmer inte sedan S-48. `src/lib/api.ts:34` `maxTokensFor` skickar `200+120·n` i quick-läge.
*Förslag:* skriv "klienten skalar `max_tokens` med regelantalet (`maxTokensFor`)".

**`docs/swingcheck-handoff.md` → *Miljövariabler*: native-loggning saknas.**
`b3e217f` lade till batchad fjärrloggning för en native-build (`src/lib/logger.ts:205`,
`VITE_REMOTE_LOG`, `capacitor://localhost`-origin) och ändrade `worker/worker.ts`. Varken
variabeln, native-builden eller kravet att dess origin läggs i `ALLOWED_ORIGINS` står i handoffen
eller BACKLOG. *Förslag:* lägg till `VITE_REMOTE_LOG` i tabellen och en rad om native-originen
under *Säkerhetsmodell*.

**`STATUS.md` är inaktuell (senast uppdaterad 2026-07-07).**
Filen säger "Tre isolerade strömmar redo att starta (A, B, C)". Den säger att rörelsebaserad
detektering är det olösta huvudproblemet och lägger pose under *Horisont* som fallback. Koden har
pose/envelope som primär selektor och pixel-diff som fallback (`frameExtractor.ts` `selectViaPose`,
ADR-002, cutover D-3 2026-08-05). C-1, D-1…D-4, E-2, W-1, UI-1/2 och S-48 är klara. Länken till
handoffens *"Kritiskt olöst"* pekar på ett avsnitt som inte längre finns (det heter nu
*Öppna trådar*). *Förslag:* skriv om *Nuvarande fokus* och *Horisont* utifrån BACKLOG och handoffen.

**`docs/ROADMAP.md` → *Källnot*: `ARCHITECTURE_REVIEW_2026-07.md` "finns inte i repot".**
Filen finns som `docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` och refereras av W-1 och handoffen.
Noten ber om att roadmapen reconcilas mot den när den dyker upp, men det har inte gjorts.
*Förslag:* ta bort noten och reconcila *Beslutsforkar* mot reviewen.

**`docs/ROADMAP.md` → M3: "Frames skickas idag i upp till 1080×1920 (10 st) → ~1 800 tokens/frame".**
Koden har `ANALYSIS_FRAME_COUNT = 32` (`src/lib/frameExtractor.ts:68`). Sessionsvägen beskärs med
pose (E-2, enligt handoffen 213–231 tokens/bild). M3:s premiss och klar-metrik gäller alltså bara
klipp-vägen (`frameExtractor.ts:133`, fortfarande bredd-cap 1280, E-1 öppen). *Förslag:* uppdatera
M3:s nuläge och avgränsa E-1 till klipp-vägen.

**`docs/oppna-fragor.md` → F1 har fortfarande status ÖPPEN och en inaktuell premiss.**
Där står att om rörelsedetekteringen missar är "nästa steg pose-estimering". Pose är primär sedan
D-3. BACKLOG D-3 säger uttryckligen att utfallet ska skrivas in i `oppna-fragor.md` ("stänger
F1-komplexet"), men det har inte gjorts. *Förslag:* omvandla F1 till BESLUT (2026-08-05,
envelope primär, se ADR-002) eller omformulera frågan till pixel-diff-fallbackens fältfrekvens.

**`npm run lint` är inte grönt, och 18 av 20 fel kommer från genererad kod.**
`dev-dist/workbox-*.js` och `dev-dist/registerSW.js` är git-spårade och lintas (regeldefinitioner
saknas). BACKLOG/handoff anger "lint 0 nya" och hänvisar till "baslinjen 28 problem". Det stämmer,
men baslinjen innehåller genererade filer. Handoffen påstår på ett ställe (token-/kostnadsdata
2026-08-11) "build + lint rena". *Förslag:* lägg `dev-dist/` i `.gitignore` och eslint-ignores och
ta bort den ur git. Då består baslinjen av de 2 verkliga felen (`FrameLightbox.tsx`, `useHistory.ts`).

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**`docs/BACKLOG.md` S-48 `[x]`: Worker-delen är inte i produktion.**
Fixen bygger på att Workerns `MAX_TOKENS` höjs till 4096. Både BACKLOG och handoffen säger att
detta "kräver `wrangler deploy`" och att prod klampar till 2000 tills dess. Repot visar inte att
deployen har gjorts. `npm run deploy` kör `wrangler deploy` mot `wrangler.jsonc` i roten, som är
en assets-only-konfiguration (`swingcheck-temp`, ingen `main`), inte mot `worker/wrangler.toml`.
Kommandot i CLAUDE.md deployar alltså inte Workern. *Förslag:* markera S-48 `[~]` med "kvar:
`cd worker && npx wrangler deploy` + verifiera ≥8 regler i detaljerat läge", eller dokumentera att
deployen är gjord.

**`docs/BACKLOG.md` D-3 `[x]`: acceptansen ersattes, men dokumentkraven är inte uppfyllda.**
Den formella metriken (≥ 80 % av 20 klipp inom ±150 ms) kördes aldrig. Det är ärligt noterat och
ersatt av fältinstrumentering. Uppgiftens egna krav ("utfallet skrivs in i ROADMAP beslutsfork 1 +
`oppna-fragor.md`") är dock inte gjorda (se F1 ovan och kategori 3). Det finns heller ingen
uppföljning av den fallback-frekvens (`Frame selection` `path:'motion'`) som skulle ersätta
metriken. *Förslag:* skriv utfallet i ROADMAP och oppna-fragor, och lägg en BACKLOG-rad för att
läsa ut fallback-frekvensen ur D1-loggen.

**`docs/BACKLOG.md` UI-1 och UI-2 `[x]` är inte sedda på en iPhone.**
Båda anger uttryckligen "Ej sedd på en iPhone". Safe-area-fixen (`viewport-fit=cover`) och
lägesvalets träffyta är iOS-specifika acceptanspunkter. UI-2 noterar dessutom att `/` i
`npm run dev` svarade 500 från miniflare, så flödet har inte setts i dev heller. *Förslag:* låt dem
stå som `[x]` men lägg iPhone-kontrollen som en punkt under C-2, så den inte bara finns i prosa.

**`docs/BACKLOG.md` D-2 `[x]`: "kör pose helt utan nätverk".**
Offline-acceptansen är enhets-/nätverksberoende och kan inte verifieras ur repot. Självhostningen
finns i koden (`poseDetector.ts:55` lokal `WASM_PATH`, `maximumFileSizeToCacheInBytes` 12 MB), men
inget test eller loggat fältutfall visar att en offline-körning har gjorts. *Förslag:* notera
datum och enhet för offline-verifieringen i D-2, eller lägg den i C-2-checklistan.

## 3. Milstolpar med passerat måldatum utan statusändring

**`docs/PLAN.md` innehåller inga milstolpar eller måldatum.** Bara två TBD-routines. Inget att
flagga där, men det innebär att datumbevakningen i praktiken ligger i `docs/ROADMAP.md`:

**ROADMAP beslutsfork 1 (pose time-box, "fältkörd senast 2026-07-31"):** passerat för fyra
månader sedan, och ingen utfallsnotering finns. Forken avgjordes de facto genom D-3-cutovern
2026-08-05 (pose blev primär), men ROADMAP säger fortfarande att trim-slidern byggs om datumet
missas. Filen kräver själv "Uppdatera denna fil när en beslutsfork avgörs (datum + utfall)".
*Förslag:* skriv in utfallet (cutover på checkpoint 2, metriken ersatt av fältinstrumentering).

**ROADMAP beslutsfork 2 (G1-scopefrys "senast 2026-08-15"):** passerat utan beslut. Efter datumet
har ny G1-funktionalitet landat: UI-2, impact-grind, bildrutebudget 32, S-48 och native-loggning.
M5 (Ström B) är inte påbörjad (B-1…B-3 `[ ]`). Antingen gäller frysen inte längre, eller så har
den brutits. *Förslag:* dokumentera beslutet, alltså frys upphävd eller ett nytt datum.

**ROADMAP M1/M2 (A-3, A-5, C-2):** de har inga explicita datum men är implicit gated av frysen
ovan. A-3 är fortfarande `[ ]` och `swingStartTimestamp` finns inte i `src/`. ADR-003 har
omdefinierat röst till sessionskontroll (noterat i handoffen), medan ROADMAP M1:s klar-metrik
fortfarande kräver `swingStartTimestamp`. *Förslag:* stäm av M1:s metrik mot ADR-003.

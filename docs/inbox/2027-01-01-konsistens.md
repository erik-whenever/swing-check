# Konsistenskontroll 2027-01-01

Granskat: `main` @ `c9da692` (2026-10-23), med stickprov mot `stream-native` @ `bb6a7a7` (2026-10-27). Ingen av dem har
ändrats sedan rapporten 2026-12-31 (PR #90). Inga nya fynd och inga lösta. Numreringen är densamma som i #90.

Test på `main`: vitest 206/206, `tsc -b` utan fel, eslint 28 problem (20 fel, 8 varningar). Kördes i en separat klon efter
`npm install`, eftersom `npm ci` misslyckas (1.3). Testerna på `stream-native` kördes inte. `OSÄKER`-markeringarna på
`main` gav inga egna fynd.

**[main]** = löst på `stream-native`. **[båda]** = kvar på båda. Omärkta fynd är bara kontrollerade på `main`.

## 1. Dokument som påstår något koden motsäger

**1.1 [main] `docs/BACKLOG.md` på `main` är inte längre "enda källa till sanning".** `stream-native` ligger 170 commits
före `main` och 0 efter, och dess BACKLOG anger den som arbetsbranch. Routinen granskar `main`, alltså läget från
23 oktober. *Förslag:* peka routinen mot `stream-native`, eller merga den till `main`.

**1.2 [main] Workerns dagliga anropstak är avstängt i konfigurationen.** BACKLOG W-1 och handoffens *Säkerhetsmodell*
punkt 4 beskriver taket som aktivt. `worker/wrangler.toml:11` har `binding = "swingcheck-logs"`, men `worker/worker.ts`
läser `env.DB`. `countCall` hoppar då över taket med en varning, och `/api/log` sparar inget i D1. Testerna missar det
eftersom de själva skickar in `DB`. BACKLOG på `stream-native` anger att rättningen deployades 2026-10-25.
En deploy från `main` skulle återinföra felet, ta bort taket per installation (W-2) och ta bort originen `swingcheck://se.swingcheck.app`, så att appen får 403. *Förslag:* deploya inte
Workern från `main` innan `stream-native` är mergad.

**1.3 [main] `npm ci` misslyckas.** `package.json` kräver `@fontsource/outfit`, som saknas i `package-lock.json`. BACKLOG
UI-1 anger bygget som verifierat, men det gäller inte en ren installation. På `stream-native` finns paketet i lockfilen
(`npm ci` kördes inte där). *Förslag:* committa en uppdaterad lockfil.

**1.4 [båda] Koden hänvisar till en BACKLOG-uppgift som inte finns.** `worker/worker.ts:7` och
`src/lib/logger.test.ts:1` hänvisar till "F-0" för fjärrloggningen. Uppgiften finns inte i `docs/` på någon av
brancherna. På `main` nämner varken handoffen eller README `VITE_REMOTE_LOG`. *Förslag:* dokumentera fjärrloggningen och
rätta hänvisningarna.

**1.5 Uppgifterna om Workern är inaktuella.** Handoffens miljövariabeltabell och `README.md:44` anger `MAX_TOKENS`
default 2000, men `worker/worker.ts:23` har 4096. Handoffens *Säkerhetsmodell* punkt 3 säger att quick mode skickar 600,
men `maxTokensFor` (`src/lib/api.ts:34`) ger `200+120·n`. BACKLOG W-1 listar `ALLOWED_ORIGINS` som kvar att sätta, men
den är satt i `worker/wrangler.toml:25`. *Förslag:* rätta uppgifterna.

**1.6 Supabase-speglingen står under *Fungerar* i handoffen.** `SUPABASE_DISABLED = true` (`src/lib/supabase.ts:22`)
stänger av klienten oavsett miljövariabler.
*Förslag:* flytta raden till *Öppna trådar*.

**1.7 [main] `STATUS.md` beskriver läget 2026-07-07.** Den säger att ström A, B och C är "redo att starta" och att pose är
en framtida fallback. A-1, A-2 och C-1 är klara, och pose är primär väg i `src/lib/frameExtractor.ts`.
*Förslag:* ta bort filen, som på `stream-native`.

**1.8 [båda] Källnoten och M3 i `docs/ROADMAP.md` är inaktuella.** Källnoten säger att `ARCHITECTURE_REVIEW_2026-07.md`
saknas, men den finns i `docs/reviews/`. M3 räknar på 10 bildrutor, men `ANALYSIS_FRAME_COUNT` är 32
(`src/lib/frameExtractor.ts:68`, kontrollerat på `main`). *Förslag:* ta bort källnoten och räkna om M3.

**1.9 [main] `KONTEXT.md:42` säger "ingen pose-estimering".** Enligt ADR-002 och koden är pose primär väg och pixel-diff
fallback. `CLAUDE.md` ber varje session läsa filen före kodning. *Förslag:* uppdatera; `stream-native` har redan ny text.

**1.10 [båda] F1 i `docs/oppna-fragor.md` är fortfarande öppen.** Den anger pose som nästa steg om rörelsedetekteringen
inte håller. Enligt ADR-002 är pose primär väg sedan 2026-08-05. *Förslag:* stäng F1 med hänvisning till ADR-002.

**1.11 [båda] F3 i `docs/oppna-fragor.md` säger att README är Vite-mallen.** På `main` är `README.md` en
projektbeskrivning som pekar till KONTEXT.md, precis som F3 föreslår. *Förslag:* stäng F3.

**1.12 [båda] ADR-003 kallas utkast men är byggd.** Filnamnet `ADR-003-draft.md` och rubriken säger utkast, medan
statusraden säger "Hela ADR:n är byggd". *Förslag:* byt namn och rubrik, och uppdatera länkarna.

**1.13 [main] S-48 står som ej deployad.** BACKLOG S-48 och handoffens *Öppna trådar* säger att produktionens Worker
klampar `max_tokens` till 2000 tills `wrangler deploy` körs. Enligt `docs/archive/backlog-strommar.md:1126` på
`stream-native` deployades den 2026-10-23 från `main` (version `8304e1cc`, `MAX_TOKENS` 4096). Produktionen har inte
kontrollerats härifrån. *Förslag:* ta bort den öppna tråden och notera deployen vid S-48.

**1.14 [main] Handoffen motsäger sig själv om beskärningens 90 %-tak.** `docs/swingcheck-handoff.md:44` säger att taket
inte längre avvisar, men rad 50 räknar upp "ett 90 %-tak" bland det som ger hela bilden. I `src/lib/poseCropBox.ts` finns
bara 4 %-golvet kvar (`MIN_AREA_FRAC`, rad 100 och 418). *Förslag:* stryk 90 %-taket på rad 50.

## 2. Klara uppgifter vars acceptanskriterier inte går att verifiera

**2.1 D-3.** Kravet var minst 80 % av 20 klipp inom ±150 ms. Bytet gjordes efter 3 klipp, och loggning av `path` i fält
skulle ersätta mätningen. BACKLOG och handoffen redovisar ingen uppmätt fallback-andel. Utfallet skulle också föras in i
ROADMAP och `oppna-fragor.md`, vilket inte är gjort.
*Förslag:* för in andelen fallback, eller skriv att kravet är struket.

**2.2 W-1.** Kraven på 429 över dagstaket och `cache_read_input_tokens` > 0 i prod går inte att bekräfta härifrån. Taket
fungerar inte med konfigurationen på `main` (1.2), och W-1 har cache-kontrollen efter deploy kvar som en punkt för Erik.
*Förslag:* markera W-1 `[~]` tills båda är bekräftade.

**2.3 A-1 och A-2.** Kriterierna om iOS standalone, trigger under 300 ms och 60 s tystnad kräver enhet. Handoffen säger
"Ej enhets-/fältverifierad", och A-5, som ska mäta det, är inte gjord.
*Förslag:* skriv "väntar på A-5" vid båda uppgifterna.

**2.4 D-2.** Kriteriet "posePhases ger fyra timestamps" gäller `src/lib/posePhases.ts`, som inte finns kvar. Filen
ersattes av `poseEnvelope.ts` enligt ADR-002, vilket står i uppgiftens logg men inte i kriteriet.
*Förslag:* skriv om kriteriet så att det gäller `detectSwingEnvelope`.

## 3. Milstolpar med passerat måldatum

**3.1 [båda] `docs/PLAN.md` har inga milstolpar eller datum**, så inget kan ha passerat. Båda routines står kvar som
"TBD", trots att den här körs. *Förslag:* fyll i beskrivningen.

**3.2 [båda] Två datum i `docs/ROADMAP.md` har passerat utan infört utfall.** (Utanför PLAN.md, men samma sorts fynd.)
Beslutsfork 1 (2026-07-31) föreskrev en trim-slider om D-3 inte var fältkörd i tid. Cutovern gjordes 2026-08-05 och
BACKLOG på `main` har ingen egen uppgift för slidern. Beslutsfork 2 (2026-08-15) skulle frysa G1, men ROADMAP säger inte
om frysen gäller. *Förslag:* för in båda utfallen med datum.

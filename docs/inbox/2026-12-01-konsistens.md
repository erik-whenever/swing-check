# Konsistenskontroll 2026-12-01

Nattlig routine. Jämför `docs/BACKLOG.md`, `docs/PLAN.md`, `docs/ROADMAP.md`, `STATUS.md`,
`docs/swingcheck-handoff.md` och `docs/decisions/` mot `main` @ `c9da692` (senaste commit
2026-10-23). `npm test`: 206/206 gröna (17 filer). `npm run lint`: 2 fel i `src/` (båda från
initial commit, inte nya). 11 `// OSÄKER:`-markeringar i `src/`, alla redan nämnda i handoff/BACKLOG.
Bara avvikelser listas nedan. Föreslagna ändringar är **inte** gjorda.

> **Kontext:** `main` är oförändrad sedan 2026-10-23, och tio tidigare konsistens-PR:er (#65–#74)
> är öppna och omergade. De flesta fynd nedan stod redan i #74 (2026-11-29). Nytt i dag är
> fyndet om `/log`-endpointen, W-1-notens inaktuella "Kvar för Erik", A-1/A-2 och PLAN.md:s
> routine-rader.

## 1. Dokument som påstår något som koden motsäger

**Klipp-vägen skickar 32 obeskurna bildrutor, inte "orörd".** I `docs/swingcheck-handoff.md`
(*Bildrutebudget 20 → 32*) står att klipp-vägen "står orörd" och att budgeten är "köpt ur
beskärningen" (~220 tokens/bild). Men `src/components/Camera/CameraView.tsx:116` anropar
`extractFrames(blob, ANALYSIS_FRAME_COUNT, …)`, och `ANALYSIS_FRAME_COUNT = 32`
(`src/lib/frameExtractor.ts:68`). Klipp-vägen beskärs inte och har kvar bara en breddcap på
1280 (`frameExtractor.ts:133`). Den skickar alltså 32 fullstora bilder i stället för 20.
*Förslag:* ge klipp-vägen en egen konstant (20), eller skriv i handoff att höjningen också gäller
där och lägg till en kostnadsnot. E-1 väger tyngre nu än när den specades.

**`package-lock.json` är osynkad med `package.json`.** `npm ci` avbryts med
`Missing: @fontsource/outfit@5.3.0 from lock file`. `package.json:20` har beroendet, men lockfilen
nämner inte `@fontsource` alls. Handoff (*Club Cream*) säger att Outfit är "självhostat + precachat",
men en ren `npm ci` (CI/deploy) går inte att köra. *Förslag:* kör `npm install` och committa
lockfilen i en egen fix-commit.

**Handoffens Worker-defaults är inaktuella efter S-48.** Miljövariabeltabellen i
`docs/swingcheck-handoff.md` anger `MAX_TOKENS` "Default 2000", och *Säkerhetsmodell* punkt 3 säger
"quick mode skickar 600". Koden har `DEFAULT_MAX_TOKENS = 4096` (`worker/worker.ts:23`) och
`maxTokensFor` (`src/lib/api.ts:34`, quick `200+120·n`). Samma "default 2000"/"600-tak" står i
W-1-noten i BACKLOG. *Förslag:* rätta handofftabellen och säkerhetsmodellen. Lägg en
"inaktuellt efter S-48"-rad under W-1 i BACKLOG.

**Odokumenterad `/log`-endpoint i Workern.** Commit `b3e217f` ("batched remote logging for native
builds") lade till en ny route i `worker/worker.ts` (`isRemoteLogEndpoint`, `handleRemoteLog`). Den
har 100 kB-tak, 60 anrop/min per `sessionId` i isolate-minnet och ingen egen auth. Kommentaren på
rad 70–72 säger att allowlisten är dess enda grind. Handoff beskriver Workern som "proxy mot Anthropic
+ `/api/log` → D1", och *Säkerhetsmodell* nämner bara fyra lager. Ingen BACKLOG-uppgift täcker
ändringen, och det finns inget native-bygge i BACKLOG/ROADMAP. *Förslag:* lägg till en
BACKLOG-post (t.ex. W-2) för den redan gjorda ändringen. Beskriv `/log` och dess rate limit under
*Säkerhetsmodell* och i tech stack-raden.

**W-1:s "Kvar för Erik" är delvis gjort.** Noten säger "sätt `ALLOWED_ORIGINS` till prod-origin i
`worker/wrangler.toml`". Det är gjort i `619e586` (`worker/wrangler.toml:25`,
`https://swing-check-henna.vercel.app/`). Ett avslutande `/` tolereras av `allowedOrigins()`, så
värdet fungerar. *Förslag:* stryk den punkten. D1-migrationen och verifieringen av
`cache_read_input_tokens` står kvar.

**Handoff beskriver en Supabase-spegling som är avstängd.** Under *Fungerar* står "Historik i
IndexedDB + valfri Supabase-spegling av metadata". Under *Öppna trådar* står att läsningar "faller
tyst tillbaka till IndexedDB" på grund av RLS. `src/lib/supabase.ts:22` har `SUPABASE_DISABLED = true`,
så klienten är alltid `null` och ingen spegling sker. *Förslag:* skriv in avstängningen i båda
avsnitten.

**STATUS.md beskriver läget 2026-07-07.** Den säger "Tre isolerade strömmar redo att starta (A, B,
C)" och att "rörelsebaserad svingdetektering är implementerad men ännu inte verifierad", och har
"Pose-estimering som fallback" under *Horisont*. I koden är pose-envelopen primär selektor och
pixel-diff fallback (ADR-002, `frameExtractor.ts` `selectViaPose`/`selectViaMotion`). Dessutom är
C-1, D-1…D-4, E-2, UI-1/2, W-1 och S-48 klara. *Förslag:* skriv om *Nuvarande fokus* och
*Horisont* och uppdatera datumet.

**ROADMAP:s källnot och M3-siffror är inaktuella.** Källnoten i `docs/ROADMAP.md` påstår att
`docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` "finns inte i repot". Filen finns, och W-1 refererar
till den. M3 och prompt 2 räknar med "10 frames × ~1 800 tokens" och att Ström D bara är påbörjad.
Koden har 32 bildrutor, och sessionsvägen beskärs till ≤ 900 px (`poseCropBox.ts:137`), vilket
handoff mäter till 213–231 tokens/bild. *Förslag:* stryk källnoten och räkna om M3:s utgångsläge.
Gäller E-1 numera bara klipp-vägen?

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**A-1 och A-2 `[x]` utan acceptansbevis.** Acceptansen för A-1 kräver "fungerar i iOS standalone
PWA efter en tap" och "`energy` > 30 ggr/s". För A-2 krävs "'start' triggar < 300 ms", "två snabba
ljud → en trigger" och "60 s tystnad → ingen trigger". Klart-noterna säger själva "ej
enhetsverifierad" och "ej fältverifierad". `src/lib/audioTrigger.ts` har inget testfil, trots att
klassen kallas "ren, testbar". `useEnergyTrigger`/`useMicTrigger` importeras inte från någon
komponent, så flödet går inte att köra i appen förrän A-3. *Förslag:* markera `[~]` med "fält-/
enhetsverifiering kvar". Debounce- och tystnadskriterierna går att täcka med ett enhetstest på
`EnergyTrigger`.

**D-2 `[x]` mot en acceptans som inte längre finns i koden.** Acceptansen kräver att "posePhases ger
fyra timestamps" och "enhetstest på platå-/vändpunktslogik". `src/lib/posePhases.ts` och
`poseFrameSelection.ts` finns inte längre (ersatta av `poseEnvelope.ts` enligt ADR-002). Kriteriet
"noll jsDelivr-requests offline" är noterat som "ej browser-/offline-fältverifierad". *Förslag:* lägg
en rad under D-2 om att fasacceptansen ersattes av envelope-regressionstesterna, och notera om
offline-kravet är verifierat.

**D-3 `[x]` utan sitt acceptanskriterium.** BACKLOG säger själv att den ursprungliga specen
(≥ 80 % av 20 klipp inom ±150 ms) "ej byggt; ersatt av fält-instrumentering". Mätvärdet som
beslutsfork 1 i ROADMAP vilar på har aldrig tagits fram. *Förslag:* skriv uttryckligen i ROADMAP
att forken avgjordes på annan grund (cutover 2026-08-05, fältverifiering checkpoint 2), eller
markera D-3 `[~]`.

**W-1 och S-48 `[x]` med prod-delar som inte går att belägga i repot.** W-1-acceptansen kräver
"appen oförändrad … i prod med `cache_read_input_tokens` > 0". S-48:s fix av taket verkar först
efter `wrangler deploy`. Båda står som "kvar för Erik". Repot kan inte visa att deploy eller
D1-migrationen (`0002_create_api_usage.sql`) är gjorda. *Förslag:* bekräfta deployen och skriv
datum i W-1/S-48, eller låt dem stå `[~]` tills dess.

## 3. Milstolpar vars måldatum passerat utan statusändring

`docs/PLAN.md` innehåller inga milstolpar eller måldatum, bara avsnittet *Automatiserad
bevakning*, så ingen avvikelse finns där. Där står fortfarande "Routine 1/2 — TBD: beskrivning
tillkommer när routinen skapas", trots att den här konsistensroutinen kör regelbundet (PR #65–#74).
*Förslag:* fyll i routinebeskrivningarna. Daterade beslut finns i stället i `docs/ROADMAP.md`:

**Beslutsfork 1 (pose-selection, deadline 2026-07-31)** saknar utfallsrad. ROADMAP säger själv
"Uppdatera denna fil när en beslutsfork avgörs (datum + utfall)". Pose blev primär selektor
2026-08-05 (ADR-002), men ROADMAP beskriver fortfarande pose som "G2-tillgång" med trim-slider som
fallback. *Förslag:* lägg till datum och utfall under fork 1.

**Beslutsfork 2, G1-scopefrys "senast 2026-08-15"**, har passerat med 3,5 månader utan
utfallsrad. Efter datumet har G1-funktionalitet byggts ändå (UI-2, E-2, S-48 m.fl.), medan B/M5
inte är påbörjad. *Förslag:* skriv ut om frysen gäller, har flyttats eller har övergetts.

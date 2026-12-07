# Konsistenskontroll 2026-12-07

Automatisk körning. Jämförde BACKLOG, PLAN, ROADMAP, STATUS, handoff och `docs/decisions/` mot
`main` @ `c9da692` (senaste commit 2026-10-23). `npx vitest run`: **206/206 gröna**, `tsc -b` rent,
`npm run lint` 28 problem (2 fel i `src/`, resten i den incheckade `dev-dist/`, samma som baslinjen).
Bara avvikelser listas. Inga kanoniska dokument är ändrade.

## 1. Dokument som påstår något koden motsäger

**1.1 Handoffen säger att D-5 pass 3 pågår. BACKLOG och koden säger att det är klart.**
`docs/swingcheck-handoff.md` → *Pågående → D-5*: "Pass 3 — pågående (kod committad `cbade28`, ej
fältverifierad)". `docs/BACKLOG.md` D-5 har "Pass 3 KLAR (2026-08-08)", och all kod finns på `main`
(`videoChunkRing.ts`, `analysisQueue.ts`, `useSessionCapture.ts`, `SessionSwingList.tsx`). Det enda
som återstår är fältverifieringen.
*Förslag:* ändra raden till "Pass 3 klar (2026-08-08), ej fältverifierad".

**1.2 Handoffen anger fel standardvärde för Workerns `MAX_TOKENS`, och säger fortfarande att quick mode skickar 600.**
`docs/swingcheck-handoff.md` → *Miljövariabler*: "`MAX_TOKENS` … Default 2000". *Säkerhetsmodell*
punkt 3: "quick mode skickar 600". I koden är `worker/worker.ts:23` `DEFAULT_MAX_TOKENS = 4096`,
`worker/wrangler.toml:33` `MAX_TOKENS = "4096"`, och `src/lib/api.ts:34` `maxTokensFor()` räknar fram
`200+120·n` för quick mode (S-48). Raden under *Öppna trådar* om S-48 stämmer redan.
*Förslag:* ändra standardvärdet till 4096 och skriv om "quick mode skickar 600" till att
`max_tokens` skalas med antalet regler.

**1.3 Handoffen säger att metadata speglas till Supabase, men Supabase är hårdkodat avstängt.**
`docs/swingcheck-handoff.md` → *Tech stack* ("Supabase valfri metadataspegling"), *Fungerar*
("Historik i IndexedDB + valfri Supabase-spegling av metadata") och *Öppna trådar* ("RLS … faller
tyst tillbaka till IndexedDB"). `src/lib/supabase.ts:22` har `SUPABASE_DISABLED = true` sedan
2026-08-09, vilket BACKLOG nämner vid B-1. Ingen spegling sker oavsett env-variabler.
*Förslag:* skriv in avstängningen i handoffen (Tech stack, Fungerar och Öppna trådar) med
hänvisning till BACKLOG B-1.

**1.4 Workern har en tredje endpoint och en ny env-variabel som inte är dokumenterade.**
Commit `b3e217f` lade till `POST /log` ("batched remote debug sink", ej persisterad) i
`worker/worker.ts` och `VITE_REMOTE_LOG` i `src/lib/logger.ts`. `docs/swingcheck-handoff.md`
(*Tech stack*: "proxy mot Anthropic + `/api/log` → D1", miljövariabeltabellen och
*Säkerhetsmodell*) och `KONTEXT.md:28` ("Två ansvar") beskriver fortfarande bara två ansvar.
Workerns kommentar säger att origin-allowlisten är `/log`:s enda skydd och att den native-byggets
origin (t.ex. `capacitor://localhost`) måste läggas in. Det står ingenstans i dokumenten.
*Förslag:* lägg till `/log` i Tech stack och Säkerhetsmodell, och `VITE_REMOTE_LOG` i
miljövariabeltabellen.

**1.5 W-1 listar `ALLOWED_ORIGINS` som kvar för Erik, men värdet är redan satt.**
`docs/BACKLOG.md` W-1 → "Kvar för Erik … sätt `ALLOWED_ORIGINS` till prod-origin i
`worker/wrangler.toml`". Commit `619e586` satte det (`worker/wrangler.toml:25`,
`https://swing-check-henna.vercel.app/`, med avslutande snedstreck, vilket koden tolererar). Det som
kan återstå är deploy och D1-migreringen. Det går inte att verifiera härifrån.
*Förslag:* stryk den punkten under "Kvar för Erik" i W-1 och behåll migrering + deploy.

**1.6 STATUS.md beskriver läget från juli.**
`STATUS.md` (senast uppdaterad 2026-07-07) säger att ström A/B/C är "redo att starta", att
"rörelsebaserad svingdetektering … ännu inte verifierad" är det övergripande olösta problemet, och
lägger pose under *Horisont* som "fallback om rörelse-metoden når sin gräns". I koden är pose/envelope
primär väg (`frameExtractor.ts` → `selectViaPose`), pixel-diff är fallback, kontinuerligt
sessionsläge (D-5) finns, och A-1/A-2, C-1, UI-1/2, E-2, W-1 och S-48 är klara.
*Förslag:* skriv om *Nuvarande fokus* och *Horisont* efter BACKLOG. Paketnamnspunkten
(`swingcheck-temp`/`0.0.0`) stämmer fortfarande.

**1.7 ROADMAP säger att arkitekturreviewen saknas, men den finns.**
`docs/ROADMAP.md` → *Källnot*: "`docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` … finns inte i repot …
Dyker reviewen upp: reconcila mot avsnittet *Beslutsforkar*". Filen finns, och W-1 bygger på dess R2.
Ingen reconciliering är noterad.
*Förslag:* Erik reconcilierar reviewen mot *Beslutsforkar* och uppdaterar källnoten. Rutinen rör
inte ROADMAP.

**1.8 Lockfilen är osynkad med package.json, så en ren `npm ci` misslyckas.**
`package.json` har `@fontsource/outfit` (UI-1, "Outfit självhostat + precachat"), men posten saknas
helt i `package-lock.json`. `npm ci` avbryts med `EUSAGE … Missing: @fontsource/outfit@5.3.1 from
lock file`. UI-1 och senare poster rapporterar `npm run build` som verifierat. Det stämmer bara med
en befintlig `node_modules` eller med `npm install`. Den här körningen installerade med
`npm install` och återställde sedan lockfilen.
*Förslag:* kör `npm install` och committa den uppdaterade `package-lock.json` som en egen commit.

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**2.1 A-1 och A-2 (`docs/BACKLOG.md`).** Kriterierna "fungerar i iOS standalone PWA efter en tap"
(A-1), samt "'start' i normal miljö triggar <300 ms" och "60 s tystnad → ingen trigger" (A-2), kräver
enhet eller mikrofon. Båda posterna säger själva "ej enhetsverifierad"/"ej fältverifierad". Det finns
inga enhetstester för `audioTrigger.ts`/`EnergyTrigger` i repot (inga `*.test.ts` för dem bland de 17
testfilerna).
*Förslag:* markera `[~]` med "fältacceptans kvar (A-5)", eller lägg ett vitest-test på
`EnergyTrigger` för de kriterier som går att testa syntetiskt (debounce, tystnad, kalibrering).

**2.2 C-1 (`docs/BACKLOG.md`).** Kriterierna "Manifest validerar (inga Lighthouse-varningar)" och
"Maskable korrekt i preview" har ingen dokumenterad körning. Posten nämner bara att bygget genererar
ett korrekt manifest.
*Förslag:* kör Lighthouse PWA-audit en gång och notera resultatet, eller flytta kriteriet till C-2.

**2.3 D-2 (`docs/BACKLOG.md`).** Bockad `[x]`, men posten inleds med "Delvis". Kriterierna är
skrivna mot `posePhases.ts` ("ger fyra timestamps", "markörer i preview", "enhetstest på
platå-/vändpunktslogik"), och den modulen ersattes av `poseEnvelope.ts` (ADR-002). "Pose körs helt
utan nätverk … noll jsDelivr-requests" står som "ej browser-/offline-fältverifierad". Den
ursprungliga acceptansen gäller alltså inte längre och har inte ersatts.
*Förslag:* skriv om D-2:s acceptans så att den speglar envelope-vägen och regressionsharnessen, och
notera offline-verifieringen som öppen.

**2.4 D-3 (`docs/BACKLOG.md`).** Kriteriet "≥ 80 % inom ±150 ms på 20 klipp" uppfylldes inte. Posten
redovisar det ärligt och hänvisar till fältinstrumenteringen (`path`-loggen) i stället. Däremot står
det ingenstans vilken fallback-frekvens som har uppmätts, och därmed inte om villkoret för att
"återöppna" har prövats. Dokumentkravet "Utfallet skrivs in i ROADMAP (beslutsfork 1) +
`docs/oppna-fragor.md`" är inte uppfyllt i ROADMAP (se 3.1).
*Förslag:* lägg in uppmätt pose-/motion-andel från fältloggarna, eller markera ersättningskriteriet
som omätt.

**2.5 W-1 (`docs/BACKLOG.md`).** Kriteriet "appen oförändrad … i prod med `cache_read_input_tokens`
fortfarande > 0" kräver deploy. Posten listar det som "Kvar för Erik", och ingen senare post bekräftar
det. S-48 rapporterar `cache_read > 0` från sina mätanrop, men inte om de gick mot den härdade
prod-Workern.
*Förslag:* bekräfta efter nästa `wrangler deploy` (den behövs också för S-48:s tak på 4096) och
notera det i W-1.

## 3. Milstolpar i PLAN.md vars måldatum passerat utan statusändring

`docs/PLAN.md` innehåller inga milstolpar eller måldatum, bara två TBD-routines. Inget fynd där.

**Relaterat (ROADMAP, inte PLAN):** två datumsatta beslutsforkar i `docs/ROADMAP.md` har passerat
utan att filen uppdaterats. Filen föreskriver själv "Uppdatera denna fil när en beslutsfork avgörs
(datum + utfall)".
- **3.1 Beslutsfork 1, trigger 2026-07-31.** Den avgjordes i praktiken 2026-08-05 genom
  D-3-cutovern, utan 20-klippsmetriken. ROADMAP saknar datum och utfall.
- **3.2 Beslutsfork 2, G1-scopefrys senast 2026-08-15.** Ingen notering finns om att frysen trätt i
  kraft eller skjutits upp. Efter datumet har G1-funktionalitet fortsatt landa (S-48 2026-10-23), och
  M5 (ström B) är fortfarande opåbörjad.

*Förslag:* Erik för in utfall och datum för fork 1 och 2 i ROADMAP. Om PLAN.md är tänkt att bära
milstolpar bör de föras in där, så att den här kategorin får något att kontrollera.

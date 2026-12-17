# Konsistenskontroll 2026-12-17

Nattlig routine. Jämför BACKLOG, PLAN, ROADMAP, STATUS, handoff och `docs/decisions/` mot
repot på `main` @ `c9da692` (senaste commit 2026-10-23, S-48). Endast avvikelser. Förslagen
är förslag: ingenting utöver den här filen är ändrat.

**Repots läge vid körningen:** `vitest run` 17 filer / 206 tester gröna. `tsc -b` rent.
`npm run lint` **fallerar** (20 fel, 8 varningar). `npm ci` **fallerar** (låsfilen är ur synk).
Båda tas upp nedan.

---

## 1. Dokument som påstår något koden motsäger

**1.1 STATUS.md: hela "Nuvarande fokus" är från 2026-07-07.** `STATUS.md` säger att
Ström A/B/C är "redo att starta" och att rörelsebaserad detektering är "implementerad men ännu
inte verifierad". Enligt BACKLOG och koden är A-1, A-2, C-1, D-1…D-4, E-2, UI-1, UI-2, W-1 och
S-48 klara, D-5 är `[~]`, och pose-envelope är primär frame-selektor med pixel-diff som
fallback (`src/lib/frameExtractor.ts`, `selectViaPose`). Horisontraden "Pose-estimering som
fallback om rörelsemetoden når sin gräns" är inverterad mot verkligheten. Pekaren
"handoff → *Kritiskt olöst*" leder ingenstans, för avsnittet finns inte längre i
`docs/swingcheck-handoff.md`. *Förslag:* skriv om fokus till D-5-fältverifiering och
E-1/A-3/B-1, flytta pose ur Horisont, ta bort den döda pekaren och uppdatera datumet.

**1.2 KONTEXT.md: "Rörelsebaserad bildruteval, ingen pose-estimering".** `KONTEXT.md:19`
och `KONTEXT.md:42` beskriver pixel-diff som *den* metoden. Sedan D-3 (2026-08-05) är
pose/envelope primär och pixel-diff fallback (ADR-002, `frameExtractor.ts`). CLAUDE.md säger
att KONTEXT ska läsas före kodning, så en ny session får fel arkitekturbild. *Förslag:* byt
designbeslutet mot "pose-envelope primär (ADR-002), pixel-diff fallback (ADR-0001)" och
uppdatera dataflödesdiagrammet på rad 19.

**1.3 ADR-0001 har status "Antagen" utan ersättningsnot.**
`docs/adr/0001-motion-based-swing-detection.md` har fortfarande status *Antagen*, och titeln
"…utan pose-estimering" gäller inte längre. ADR-002 säger "Ersätter: fas-viktad klustring som
primär" och kallar ADR-0001 "orörd", men ADR-0001 hänvisar inte tillbaka. *Förslag:* sätt
status till "Delvis ersatt av ADR-002 (2026-08-05): pixel-diff är nu fallback" med en länk.

**1.4 ROADMAP.md säger att arkitekturgenomgången inte finns.** `docs/ROADMAP.md:6` säger
att `docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` "finns inte i repot". Den lades till i
`92e54ca` (2026-08-02), och W-1 bygger på dess R2. ROADMAP ber själv om att den reconcilas mot
*Beslutsforkar* när den dyker upp, men det har inte gjorts. *Förslag:* ta bort källnoten och
gör den reconciliation som noten beskriver.

**1.5 ROADMAP.md M3: "10 st" frames.** `docs/ROADMAP.md:47` (och prompt 2, rad ~133)
räknar kostnaden på 10 frames per sving. `ANALYSIS_FRAME_COUNT = 32` sedan 2026-08-11
(`src/lib/frameExtractor.ts:68`, som handoff också beskriver). M3:s baslinje för
"≥ 40 % färre tokens" stämmer därför inte längre. *Förslag:* räkna om M3/E-1:s baslinje
med 32 frames. Notera också att sessionsvägen redan beskärs till ≤ 900 px av E-2, så att
E-1 bara gäller klippvägen.

**1.6 ROADMAP.md beslutsforkar 1 och 2: datumen har passerat utan att utfallet skrivits
in.** Fork 1 (hård trigger "D-3 fältkörd senast 2026-07-31") och fork 2 (G1-scopefrys
"senast 2026-08-15") står kvar som om de vore öppna. D-3 är bockad, med avvikelsen att
20-klippsmetriken ersattes av fältinstrumentering (`docs/BACKLOG.md` D-3). Ingen F-1
(trim-slider) har skapats, och efter 2026-08-15 har det byggts G1-funktionalitet (UI-2,
S-48, D-5-pass). *Förslag:* skriv in det faktiska utfallet för fork 1 (cutover på checkpoint
2 + `path`-logg som kvalitetssignal) och ta ställning till fork 2 (frys eller nytt datum).

**1.7 Odokumenterad remote-logging-väg (`b3e217f`).** `src/lib/logger.ts` har nu
`VITE_REMOTE_LOG=true`, som batch-postar **alla nivåer** till `POST /log`, och Workern har en
ny `/log`-endpoint (`worker/worker.ts:57–58`) "för native build". Varken BACKLOG, handoff,
KONTEXT eller README:s miljövariabeltabell nämner `VITE_REMOTE_LOG`, `/log` eller en native
build. KONTEXT och handoff säger fortfarande "Workern: proxy + `/api/log` (ERROR)".
Commiten saknar också BACKLOG-post, vilket bryter mot arbetsregeln. *Förslag:* lägg till en
BACKLOG-post (W-2 eller liknande), lägg in raden `VITE_REMOTE_LOG` i miljötabellerna och
skriv en mening i handoff om native-spåret (vad det är och om det är aktivt).

**1.8 "Build + lint rena": `npm run lint` fallerar på `main`.** BACKLOG (D-2-patcharna,
E-2, S-48: "`npm test` 157/157, build + lint rena") och handoff:168 säger att lint är rent.
`eslint .` ger 20 fel. 18 av dem ligger i `dev-dist/workbox-*.js` och `dev-dist/registerSW.js`,
som är **spårade i git trots att `.gitignore:20` ignorerar `dev-dist/`**. Två är riktiga
fel med `react-hooks/set-state-in-effect`: `src/components/Analysis/FrameLightbox.tsx:27`
och `src/hooks/useHistory.ts:93` (pluginversionen är densamma som i låsfilen, 7.1.1).
Påståendena gällde troligen "lint på ändrade filer" (D-3 säger det uttryckligen). *Förslag:*
kör `git rm --cached -r dev-dist`, fixa eller dokumentera de två hook-felen och skriv
"lint (ändrade filer)" där det är vad som körts.

**1.9 package-lock.json är ur synk med package.json.** `61a0b46` (UI-1, 2026-08-10) lade
till `@fontsource/outfit` i `package.json` men inte i låsfilen, så `npm ci` avbryts med
"Missing: @fontsource/outfit@5.3.1 from lock file". UI-1 är bockad och handoff säger att
Outfit är "självhostat + precachat". En ren CI-/deploy-installation med `npm ci` går inte
igenom. *Förslag:* kör `npm install` och committa den uppdaterade låsfilen.

**1.10 W-1-avsnittet anger fortfarande `MAX_TOKENS` default 2000.** `docs/BACKLOG.md`
(W-1) säger "`MAX_TOKENS` (default 2000)" och "`max_tokens: 999999` → 2000". Koden har
`DEFAULT_MAX_TOKENS = 4096` (`worker/worker.ts:23`) och `worker/wrangler.toml` har
`MAX_TOKENS = "4096"` sedan S-48. S-48 nämner höjningen men W-1-texten är inte
uppdaterad. *Förslag:* lägg till en hänvisning i W-1, t.ex. "höjt till 4096 i S-48".

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**2.1 D-3 `[x]`: acceptansmetriken har aldrig körts.** Acceptansen är "≥ 80 % inom
±150 ms på 20 klipp, utfallet skrivs in i ROADMAP fork 1 + `docs/oppna-fragor.md`". Enligt
BACKLOG gjordes cutovern på 3 klipp och metriken "ersattes" av fältinstrumentering. Ingen
data från `path`-loggen (pose- respektive motion-andel i fält) finns redovisad någonstans,
och ROADMAP fork 1 är inte uppdaterad (se 1.6). *Förslag:* markera `[~]` tills
fält-fallback-frekvensen är redovisad, eller skriv om acceptansen till det som faktiskt
gäller.

**2.2 W-1 `[x]` och S-48 `[x]`: prod-delen kräver deploy som inte kan verifieras från
repot.** W-1:s acceptans inkluderar "appen oförändrad i prod med `cache_read_input_tokens`
> 0", och "Kvar för Erik" listar `d1 migrations apply --remote` och bekräftelse efter
deploy. S-48 säger att Workerns 4096 "kräver `wrangler deploy`, till dess gäller 2000".
Ingen anteckning visar att detta är gjort. Prod-origin finns nu i `worker/wrangler.toml`.
Observera också att rot-`npm run deploy` kör `wrangler deploy` mot **`wrangler.jsonc`**
(`swingcheck-temp`, assets-only), inte mot `worker/wrangler.toml` (`swingcheck-api`).
CLAUDE.md:s deploykommando deployar alltså inte Workern. *Förslag:* lägg till en rad
"deployad + migrering körd YYYY-MM-DD" i W-1/S-48, eller `[~]` tills det är bekräftat, och
förtydliga deploykommandot för Workern i CLAUDE.md/README.

**2.3 UI-1 `[x]` och UI-2 `[x]`: inte enhetsverifierade.** Båda är bockade men handoff
säger "Ej enhetsverifierad" (Club Cream) och ger UI-2 ett eget verifieringsläge.
Acceptansen för safe-area och rendering kräver en iPhone. Om det är avsiktligt att bocka
utan enhetsverifiering är det konsekvent med D-5:s "Kvar att verifiera av Erik", men då
hör de hemma som `[~]` enligt arbetsregeln för halvgjort. *Förslag:* `[~]` med "kvar:
enhetsverifiering på iPhone", eller en uttalad regel i BACKLOG om att "fältverifiering kvar"
inte hindrar `[x]`.

**2.4 C-1 `[x]`: "Manifest validerar (inga Lighthouse-varningar)" är inte belagt.**
Ikonerna finns (`public/icon-*.png`, maskable i `vite.config.ts`), men ingen
Lighthouse-körning finns dokumenterad. *Förslag:* notera resultatet av en Lighthouse-körning
i C-1, eller formulera om kriteriet.

## 3. Milstolpar i PLAN.md vars måldatum passerat utan statusändring

Inga. `docs/PLAN.md` innehåller bara avsnittet *Automatiserad bevakning*, utan milstolpar
eller datum. Routine 1 och 2 står fortfarande som "TBD", trots att den här konsistenskontrollen
körs varannan natt. *Förslag:* fyll i beskrivningen av den här routinen i PLAN.md. De
daterade beslutspunkterna finns i ROADMAP och är redan tagna upp under 1.6.

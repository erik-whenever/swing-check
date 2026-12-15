# Konsistenskontroll 2026-12-15

Nattlig routine. Jämfört: `docs/BACKLOG.md`, `docs/PLAN.md`, `docs/ROADMAP.md`, `STATUS.md`,
`docs/swingcheck-handoff.md`, `docs/decisions/` (+ `docs/oppna-fragor.md` där en uppgift pekar dit)
mot `main` @ `c9da692` (senaste commit 2026-10-23), `npx vitest run` (17 filer, **206/206 gröna**),
`tsc -b` (rent), `eslint .` (28 problem, samma som baslinjen i UI-2), `// OSÄKER:`-markeringar
och koden. Endast avvikelser. Inga ändringar gjorda — bara förslag.

> **Läget oförändrat sedan förra körningen (2026-12-13, PR #81).** Ingen commit på `main` sedan
> 2026-10-23, så alla fynd nedan är desamma och omverifierade i dag. Ett processfynd först.

---

## 0. Process: 25 otriagerade inbox-PR:er

Det finns **25 öppna PR:er** från den här routinen (#67–#81 bara de senaste 15), alla med i
stort sett samma fynd, ingen mergad eller stängd. `docs/inbox/README.md` säger att filer äldre än
30 dagar utan åtgärd raderas, men eftersom inga av dem når `main` gäller den regeln aldrig — de
ligger kvar som branches. **Förslag:** triagera en av dem (t.ex. den här), stäng resten, och låt
routinen hoppa över att öppna en ny PR när `main` inte rört sig och fynden är identiska med en
redan öppen PR (ändring i routinens prompt, inte i repot).

---

## 1. Dokument som påstår något koden motsäger

**1.1 `package-lock.json` saknar `@fontsource/outfit` — `npm ci` fallerar.**
`package.json` deklarerar `@fontsource/outfit` (inlagd i `61a0b46`, 2026-08-10, UI-1) och
`src/index.css` importerar den, men låsfilen är aldrig uppdaterad. `npm ci` avbryter med
`EUSAGE … not in sync … Missing: @fontsource/outfit@5.3.1 from lock file`; `npm install` skriver
om låsfilen (+36 rader) innan något går att köra. BACKLOG UI-1 och handoffen anger "build + test
rena" — sant bara med en befintlig `node_modules`. **Förslag:** `npm install` och committa
`package-lock.json` separat.

**1.2 `STATUS.md` är ~5 månader inaktuell.**
"Senast uppdaterad: 2026-07-07"; säger att Ström A/B/C är "redo att starta", att
rörelsebaserad detektering är den overifierade huvudvägen och att pose ligger under *Horisont*.
Koden: pose-envelopen är primär selektor (`src/lib/frameExtractor.ts`, `selectViaPose`), pixel-diff
är fallback; D-1…D-4, D-5 pass 1–4, E-2, UI-1/2, W-1, S-48 är gjorda. **Förslag:** skriv om
*Nuvarande fokus* (D-5-fälttest, Worker-deploy, A-3/B) och stryk pose-raden under Horisont.

**1.3 Handoffen: `MAX_TOKENS`-default och "quick mode skickar 600".**
`docs/swingcheck-handoff.md` → *Miljövariabler* anger `MAX_TOKENS` "Default 2000", och
*Säkerhetsmodell* p. 3 "quick mode skickar 600". Koden: `worker/worker.ts:23`
`DEFAULT_MAX_TOKENS = 4096`; `src/lib/api.ts:34` `maxTokensFor()` skalar med regelantal (quick
`200+120·n`). **Förslag:** default → 4096, ersätt "600" med hänvisning till `maxTokensFor`.

**1.4 Handoffen beskriver Supabase-spegling som aktiv.**
*Tech stack*, *Fungerar* och *Öppna trådar* beskriver valfri metadataspegling som körs.
`src/lib/supabase.ts:22` `SUPABASE_DISABLED = true` → klienten är alltid `null`. BACKLOG (B-1)
noterar avstängningen, handoffen inte. **Förslag:** för in avstängningen i handoffen.

**1.5 `docs/oppna-fragor.md` F1 står öppen med inaktuell premiss.**
F1 ("Håller den rörelsebaserade detekteringen i praktiken?") behandlar pixel-diff som vägen. D-3:s
spec kräver att utfallet skrivs in här och "stänger F1-komplexet" — ej gjort. **Förslag:** stäng
eller omformulera till den faktiska frågan (fält-fallback-frekvens via `Frame selection` `path`).

**1.6 BACKLOG D-4: "två" kopior av `weightedHands` — det är tre.**
D-4 *Kvar* nämner `poseEnvelope.ts` + `poseSegments.ts`. En tredje finns i
`src/lib/livePoseLoop.ts:402`. **Förslag:** uppdatera kvar-raden till tre filer.

**1.7 BACKLOG W-1 "Kvar för Erik: sätt `ALLOWED_ORIGINS`" — redan gjort.**
`worker/wrangler.toml:25` har prod-origin (`619e586`). Raden listar det fortfarande som kvar.
**Förslag:** stryk den delen av kvar-raden (migration + deploy-bekräftelse återstår, se 2.3).

**1.8 `docs/PLAN.md`: routines står som "TBD".**
Den här routinen körs varannan natt och skriver till `docs/inbox/`. **Förslag (Erik):** fyll i
beskrivningen — routinen redigerar inte PLAN.md.

---

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**2.1 D-2 `[x]` — acceptansen avser kod som inte finns.**
"`posePhases` ger fyra timestamps; markörer i preview; noll jsDelivr-requests." `posePhases.ts`
finns inte (ersatt av `poseEnvelope.ts`, ADR-002), fasmarkörerna försvann med A/B-toggeln i D-3,
offline är "ej browser-/offline-fältverifierad". Statusraden börjar fortfarande "**Delvis**".
Självhost i kod stämmer (`poseDetector.ts`, ingen jsdelivr-referens i `src/`). **Förslag:** skriv
om acceptansen till vad som levererades, eller `[~]`.

**2.2 D-3 `[x]` — 20-klippsmetriken aldrig körd, ersättningssignalen orapporterad.**
Avvikelsen är ärligt noterad, men ingen siffra för `Frame selection` `path`-frekvensen finns i
något dokument. **Förslag:** notera en fallback-frekvens från fältloggar, eller "klar på avvikande
kriterium — fältsignal saknas".

**2.3 W-1 `[x]` och S-48 `[x]` — kräver deploy som inte är bekräftad.**
W-1:s acceptans inkluderar prod med `cache_read_input_tokens` > 0 och D1-migrering `api_usage`;
S-48:s 4096-tak gäller inte i prod före Worker-deploy. Inget i repot bekräftar någon av dem.
Obs: `npm run deploy` kör `wrangler deploy` mot rotens `wrangler.jsonc` (appen), inte
`worker/wrangler.toml` — Workern deployas separat. **Förslag:** bekräfta deploy + migration med
datum, annars `[~]`.

**2.4 D-4 `[x]` / ADR-003 — perceptuell verifiering fortfarande öppen.**
Face-ons finish-golden (4,83 → 4,70) och session-multis tre svingtider är "Obekräftat i fält"
(`ADR-003-draft.md` status) sedan 2026-08-08, medan handoffen säger "Ström D — klar …
fältverifierad". **Förslag:** bocka av med datum, eller låt handoffen säga att D-4:s golden är
overifierad.

---

## 3. Milstolpar med passerat måldatum utan statusändring

**`docs/PLAN.md` innehåller inga milstolpar eller måldatum** — inget att rapportera där.
Närliggande i `docs/ROADMAP.md` (daterad 2026-07-07, aldrig uppdaterad):

**3.1 Beslutsfork 1 — deadline 2026-07-31 passerad, utfall ej inskrivet.**
Regeln: missad D-3-metrik eller ej fältkörd 2026-07-31 → trim-slider + pose som overlay. I stället
blev pose primär (D-3, 2026-08-05, 3 klipp). Rimligt, men motsatt regeln och inte inskrivet.
**Förslag:** skriv in datum + utfall + motivering under fork 1.

**3.2 Beslutsfork 2 — G1-scopefrys senast 2026-08-15, ingen statusändring.**
Fyra månader passerat; M2 (18/20) ej mätt, A-5 öppen, M5/B-1 ej påbörjad. **Förslag:** markera
forken avgjord eller förläng med nytt datum.

# Konsistenskontroll 2026-12-19

Nattlig routine. Jämfört: `docs/BACKLOG.md`, `docs/PLAN.md`, `docs/ROADMAP.md`, `STATUS.md`,
`docs/swingcheck-handoff.md`, `docs/decisions/` mot `main` @ `c9da692` (senaste commit 2026-10-23).
Repo-läge: `vitest run` 206/206 gröna, `tsc -b` rent, 11 `// OSÄKER:`-markeringar (alla redan
nämnda i handoff/ADR). Endast avvikelser nedan; inga ändringar gjorda i kanoniska dokument.

## 1. Dokument som påstår något koden motsäger

**1.1 `STATUS.md` — hela "Nuvarande fokus" och "Horisont" är inaktuella (senast uppdaterad 2026-07-07).**
Filen säger att Ström A/B/C är "redo att starta", att *rörelsebaserad* svingdetektering är den
overifierade huvudvägen, och listar pose-estimering som framtida fallback. Koden säger motsatsen:
pose-envelopen är primär väg (`src/lib/frameExtractor.ts` → `selectViaPose`, pixel-diff är fallback
enligt ADR-002), och A-1/A-2, C-1, D-1…D-4, E-2, W-1, S-48, UI-1/UI-2 är klara. *Förslag:* skriv om
"Nuvarande fokus" till D-5 pass 3-fältverifiering + A-3 + Ström B, och stryk pose ur "Horisont".

**1.2 `docs/swingcheck-handoff.md` → Miljövariabler: `MAX_TOKENS` "Default 2000".**
`worker/worker.ts:23` har `DEFAULT_MAX_TOKENS = 4096`, och `worker/wrangler.toml` sätter 4096.
Samma fil, *Säkerhetsmodell* punkt 3, säger "quick mode skickar 600" — `src/lib/api.ts` skalar
numera med `maxTokensFor` (quick `200+120·n`, se kommentaren på rad 28). *Förslag:* ändra default
till 4096 och ersätt 600-exemplet med `maxTokensFor`. (Samma "default 2000" står i BACKLOG W-1:s
klartext — noteras, ej åtgärdat här.)

**1.3 `docs/ROADMAP.md` → Källnot: "`docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` … finns inte i repot".**
Filen finns (`docs/reviews/ARCHITECTURE_REVIEW_2026-07.md`, R2 markerad åtgärdad 2026-08-11).
*Förslag:* stryk källnoten eller gör den reconciliation som noten själv föreskriver.

**1.4 `docs/ROADMAP.md` → M3: "Frames skickas idag i upp till 1080×1920 (10 st) → ~1 800 input-tokens/frame".**
`src/lib/frameExtractor.ts:68` `ANALYSIS_FRAME_COUNT = 32`; sessionsvägen beskärs via
`poseCropBox` till långsida ≤ 900 px (handoff anger 213–231 tokens/bild); klippvägen capar bredd
till 1280 (`frameExtractor.ts:133`). Kostnadsbilden M3 vilar på stämmer inte längre, och E-2
har i praktiken levererat mer än M3:s mål för sessionsvägen. *Förslag:* uppdatera M3 med E-2-utfallet
och avgör om E-1 fortfarande behövs eller bara gäller klippvägen.

**1.5 `docs/ROADMAP.md` → Reconciliation: "D-1 pass 1 på `stream-d`" som aktuellt läge.**
Ström D är klar och mergad till `main` (handoff *Pågående*, ADR-002/003). *Förslag:* uppdatera
lägesbeskrivningen eller markera avsnittet som historiskt.

**1.6 `docs/PLAN.md` → "Routine 1 — TBD / Routine 2 — TBD".**
Minst en routine (denna, nattlig konsistenskontroll varannan dag 03:00) körs och skriver till
`docs/inbox/`. *Förslag:* fyll i beskrivningen (Erik redigerar själv — routinen får inte röra PLAN.md).

**1.7 `docs/decisions/ADR-003-draft.md` — filnamn och rubrik säger "UTKAST", Status säger "Hela ADR:n är byggd".**
*Förslag:* byt namn till t.ex. `ADR-003-continuous-session.md`, ta bort "(UTKAST)" och uppdatera
länkarna i handoff/BACKLOG.

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**2.1 `docs/BACKLOG.md` → D-3 `[x]`.**
Acceptansen var ≥ 80 % av 20 klipp inom ±150 ms, med utfallet inskrivet i ROADMAP beslutsfork 1,
`docs/oppna-fragor.md` (stäng F1) och en resultattabell i `pose-detection.md`. Uppgiften
dokumenterar ärligt att 20-klippsutvärderingen ersattes av fältloggning (`Frame selection` `path`),
men följdstegen gjordes inte: ROADMAP fork 1 har kvar triggern "senast 2026-07-31", och
`oppna-fragor.md` F1 står fortfarande som ÖPPEN med motion-detektering som huvudväg. Ingen
uppmätt pose-vs-motion-fallbackfrekvens finns i repot. *Förslag:* skriv in beslutet (fält-
instrumentering ersätter 20-klippsmetriken) i ROADMAP fork 1 och stäng/omformulera F1.

**2.2 `docs/BACKLOG.md` → W-1 `[x]`.**
Acceptansen kräver "appen oförändrad … i prod med `cache_read_input_tokens` fortfarande > 0".
Det kräver deploy + `wrangler d1 migrations apply … --remote`, listat som "Kvar för Erik".
`ALLOWED_ORIGINS` är nu satt (`619e586`), men inget i repot visar att deploy/migration körts eller
att cache-läsningen bekräftats i prod. *Förslag:* `[~]` tills Erik bekräftat, eller en rad i
handoff med datum för prod-verifieringen.

**2.3 `docs/BACKLOG.md` → S-48 `[x]`.**
Fixen gäller fullt först när Workern deployats med `MAX_TOKENS = 4096`; handoff *Öppna trådar*
säger att prod klampar till 2000 tills dess. Ingen deploy-bekräftelse i repot sedan 2026-10-23.
*Förslag:* notera deploy-datum i handoff när det är gjort och stäng den öppna tråden.

## 3. Milstolpar med passerat måldatum utan statusändring

`docs/PLAN.md` innehåller inga milstolpar eller måldatum — inget att rapportera där. Däremot har
`docs/ROADMAP.md` två datumstyrda beslut som passerat utan statusändring:

**3.1 `docs/ROADMAP.md` → Beslutsfork 1: "om D-3 inte är fältkörd senast 2026-07-31 → manuell trim-slider".**
Datumet passerat; D-3 cutover:ades 2026-08-05 utan 20-klippsmetriken, men forken är inte
uppdaterad med att trim-slidern valdes bort. Se 2.1.

**3.2 `docs/ROADMAP.md` → Beslutsfork 2: "G1-scopefrys … senast 2026-08-15", därefter "all kapacitet till M5→M6".**
Datumet passerat för fyra månader sedan. Enda arbetet efter det är G1-fixen S-48 (2026-10-23),
medan Ström B (M5) har noll avbockade uppgifter (B-1…B-3 `[ ]`) och ingen commit sedan 2026-08-11. Ingen status i ROADMAP säger om
frysen trädde i kraft, sköts upp eller övergavs. *Förslag:* skriv in ett beslut i fork 2 — nytt
datum eller uttrycklig omprioritering.

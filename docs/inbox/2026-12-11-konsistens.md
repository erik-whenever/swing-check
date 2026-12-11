# Konsistenskontroll 2026-12-11

Underlag: `main` @ `c9da692` (senaste commit 2026-10-23, S-48). `npx vitest run`: **206/206 gröna**
(17 filer). Tidigare konsistensrapporter (`claude/konsistens-2026-10-27`, `-10-29`,
`claude/consistency-2026-10-31`) är inte mergade, och deras fynd står kvar. Fynd som är nya sedan dess är märkta **NY**.

## 1. Dokument som påstår något koden motsäger

**NY: `package-lock.json` saknar `@fontsource/outfit`, så `npm ci` misslyckas.** `package.json:20` deklarerar
`"@fontsource/outfit": "^5.3.0"` (inlagt i `61a0b46`, UI-1), men lockfilen committades aldrig med den.
`npm ci` avbryter med `EUSAGE … Missing: @fontsource/outfit@5.3.1 from lock file`. Handoff
(`docs/swingcheck-handoff.md:57`) och BACKLOG UI-1 säger att Outfit är "självhostat + precachat". Det
stämmer bara om bygget kör `npm install`. Varje reproducerbar installation (CI, `npm ci`) går sönder.
Förslag: kör `npm install` och committa den uppdaterade `package-lock.json` som en egen fix-commit.

**NY: Handoffs miljövariabeltabell anger fel default för `MAX_TOKENS`.** `docs/swingcheck-handoff.md:289`
säger "Default 2000". Både `worker/worker.ts:23` (`DEFAULT_MAX_TOKENS = 4096`) och `worker/wrangler.toml`
(`MAX_TOKENS = "4096"`) säger 4096 sedan S-48. Förslag: ändra raden till "Default 4096 (S-48)".

**NY: Handoffs säkerhetsmodell beskriver ett fast quick-mode-värde som inte längre finns.**
`docs/swingcheck-handoff.md:310` säger "quick mode skickar 600". Sedan S-48 skalar `src/lib/api.ts:34`
`maxTokensFor` värdet med antalet regler: quick `200+120·n`, detaljerat `400+250·n`, tak 4096. Förslag:
ersätt parentesen med en hänvisning till `maxTokensFor`.

**NY: Handoff listar Supabase-spegling under "Fungerar", men lagret är avstängt i koden.**
`docs/swingcheck-handoff.md:78` säger "Historik i IndexedDB + valfri Supabase-spegling av metadata".
Raderna 240–241 beskriver tyst fallback vid RLS-nekande. Men `src/lib/supabase.ts:22` har
`SUPABASE_DISABLED = true` sedan `ea55c31` (2026-08-09), så klienten skapas aldrig och ingen spegling
sker. BACKLOG B-1 (rad 231) dokumenterar avstängningen, men handoff gör det inte. Förslag: flytta
raden från *Fungerar* till *Öppna trådar* med hänvisning till `SUPABASE_DISABLED`.

**NY: ROADMAP:s källnot säger att arkitekturreviewen saknas, men den finns.** `docs/ROADMAP.md:6`
säger att `docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` "finns inte i repot". Filen finns, och
BACKLOG W-1 (rad 1132, 1176) länkar till den. Förslag: ta bort noten och reconcila mot reviewen, som noten själv föreskriver.

**NY: Kostnadsunderlaget i ROADMAP M3 och BACKLOG E-1 utgår från 10 bildrutor.** `docs/ROADMAP.md:47`
och `docs/BACKLOG.md:970` räknar med "~1 800 tokens/frame × 10". `src/lib/frameExtractor.ts:68` har
`ANALYSIS_FRAME_COUNT = 32`, och handoff (rad 186–190) mäter 213–231 tokens/bild efter E-2-beskärningen i
sessionsvägen. E-1:s mål på ≥ 40 % reduktion gäller nu bara klipp-vägen. Förslag: omformulera E-1 med
dagens baslinje, eller stryk den om klipp-vägens kostnad inte längre är relevant.

**STATUS.md är föråldrad (kvarstår sedan 2026-10-31).** Den är daterad 2026-07-07 och säger att Ström A/B/C är
"redo att starta". Pose står under "Horisont", och rörelsedetektering beskrivs som huvudspåret. I koden är
pose/envelope den primära selektorn (`frameExtractor.ts` → `selectViaPose`). C-1, D-1–D-4, E-2, UI-1/2,
W-1 och S-48 är klara. Förslag: skriv om filen från BACKLOG/handoff, eller gör den till en ren pekare.

**BACKLOG D-2 och `docs/pose-detection.md` pekar på filer som inte finns (kvarstår).** `src/lib/posePhases.ts`
och `src/lib/poseFrameSelection.ts` saknas, och envelope-modulerna har ersatt dem. Förslag: markera
avsnitten som ersatta av `poseEnvelope.ts`/`poseEnvelopeSelection.ts`.

**Två ADR-kataloger (kvarstår).** ADR-0001 ligger i `docs/adr/` och ADR-002/003 i `docs/decisions/`. CLAUDE.md
pekar bara på `docs/adr/`. Förslag: samla ADR:erna i en katalog.

**`docs/PLAN.md` beskriver båda routines som "TBD" (kvarstår).** Den här konsistenskontrollen körs. Förslag:
fyll i beskrivningen. (Rapporten redigerar inte PLAN.md.)

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**D-3 (`docs/BACKLOG.md:505`) är `[x]` på 3 klipp, inte på den spec:ade 20-klipps-metriken (kvarstår).**
Avvikelsen är ärligt dokumenterad, men D-3 krävde att utfallet skrevs in i `docs/oppna-fragor.md`. Där är F1
(rad 28–29) fortfarande **ÖPPEN**, och fält-fallbackstatistiken från `path`-loggen redovisas ingenstans.
Förslag: stäng F1 med cutover-beslutet, eller sätt D-3 till `[~]`.

**D-2 (`docs/BACKLOG.md:329`) är `[x]` men levererade inte `posePhases`, som acceptansen (rad 501) kräver (kvarstår).**
Acceptansen kräver att "posePhases ger fyra timestamps", och modulen finns inte. Förslag: skriv om acceptansen
till det som faktiskt levererades (självhost + envelope), eller sätt `[~]`.

**NY: S-48 (`docs/BACKLOG.md:1097`) är `[x]`, men fixen gäller inte i produktion förrän Workern deployas.**
BACKLOG och handoff (rad 214–220) säger själva att prod klampar till 2000 tills `wrangler deploy` körs. Inget
i repot visar att den har körts. 8+ regler i detaljerat läge klipps fortfarande i prod. Förslag: lägg till
"Worker deployad (datum)" som explicit acceptanspunkt och bocka av när den är bekräftad.

**W-1 (`docs/BACKLOG.md:1138`) är `[x]` med acceptanskravet "appen oförändrad … i prod med
`cache_read_input_tokens` > 0".** Prod-verifieringen går inte att kontrollera från repot. Förslag: notera
datum och belägg (logg-rad) för prod-verifieringen i W-1.

**E-2 och UI-1 är `[x]`, men handoff säger "ej fältverifierad" respektive "ej enhetsverifierad" (rad 63,
221).** Det är ärligt dokumenterat, men det står inte uttryckligen om fältverifiering ingår i acceptansen.
Förslag: gör det explicit, eller skapa uppföljningsuppgifter för verifieringen.

## 3. Milstolpar vars måldatum passerat utan statusändring

`docs/PLAN.md` innehåller inga datumsatta milstolpar, så inga avvikelser finns där. Datumsatta mål finns
bara i `docs/ROADMAP.md`:

- **Beslutsfork 1, senast 2026-07-31.** Passerat med 4+ månader. D-3 är kringgått via cutover, men ROADMAP
  innehåller inget utfall, och F-1 (trim-slider) finns inte i BACKLOG.
- **Beslutsfork 2 (G1-scopefrys / M2 18/20), senast 2026-08-15.** Passerat med ~4 månader. A-3 och A-5 är `[ ]`,
  och `voiceStartEnabled`/`swingStartTimestamp` finns inte i `src/`. Ingen frys eller avvikelse är noterad,
  och nytt G1-arbete (UI-2, D-5, E-2, S-48) har tillkommit efteråt.
- **Inga commits på `main` sedan 2026-10-23 (7 veckor).** Handoff och BACKLOG är daterade 2026-10-23, och
  ROADMAP/STATUS är kvar på 2026-07-07.

Förslag: skriv in datum + utfall för fork 1 och 2 i ROADMAP. Det är Eriks beslut, och rapporten redigerar inte filen.

## Öppna `// OSÄKER:`-markeringar

Det finns 11 markeringar i `src/lib/` (`videoChunkRing`, `livePoseLoop`, `poseEnvelope`, `poseDetector`,
`poseTrajectory`). Ingen av dem motsägs av dokumenten, och ingen är avprickad mot fältdata.

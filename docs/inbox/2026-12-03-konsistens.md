# Konsistenskontroll 2026-12-03

Automatisk jämförelse av dokumenten mot repots faktiska tillstånd på `main` (`c9da692`, senaste commit 2026-10-23).
Baslinje vid körningen: `npx vitest run` gav 206/206 gröna, `tsc -b` gav inga fel och `npm run lint` gav 28 problem (samma som UI-2:s baslinje).
`npm ci` **misslyckas** (se fynd 1.1). Här står bara avvikelser. Förslagen är inte genomförda.

## 1. Dokument som påstår något koden motsäger

**1.1 `package-lock.json` saknar `@fontsource/outfit`, så `npm ci` misslyckas.**
`docs/BACKLOG.md` UI-1 och `docs/swingcheck-handoff.md` (*Fungerar → Club Cream*) säger att Outfit är "självhostat + precachat" och att `npm run build` är verifierat.
`package.json` deklarerar `@fontsource/outfit` (sedan `61a0b46`, 2026-08-10), men lockfilen uppdaterades senast `c8e633a` (2026-08-05).
`npm ci` stoppar därför med `Missing: @fontsource/outfit@5.3.0 from lock file`. En ren CI-installation eller deploy från lockfilen fungerar inte.
*Förslag:* kör `npm install` och committa den uppdaterade `package-lock.json`.

**1.2 `src/lib/posePhases.ts` och `src/lib/poseFrameSelection.ts` finns inte, och har aldrig funnits i git-historiken.**
`docs/pose-detection.md:178` beskriver `posePhases.ts`/`detectSwingPhases` som en befintlig fil. Det gör även `docs/BACKLOG.md` D-2, som dessutom nämner `poseFrameSelection.ts`/`selectPhaseWeightedFrames`.
`git log --all` hittar ingen commit som rör filerna. Fas-logiken lever i praktiken i `poseEnvelope.ts`/`poseEnvelopeSelection.ts` (ADR-002).
*Förslag:* markera avsnittet i `pose-detection.md` som historiskt eller ersatt av ADR-002, och peka på de filer som faktiskt finns.

**1.3 Handoffens tabell anger fel default för `MAX_TOKENS`, och W-1-texten om quick mode stämmer inte längre.**
`docs/swingcheck-handoff.md` (*Miljövariabler*) säger att default är 2000, och *Säkerhetsmodell* säger att "quick mode skickar 600".
Koden har `DEFAULT_MAX_TOKENS = 4096` i `worker/worker.ts:23` och `MAX_TOKENS = "4096"` i `worker/wrangler.toml:33`. `src/lib/api.ts:34` (`maxTokensFor`) skalar med antalet regler sedan S-48.
Samma gamla siffror (2000/600) står i BACKLOG W-1.
*Förslag:* sätt default till 4096 i tabellen och beskriv `maxTokensFor` i stället för den fasta 600-gränsen.

**1.4 Handoffen beskriver Supabase som aktivt valfritt, men koden har stängt av det helt.**
`docs/swingcheck-handoff.md` säger under *Tech stack* "Supabase valfri metadataspegling" och under *Fungerar* "Historik i IndexedDB + valfri Supabase-spegling". Miljövariabeltabellen säger att `VITE_SUPABASE_*` ger cross-device-historik. *Öppna trådar* säger att RLS "faller tyst tillbaka".
Men `src/lib/supabase.ts:22` har `SUPABASE_DISABLED = true`, så klienten är alltid `null`, oavsett vilka env-variabler som är satta. Bara BACKLOG nämner avstängningen. Handoffen, STATUS och KONTEXT gör det inte.
*Förslag:* lägg in avstängningen i handoffen under *Tech stack* och *Öppna trådar*, och stryk "valfri spegling" ur *Fungerar*.

**1.5 STATUS.md är stillastående sedan 2026-07-07 och motsäger koden.**
`STATUS.md` säger att "Tre isolerade strömmar [A, B, C är] redo att starta". Den kallar "rörelsebaserad svingdetektering" den implementerade men overifierade metoden, och pose för en "Horisont (ej schemalagt)"-fallback.
I koden är pose-envelopen den primära frame-selektorn (`frameExtractor.ts` → `selectViaPose`), pixel-diff är fallback, och Ström D, UI, W samt E-2 och S-48 är klara.
*Förslag:* skriv om *Nuvarande fokus* och *Horisont* efter BACKLOG och handoffen, och flytta pose från horisont till gjort.

**1.6 ROADMAP:s E-1/M3-underlag stämmer inte med koden.**
`docs/ROADMAP.md` M3 och prompt 2 säger att frames skickas "upp till 1080×1920 (10 st)". Samma premiss om 10 frames står i `docs/pose-detection.md:172`.
Koden har `ANALYSIS_FRAME_COUNT = 32` (`frameExtractor.ts:68`). Sessionsvägen beskärs redan till långsida ≤ 900 px (E-2, `poseFrameGrab`).
Bara klipp-vägen har kvar `canvas.width = Math.min(video.videoWidth, 1280)` (`frameExtractor.ts:133`). Kostnadsbasen för E-1:s ≥ 40 %-mål är alltså inaktuell.
*Förslag:* räkna om M3 och E-1:s mål enbart för klipp-vägen, med 32 frames.

**1.7 BACKLOG W-1 listar `ALLOWED_ORIGINS` som kvar för Erik, men det är gjort.**
`worker/wrangler.toml:25` innehåller redan prod-origin (`619e586`).
Om D1-migrationen `0002_create_api_usage` och Worker-deployen för S-48 (4096-taket) är körda går inte att avgöra från repot. Handoffens *Öppna trådar* säger att deployen fortfarande väntar.
*Förslag:* stryk origin-punkten i W-1:s "Kvar"-rad, och bekräfta deploy- och migrationsläget manuellt.

**1.8 ADR-003 säger "ingenting kvar", men BACKLOG har D-5 som `[~]`.**
`docs/decisions/ADR-003-draft.md` har status "Hela ADR:n är byggd … Ingenting kvar som ren utkastdel" men heter fortfarande `-draft` och "(UTKAST)".
BACKLOG D-5 står som `[~]` med "Mål (kvar): fälttrimning av takt-trösklarna". Det går att läsa ihop (koden klar, fältet kvar), men ADR-filen ser fortfarande ut som ett utkast.
*Förslag:* döp om ADR-003 till en slutlig version, eller lägg in en rad om fältverifiering som sista kvarvarande steg.

## 2. Uppgifter markerade klara vars acceptanskriterier inte går att verifiera

**2.1 D-2 är `[x]`, men texten säger "Delvis" och delar av acceptansen saknar kod.**
`docs/BACKLOG.md` D-2 är avbockad, men brödtexten börjar med "**Delvis (Pass 2, del b klar)**".
Acceptansen kräver att "posePhases ger fyra timestamps" och "enhetstest på platå-/vändpunktslogik", men `posePhases.ts` finns inte (se 1.2).
Självhostingen (a) går att verifiera: `poseDetector.ts` har `WASM_PATH = '/wasm'`.
*Förslag:* skriv om D-2-texten till "klar, fasdetektionen ersatt av envelope (ADR-002)" och peka på `poseEnvelope*.test.ts`. Alternativt markera `[~]`.

**2.2 D-3 är `[x]`, men dokumentkravet om beslutsfork 1 är inte uppfyllt.**
D-3 kräver: "Utfallet skrivs in i ROADMAP (beslutsfork 1) + `docs/oppna-fragor.md` (stänger F1-komplexet)" samt en resultattabell i `pose-detection.md`.
`docs/ROADMAP.md` har inte ändrats sedan 2026-08-02 och fork 1 står oavgjord. `docs/oppna-fragor.md` har kvar F1 "Håller den rörelsebaserade detekteringen?" med status **ÖPPEN**, trots att pixel-diff nu bara är fallback.
D-3 erkänner själv att 20-klippsmetriken inte kördes.
*Förslag:* skriv in D-3-utfallet i ROADMAP fork 1, stäng eller omformulera F1 i `oppna-fragor.md` och lägg resultattabellen i `pose-detection.md`.

**2.3 UI-1, UI-2, E-2 och W-1 är `[x]` med acceptans som kräver iPhone eller deploy, och det finns inga spår av verifiering i repot.**
UI-1 och UI-2 säger "Ej sedd på en iPhone" (safe-area, tumträff). E-2 säger "Ej fältverifierad" (`cropAreaPct`/`cropAspect`).
W-1:s acceptans kräver "appen oförändrad … i prod med `cache_read_input_tokens` > 0", vilket förutsätter en deploy som inte går att belägga.
Ingen av dem har någon efterföljande rad om att verifieringen gjorts, och inga commits har kommit sedan 2026-10-23.
*Förslag:* lägg till en uttrycklig "fältverifiering kvar"-markör, t.ex. `[x]*` eller en rad under *Öppna trådar*, eller markera `[~]` tills enhetsdata finns.

## 3. Milstolpar med passerat måldatum utan statusändring

`docs/PLAN.md` innehåller inga milstolpar med måldatum, bara två TBD-rutiner. Kategorin är därför tom för PLAN.md.
Två daterade beslutsforkar i `docs/ROADMAP.md` hör dock till samma kategori:

**3.1 Fork 1, "D-3 fältkörd senast 2026-07-31", har passerat utan att ROADMAP uppdaterats.**
ROADMAP säger att trim-slidern (F-1) ska byggas om D-3 inte är fältkörd till 2026-07-31. D-3 gjordes 2026-08-05 utan 20-klippsmetriken.
ROADMAP säger själv: "Uppdatera denna fil när en beslutsfork avgörs", men filen är orörd.
*Förslag:* skriv in datum och utfall under fork 1: cutover på checkpoint 2, och fält-instrumentering i stället för 20 klipp.

**3.2 Fork 2, "G1-scopefrys senast 2026-08-15", har passerat utan statusändring.**
Efter datumet har ny G1-funktionalitet landat: UI-1/UI-2 (2026-08-10/11), bildrutebudget 32 + fasklustring, impact-grind, remote logging (`b3e217f`) och S-48. Under samma tid står M5/B-1 (`[ ]`) orört och Supabase är avstängt.
Frysen har alltså varken genomförts eller formellt skjutits upp. `BACKLOG.md`-huvudet anger fortfarande ordningen "A-3 → A-5/C-2 → E-1 → D-2/D-3 → B → G2".
*Förslag:* avgör fork 2 explicit i ROADMAP, antingen frys från ett nytt datum eller ett beslut om att G1-arbetet fortsätter med motivering, och uppdatera prioritetsraden i BACKLOG.

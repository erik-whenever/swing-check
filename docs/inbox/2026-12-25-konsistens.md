# Konsistenskontroll 2026-12-25

Granskat: `main` @ `c9da692` (2026-10-23), med stickprov mot `stream-native` @ `bb6a7a7` (2026-10-27). Ingen av dem
har ändrats sedan förra rapporten (PR #86). Fynden är kontrollerade på nytt och är i stort sett desamma. Nytt är 1.4.

Test på `main`: vitest 206/206, `tsc -b` utan fel, eslint 28 problem (20 fel, 8 varningar). Kördes i en separat klon
efter `npm install`, eftersom `npm ci` misslyckas (1.3). Testerna på `stream-native` kördes inte.
De tio `OSÄKER`-markeringarna på `main` gav inga egna fynd.

**[main]** = löst på `stream-native`. **[båda]** = kvar på båda. Omärkta fynd är bara kontrollerade på `main`.

## 1. Dokument som påstår något koden motsäger

**1.1 [main] `docs/BACKLOG.md` på `main` är inte längre "enda källa till sanning".** `stream-native` ligger 170 commits
före `main` och 0 efter, och dess `CLAUDE.md` anger den som aktiv arbetsbranch. Routinen checkar ut `main` och granskar
därför ett läge från 23 oktober. *Förslag:* peka routinen mot `stream-native`, eller merga den till `main`.

**1.2 [main] Workerns dagliga anropstak är avstängt.** BACKLOG W-1 och handoffens *Säkerhetsmodell* punkt 4 beskriver
taket som aktivt. `worker/wrangler.toml` har `binding = "swingcheck-logs"`, men `worker/worker.ts` läser `env.DB`.
`countCall` hoppar då över taket med en varning, och `/api/log` sparar inget i D1. Testerna missar det eftersom de själva
skickar in `DB`. BACKLOG på `stream-native` anger att rättningen deployades 2026-10-25. En deploy från `main` skulle
återinföra felet och ta bort appens origin `swingcheck://se.swingcheck.app`, så att appen får 403.
*Förslag:* deploya inte Workern från `main` innan `stream-native` är mergad.

**1.3 `npm ci` misslyckas på `main`.** `package.json:20` kräver `@fontsource/outfit`, som saknas i `package-lock.json`.
BACKLOG UI-1 beskriver bygget som verifierat, men det gäller inte en ren installation.
*Förslag:* committa en uppdaterad lockfil.

**1.4 Koden hänvisar till en BACKLOG-uppgift som inte finns (nytt).** `worker/worker.ts:7`, `src/lib/logger.ts:208` och
`src/lib/logger.test.ts:1` hänvisar till "BACKLOG F-0" eller "Ström F" för fjärrloggningen. `docs/BACKLOG.md` på `main`
har ingen sådan ström, och "F-0" finns inte heller i BACKLOG på `stream-native`. Handoffen på `main` nämner inte
`VITE_REMOTE_LOG` eller endpointen `/log`.
*Förslag:* dokumentera fjärrloggningen i handoffen och rätta hänvisningarna.

**1.5 Handoffens uppgifter om Workern är inaktuella.** Miljövariabeltabellen anger `MAX_TOKENS` default 2000, men
`worker/worker.ts:23` har 4096. *Säkerhetsmodell* punkt 3 säger att quick mode skickar 600, men `maxTokensFor`
(`src/lib/api.ts`) ger `200+120·n`. BACKLOG W-1 listar `ALLOWED_ORIGINS` som kvar att sätta, men den är satt i
`worker/wrangler.toml`. *Förslag:* rätta de tre uppgifterna.

**1.6 Supabase-speglingen står under *Fungerar* i handoffen.** `SUPABASE_DISABLED = true` (`src/lib/supabase.ts:22`)
stänger av klienten oavsett miljövariabler. BACKLOG B-1 beskriver det rätt.
*Förslag:* flytta raden till *Öppna trådar*.

**1.7 [main] `STATUS.md` beskriver läget 2026-07-07.** Den säger att ström A, B och C är "redo att starta" och att pose är
en framtida fallback. A-1, A-2 och C-1 är klara, och pose är primär väg i `src/lib/frameExtractor.ts`.
*Förslag:* ta bort filen, som på `stream-native`.

**1.8 Källnoten och M3 i `docs/ROADMAP.md` är inaktuella.** Källnoten **[båda]** säger att
`ARCHITECTURE_REVIEW_2026-07.md` saknas, men den finns i `docs/reviews/`. M3 räknar på 10 bildrutor, men
`ANALYSIS_FRAME_COUNT` är 32 (`src/lib/frameExtractor.ts:68`). *Förslag:* ta bort källnoten och räkna om M3.

**1.9 [båda] F1 i `docs/oppna-fragor.md` är fortfarande öppen.** Den anger pose som nästa steg om rörelsedetekteringen
inte håller. Enligt ADR-002 är pose primär väg sedan 2026-08-05. *Förslag:* stäng F1 med hänvisning till ADR-002.

**1.10 [båda] ADR-003 kallas utkast men är byggd.** Filnamnet `ADR-003-draft.md` och rubriken säger utkast, medan
statusraden säger "Hela ADR:n är byggd". *Förslag:* byt namn och rubrik, och uppdatera länkarna.

## 2. Klara uppgifter vars acceptanskriterier inte går att verifiera

**2.1 D-3.** Kravet var minst 80 % av 20 klipp inom ±150 ms. Bytet gjordes efter 3 klipp, och loggning av `path` i fält
skulle ersätta mätningen. BACKLOG och handoffen redovisar inga sådana siffror, och utfallet är inte infört i ROADMAP.
*Förslag:* för in andelen fallback, eller skriv att kravet är struket.

**2.2 W-1.** Kraven på 429 över dagstaket och `cache_read_input_tokens` > 0 i prod går inte att bekräfta. Taket fungerar
inte med konfigurationen på `main` (1.2), och W-1 har cache-kontrollen i prod kvar som en punkt för Erik.
*Förslag:* markera W-1 `[~]` tills båda är bekräftade.

**2.3 A-1 och A-2.** Kriterierna om iOS standalone, trigger under 300 ms och 60 s tystnad kräver enhet. Handoffen säger
"Ej enhets-/fältverifierad", och A-5, som ska mäta det, är inte gjord.
*Förslag:* skriv "väntar på A-5" vid båda uppgifterna.

## 3. Milstolpar med passerat måldatum

**3.1 [båda] `docs/PLAN.md` har inga milstolpar eller datum**, så inget kan ha passerat. Båda routines står kvar som
"TBD", trots att den här körs. *Förslag:* fyll i beskrivningen.

**3.2 [båda] Två datum i `docs/ROADMAP.md` har passerat utan infört utfall.** Beslutsfork 1 (2026-07-31) föreskrev en
trim-slider om D-3 inte var fältkörd i tid. Cutovern gjordes 2026-08-05 och ingen trim-slider byggdes. Beslutsfork 2
(2026-08-15) skulle frysa G1, men inget säger om frysen gäller. *Förslag:* för in båda utfallen med datum.

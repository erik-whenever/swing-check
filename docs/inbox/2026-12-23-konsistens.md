# Konsistenskontroll 2026-12-23

Granskat: `main` @ `c9da692` (2026-10-23), jämförd med `stream-native` @ `bb6a7a7` (2026-10-27).
Inget har ändrats i kod eller kanoniska dokument.

- `main`: vitest 206/206 (17 filer), `tsc -b` rent, eslint 28 problem (20 fel, 8 varningar). Kördes efter
  `npm install`, eftersom `npm ci` misslyckas (1.3).
- `stream-native`: `npm ci`, `tsc -b` och eslint rena, CI grön på `bb6a7a7`. Lokalt gav vitest 645 gröna tester, men
  12 testfiler i `apps/mobile` laddade inte eftersom appens egna beroenden inte var installerade.

Märkning: **[main]** = redan åtgärdat på `stream-native`, **[båda]** = kvarstår på båda brancherna.

## 1. Dokument som påstår något koden motsäger

**1.1 [main] `main` beskriver inte längre projektet.** `docs/BACKLOG.md` på `main` kallar sig "enda källa till sanning",
men `stream-native` ligger 170 commits före och 0 efter. Där finns `apps/mobile`, `packages/core`, en omskriven BACKLOG
och en ny handoff, och `STATUS.md` är borttagen. `CLAUDE.md` på `stream-native` anger den som aktiv arbetsbranch, och
PR #23–#57 mergades dit. Routinen checkar ut `main` och har därför granskat ett fruset läge sedan 23 oktober.
*Förslag:* peka routinen mot `stream-native`, eller merga den till `main`.

**1.2 [main] D1-bindningen har fel namn, så W-1:s dagliga tak är avstängt.** `worker/wrangler.toml` har
`binding = "swingcheck-logs"`, men `worker/worker.ts:241` och `:297` läser `env.DB`. Då hoppas `DAILY_CALL_CAP` över
med bara en varning, och `/api/log` sparar inget. BACKLOG W-1 och handoffens *Säkerhetsmodell* punkt 4 beskriver båda
taket som aktivt. Felet kom in med `619e586`. Testerna missar det eftersom de själva skickar in `DB`. Rättat på
`stream-native` i `a4c8239`, och enligt BACKLOG W-2 där deployat 2026-10-25. **Risk:** en deploy av Workern från `main`
stänger av taken igen och tar bort appens origin `swingcheck://se.swingcheck.app`, så att appen får 403.
*Förslag:* deploya inte Workern från `main` förrän `stream-native` är mergad, eller för över rättningen.

**1.3 [main] `npm ci` misslyckas.** `package.json` kräver `@fontsource/outfit`, som saknas i `package-lock.json`.
BACKLOG UI-1 beskriver bygget som verifierat, vilket inte gäller en ren installation.
*Förslag:* committa en uppdaterad lockfil, eller merga `stream-native`.

**1.4 [main] Handoffen har inaktuella uppgifter om Workern.** Miljövariabeltabellen anger `MAX_TOKENS` default 2000,
men `worker/worker.ts:23` har 4096. *Säkerhetsmodell* punkt 3 säger att quick mode skickar 600, men `maxTokensFor` i
`src/lib/api.ts` skalar med antalet regler. `VITE_REMOTE_LOG` och endpointen `/log` (`b3e217f`) nämns inte alls.
BACKLOG W-1 listar `ALLOWED_ORIGINS` som kvar att sätta, men den är satt.
*Förslag:* rätta om `main` ska leva vidare, annars löses det av en merge.

**1.5 [main] Supabase-speglingen beskrivs som fungerande.** Handoffen har den under *Fungerar*, men
`SUPABASE_DISABLED = true` (`src/lib/supabase.ts:22`) gör klienten alltid `null`. BACKLOG B-1 har rätt.
*Förslag:* flytta raden till *Öppna trådar*.

**1.6 [main] `STATUS.md` är inaktuell sedan 2026-07-07.** Den säger att ström A, B och C är "redo att starta" och att
pose är en framtida fallback. A-1, A-2 och C-1 är klara, och pose är primär väg i `src/lib/frameExtractor.ts`.
*Förslag:* ta bort filen, som på `stream-native`.

**1.7 [båda] ROADMAP beskriver ett äldre läge.** M3 räknar på 10 bildrutor, men webben använder 32
(`ANALYSIS_FRAME_COUNT`). Källnoten säger att `ARCHITECTURE_REVIEW_2026-07.md` saknas, men den finns i `docs/reviews/`.
Handoffen på `stream-native` kallar själv ROADMAP inaktuell för ström N.
*Förslag:* skriv om ROADMAP efter iOS-betan, eller arkivera den.

**1.8 [båda] F1 i `docs/oppna-fragor.md` är fortfarande öppen.** Den frågar om rörelsedetekteringen håller och anger
pose som nästa steg, men pose är primär väg sedan 2026-08-05 (ADR-002).
*Förslag:* stäng F1 med hänvisning till ADR-002.

**1.9 [båda] ADR-003 kallas utkast fast den är byggd.** Filnamnet (`ADR-003-draft.md`) och rubriken säger utkast, medan
statusraden säger "Hela ADR:n är byggd". *Förslag:* byt namn och rubrik, och uppdatera länkarna.

**1.10 [`stream-native`] Handoffen motsäger sig själv och BACKLOG.** N-3.7 står både som `[📱]` och `[~]`. N-3.6 står
som `[~]` med uppladdningspipelinen kvar, men raden under säger att uppladdningen fungerar, och BACKLOG har `[📱]`.
*Förslag:* sätt båda till `[📱]` och stryk den gamla "Kvar"-texten.

## 2. Klara uppgifter vars acceptanskriterier inte går att verifiera

**2.1 D-3 (`docs/BACKLOG.md` på `main`).** Kravet var minst 80 % av 20 klipp inom ±150 ms. Cutovern gjordes på 3 klipp,
och fältloggning av `path` skulle ersätta mätningen. Inga sådana siffror finns i repot, och utfallet är inte infört i
ROADMAP eller `oppna-fragor.md`. *Förslag:* för in fallback-andelen, eller skriv att kravet är struket.

**2.2 W-1.** Kravet på `cache_read_input_tokens` > 0 i prod har ingen dokumenterad mätning. På `stream-native` är
cache-mätningen fortfarande öppen under N-3.5. Det dagliga taket fungerade inte heller när W-1 bockades av (1.2).
*Förslag:* notera mätvärdet när N-3.5:s mätning är gjord.

**2.3 A-1 och A-2.** Kriterierna om iOS standalone, trigger under 300 ms och 60 s tystnad kräver enhet. Handoffen säger
"ej enhets-/fältverifierad", och A-5 som ska mäta det är inte gjord. *Förslag:* notera "väntar på A-5" vid uppgifterna.

## 3. Milstolpar med passerat måldatum

`docs/PLAN.md` har inga milstolpar eller datum på någon av brancherna, så inget kan ha passerat. Däremot står båda
routines kvar som "TBD", trots att denna körs. *Förslag:* fyll i beskrivningen.

Närliggande, från ROADMAP **[båda]**:
- **Beslutsfork 1 (2026-07-31)** har inget infört utfall, fast pose valdes och ingen trim-slider byggdes.
- **Beslutsfork 2 (2026-08-15, frys av G1 till förmån för M5/M6)** har ingen status. I praktiken har arbetet gått till
  iOS-betan, och `stream-native` har parkerat ström B och G2.

*Förslag:* för in båda utfallen med datum.

# Konsistenskontroll 2026-12-21

Nattlig routine. Jämförde BACKLOG, PLAN, ROADMAP, STATUS, handoff och `docs/decisions/` mot `main`
@ `c9da692` (senaste commit 2026-10-23, S-48). Utgångsläge: `npx vitest run` **206/206 gröna**
(17 filer), `tsc -b` rent, `eslint .` 28 problem (20 fel, 8 varningar), samma siffra som UI-2:s baslinje.
`eslint worker/` rent. Bara avvikelser listas nedan. Föreslagna ändringar är **inte** gjorda.

## 1. Dokument som påstår något som koden motsäger

**1.1 `npm ci` misslyckas: lockfilen saknar `@fontsource/outfit`.** `package.json:20` deklarerar
`"@fontsource/outfit": "^5.3.0"` och `src/index.css:5-9` importerar den, men `package-lock.json`
nämner den inte. `npm ci` avbryter med `Missing: @fontsource/outfit@5.3.1 from lock file`. BACKLOG UI-1
(`docs/BACKLOG.md:37`) och handoff → *Fungerar* (Club Cream) beskriver Outfit som "självhostat +
precachat" och bygget som verifierat. Det stämmer bara efter en vanlig `npm install`, som skriver om
lockfilen. En ren installation (CI, Vercel med `npm ci`, en ny worktree) går sönder.
*Förslag:* kör `npm install` och committa den uppdaterade `package-lock.json`.

**1.2 Handoffens env-tabell anger fel default för `MAX_TOKENS`.** `docs/swingcheck-handoff.md`
(tabellen *Miljövariabler*) säger "`MAX_TOKENS` … Default 2000". Koden har
`DEFAULT_MAX_TOKENS = 4096` (`worker/worker.ts:23`, höjd i S-48). Avsnittet *Säkerhetsmodell* punkt 3
säger att quick mode skickar 600. Sedan S-48 skickar `api.ts` `maxTokensFor()` = `200+120·n`
(`src/lib/api.ts:34`), alltså ingen fast 600. *Förslag:* ändra defaulten till 4096 och skriv om
600-exemplet till `maxTokensFor`.

**1.3 Remote-loggning och `/log`-endpointen är odokumenterade.** Commit `b3e217f` (2026-08-11, mergad i
PR #21) lade till `VITE_REMOTE_LOG` (`src/lib/logger.ts:214`). Den batch-postar loggar på alla nivåer
till en ny Worker-endpoint (`worker/worker.ts:5`, plus att `/log` släpps genom origin-allowlisten).
Koden kallar det stöd för ett "native build" (`capacitor://localhost`, `logger.ts:220`). Inget av detta
finns i BACKLOG (ingen uppgift) eller i handoffens env-tabell eller komponentstruktur. Handoffen
beskriver fortfarande Workern som "proxy mot Anthropic + `/api/log` → D1". Det bryter också mot
CLAUDE.md:s regel att funktionalitet inte får gömmas: en native-byggvariant nämns inte någonstans i
planeringsdokumenten. *Förslag:* lägg till `VITE_REMOTE_LOG` och `/log` i handoffen (env-tabellen och
*Säkerhetsmodell*), och lägg en BACKLOG-post (avbockad) för remote-loggningen. Om ett native/Capacitor-spår
är påbörjat ska det in i ROADMAP/BACKLOG.

**1.4 BACKLOG W-1 säger att `ALLOWED_ORIGINS` återstår, men den är satt.** I `docs/BACKLOG.md` W-1 står
"*Kvar för Erik … sätt `ALLOWED_ORIGINS` till prod-origin i `worker/wrangler.toml`*". Commit `619e586`
satte den (`worker/wrangler.toml:25`, `https://swing-check-henna.vercel.app/` + localhost). *Förslag:*
stryk den punkten ur "Kvar". D1-migrationen och kontrollen av `cache_read_input_tokens` efter deploy
kan inte verifieras härifrån och står kvar.

**1.5 STATUS.md är fryst sedan 2026-07-07 och motsäger nuläget.** `STATUS.md` → *Nuvarande fokus*
säger "Tre isolerade strömmar redo att starta (A, B, C)". *Horisont* listar "Pose-estimering som
fallback … (ej schemalagt)". I verkligheten är A-1/A-2, C-1, D-1…D-4, E-2, UI-1/UI-2, W-1 och S-48 klara.
Pose/envelope är **produktionens primära** frame-selektor (D-3, ADR-002), och pixel-diff är fallbacken.
Filen har inte rörts sedan `2565080` (2026-08-02). *Förslag:* skriv om *Nuvarande fokus* (D-5 kvar för
fältverifiering, A-3, B-1 blockerad av `SUPABASE_DISABLED`) och stryk pose ur *Horisont*.

**1.6 Handoffen kallar D-5 pass 3 "pågående", BACKLOG kallar det "KLAR".** I
`docs/swingcheck-handoff.md` → *D-5* står "**Pass 3 — pågående** (kod committad `cbade28`, ej
fältverifierad)". `docs/BACKLOG.md` D-5 står som "Pass 3 KLAR (2026-08-08)", och pass 4, impact-grinden
och budget 32 har landat ovanpå. Båda är överens om att fältverifieringen saknas, så skillnaden ligger
bara i etiketten. *Förslag:* "Pass 3 klar (kod), ej fältverifierad", samma formulering som pass 4.

**1.7 Handoffen beskriver Supabase-speglingen som fungerande, men den är avstängd i koden.** Handoffen
listar under *Fungerar* "Historik i IndexedDB + valfri Supabase-spegling av metadata". *Öppna trådar*
säger att RLS "nekas och faller tyst tillbaka". Koden har `SUPABASE_DISABLED = true`
(`src/lib/supabase.ts:22`), så klienten är alltid `null` och ingen spegling sker oavsett env. BACKLOG
(B-1, ⚠️-rutan) säger detta rätt, men handoffen gör det inte. *Förslag:* flytta Supabase-raden från
*Fungerar* till *Öppna trådar* med "avstängd via `SUPABASE_DISABLED` sedan 2026-08-09".

**1.8 ROADMAP:s kostnadsunderlag och källnot är inaktuella.** `docs/ROADMAP.md` M3 säger att frames
skickas "i upp till 1080×1920 (10 st)". Koden har `ANALYSIS_FRAME_COUNT = 32`
(`src/lib/frameExtractor.ts:68`), och sessionsvägen beskärs till långsida ≤ 900 (E-2). Klippvägen har
fortfarande bara bredd-cap 1280 (`frameExtractor.ts:133`), så E-1 är fortfarande relevant men med en
annan baslinje. Källnoten överst säger att `docs/reviews/ARCHITECTURE_REVIEW_2026-07.md` "finns inte i
repot", men filen finns (W-1 länkar dit). *Förslag (ROADMAP redigeras inte av routinen):* Erik
uppdaterar M3:s baslinje och tar bort eller reconcilar källnoten.

## 2. Klara uppgifter vars acceptanskriterier inte går att verifiera

**2.1 D-3 är avbockad utan sin formella acceptansmetrik.** `docs/BACKLOG.md` D-3 `[x]`: acceptansen
var ≥ 80 % av 20 klipp inom ±150 ms. Den byttes mot checkpoint 2 (3 klipp) + fält-instrumentering
(`path`-loggen), och det står ärligt under "Avvikelse". Ingen fältdata om pose- kontra motion-fallback-frekvens
är dock återrapporterad i något dokument. Därför har varken den ursprungliga metriken eller ersättningen
verifierats. Det föreskrivna utfallet ("skrivs in i ROADMAP beslutsfork 1 + `docs/oppna-fragor.md`") är
inte införd i ROADMAP. *Förslag:* läs `Frame selection {path}`-andelen ur D1-loggen och för in utfallet
i ROADMAP beslutsfork 1. Alternativt: markera D-3 `[~]` tills fältsiffran finns.

**2.2 UI-1, UI-2, W-1, E-2 och S-48 är `[x]` med "ej fältverifierad"/"kräver deploy" som kvarstående
villkor.** Acceptansen för W-1 inkluderar "appen oförändrad … i prod med `cache_read_input_tokens` > 0".
S-48 kräver `wrangler deploy` för att taket 4096 ska gälla. E-2 och UI-1/UI-2 är uttryckligen "ej sedda
på iPhone". Inget av detta går att verifiera från repot, och ingen senare commit eller dokumentrad
bekräftar det. Senaste commit är 2026-10-23, ingen aktivitet på ~2 månader. *Förslag:* inför en
gemensam lista "väntar på fält/deploy" i handoffen, med datum, så att `[x]` inte läses som verifierat i
prod. Alternativt: `[~]` för W-1 och S-48 tills deployen är bekräftad.

## 3. Milstolpar med passerat måldatum utan statusändring

**3.1 `docs/PLAN.md` innehåller inga milstolpar eller måldatum.** Därför kan ingen milstolpe ha
passerat sitt datum. Filen beskriver i stället två routines som "TBD", trots att minst denna routine
("nattlig konsistenskontroll, varannan dag 03:00") körs. *Förslag (PLAN redigeras inte av routinen):*
Erik fyller i routine-beskrivningarna. Om PLAN.md är tänkt att bära milstolpar behöver de läggas in där,
annars bör routinens kategori 3 riktas mot ROADMAP.

**3.2 ROADMAP:s två daterade beslutsforkar har passerat utan att uppdateras.** (Det här ligger i
ROADMAP, inte PLAN, men det är den enda filen med måldatum.)
- *Beslutsfork 1:* "om D-3 inte är fältkörd senast **2026-07-31** → trim-slider". Datumet har passerat.
  D-3 gjordes 2026-08-05 på 3 klipp, och forken avgjordes i praktiken (ingen trim-slider, pose blev
  primär). ROADMAP har ändå inte rörts sedan 2026-08-02, trots regeln "Uppdatera denna fil när en
  beslutsfork avgörs".
- *Beslutsfork 2:* "G1-scopefrys … senast **2026-08-15**". Datumet passerades för fyra månader sedan.
  Inget dokument säger om frysen gäller. Efter datumet har G1-funktionalitet fortsatt landa (S-48
  2026-10-23), och A-3/A-5 står öppna. M5/M6 (Ström B) har inte påbörjats.

*Förslag:* Erik för in utfallet av fork 1 (datum + "pose primär, trim-slider ej byggd") och ett
uttryckligt beslut om fork 2 (frys aktiv / flyttad / struken) i ROADMAP.

Gjeldende status (lastes inn automatisk):
@NOTES.md

# Byguider — arbeidsregler for Claude

Pål og Vibekes byguider (London, Nice, Oslo, New York, Tokyo, Bangkok; Berlin, Mexico City, Kairo og Luxor skjult) på kart. Live på https://stam.pe/byguider/.
Løpende status, neste steg, åpne spørsmål og beslutningslogg: NOTES.md (oppdateres ved slutten av hver økt).
Les HANDOVER.md før større endringer — den har datamodell, design og teknikk.
Foreslår du steder selv (ny by eller påfyll uten Påls tips): les SMAK.md, smaksprofilen per kategori,
i stedet for å analysere de andre byene. Hold den oppdatert når Pål setter ★ eller sier hva han liker.
Hold HANDOVER.md oppdatert når noe vesentlig endres i teknikk eller design (f.eks. punkt 10.5).
Spar kontekst: NOTES.md holdes under ca. 10 KB (den lastes i hver økt); eldre status og beslutningslogg ligger i ARKIV.md.
Store filer (app.js ~100 KB, data/london.md ~90 KB, data/*-geometri.geojson): finn stedet med grep og les utsnitt
(offset/limit), aldri hele filen. GeoJSON leses og endres med python3/jq, ikke Read.

## Språk
- Svar Pål på norsk, direkte og konsist. Ikke forklar grunnleggende git- eller webbegreper.
- Commit-meldinger, PR-titler og -beskrivelser på norsk. Commit-stil: «Område: hva som er endret»
  (f.eks. «Mobil: valg i lista hopper opp til kartet med infoboksen åpen»).
- Kode: norske navn på variabler og funksjoner, som i resten av app.js.

## Arbeidsflyt
- Endringer som ikke trenger forhåndsvisning — data (data/*.md, data/*-geometri.geojson, byer.json)
  og dokumentasjon (CLAUDE.md, HANDOVER.md) — pushes rett til main, uten gren og PR.
- Kodeendringer (app.js, style.css, index.html, stubber, .claude/) på egen gren.
  Lokal økt: Pål ser endringene på localhost, ikke i forhåndsvisningen — grenen pushes først når den skal flettes.
  Unntak: skal Pål teste på telefonen (berøring, liggende, iPhone), push grenen og gi ham forhåndsvisningen.
  Skyøkt: push grenen; forhåndsvisningen er https://stam.pe/byguider/forhandsvisning/<gren>/london/
  (klar 1–2 min etter push, bygges av .github/workflows/pages.yml).
- Publiseringen er felles for stam.pe, byguider og reiseplanlegging: `.github/workflows/pages.yml` kaller `publiser.yml` i
  paalstampe.github.io (endres der, gjelder alle tre). Den hopper over uendret innhold (`publisert.txt`), rydder Pages-publiseringer
  som henger og prøver tre ganger. Filer som ikke skal på nettsiden (dokumentasjon, .claude/), merkes `export-ignore` i `.gitattributes`.
- Etter push av en gren: vent på publiseringen før skjermbilder av forhåndsvisningen, i bakgrunnen med
  `.claude/vent-publisering.sh` (venter på alle kjøringene for HEAD og ser bort fra dem som ble avbrutt; gjelder også etter fletting til main)
- Sjekk designet selv: .claude/skjermbilde.sh <url> <fil.png> 390 844 (mobil) og 1300 900 (desktop);
  legg til «hel» for hele siden og «mork» for mørk modus. Tillatt: https://stam.pe/... og http://localhost:<port>/... (eller 127.0.0.1)
  (kjør .claude/server.sh i bakgrunnen først — gir rask sjekk før push). Virker i skyen og på Macen;
  på Macen kreves Node og Playwright (installasjon øverst i skriptet).
- Layout, kartutsnitt og zoom på mobil (stående og liggende): sjekk i nettleserpanelet med resize_window
  (390×844 og 844×390) eller med Playwright. Det er raskere og holder for det meste.
- Posisjon («Nær meg», posisjonsknappen) testes i nettleserpanelet med falsk posisjon: last siden på nytt, og kjør så
  `Object.defineProperty(navigator, 'geolocation', { value: { watchPosition: ok => (setTimeout(() => ok({ coords: { latitude, longitude } }), 50), 1), getCurrentPosition: ok => ok({ coords: { latitude, longitude } }), clearWatch() {} } })`
  før du trykker. Går bare én gang per lasting; ikke vent på ekte getCurrentPosition (panelet svarer ikke). Fjern `byguider-posisjon` fra localStorage etterpå.
  Posisjonsknappen er da alt deaktivert (MapLibre sjekket støtten før den falske posisjonen kom): kjør
  `b = document.querySelector('.maplibregl-ctrl-geolocate'); b.disabled = false; b.click()`. Skal posisjonen oppdateres
  (følgemodus), la watchPosition kalle `ok` med setInterval og ta med `accuracy` i coords.
- iOS-simulatoren (Xcode er installert på Macen) brukes bare når det trengs, dvs. for ting bare ekte iOS Safari viser:
  notch/Dynamic Island, safe area, Safaris verktøylinje, selve rotasjonen, tekstforstørrelse og «Legg til på Hjem-skjerm».
  Åpne URL i Safari via simulatorverktøyet. Ikke i skyøkter.
- Safari på Mac: `.claude/skjermbilde.sh … webkit` bruker Playwrights WebKit, nærmeste sjekk. Den gjenskaper ikke alt med
  service worker og lager, så ved feil som bare én Safari viser: be om «Slett» på byguide-forsiden og konsollen først.
  Starter du simulatoren selv: `xcrun simctl boot` utenfor sandkassen; ser ikke simulatorverktøyet enheten, bruk `xcrun simctl openurl` og `xcrun simctl io <id> screenshot`.
- UI-endringer: kjør `.claude/axe.sh <url> [bredde høyde]` før fletting (axe-core via Playwright, lys og mørk modus;
  f.eks. http://localhost:8000/ i 1300 900 og 390 844). Rett brudd; kontrast som krever nye farger tas med Pål.
- Android/Windows: `.claude/plattformtest.sh <url> kort=.oppslag 'apent=!!document.querySelector(".maplibregl-popup.pop")' kart=.maplibregl-canvas`
  simulerer Android-telefoner og -nettbrett, Windows (faste rullefelt, musehjul) og PC med berøringsskjerm (Chromium). Kjør ved endringer
  i layout, kartbevegelse eller infoboks. Ekte enheter og Firefox dekkes ikke.
- Før fletting av kodeendringer: kjør /code-review (standardnivå) og /simplify på grenen selv, uten at Pål ber om det.
  Er endringen liten (under rundt 100 linjer), gjør du begge gjennomgangene selv i økta, uten underagenter.
  Rett funnene som holder, nevn kort i PR-beskrivelsen hva som ble funnet og rettet. Gjelder ikke rene data- og tekstendringer.
- Fletting: Kan du selv verifisere at alt er i orden (skjermbilder mobil + desktop, ingen JS-feil),
  åpne PR og flett uten å spørre. Er det noe Pål bør se på (designvalg, smak, usikkerhet), vis ham det
  (lokalt: localhost; sky: push grenen og oppgi forhåndsvisningen) og vent — flett når han sier ok.
- Lokalt: start serveren (preview_start i desktop-appen via .claude/launch.json, ellers .claude/server.sh i bakgrunnen og
  open http://localhost:8000/<by>/; stopp med pkill -f .claude/server.sh når Pål er ferdig).
  Portene er 8000 byguider, 8001 reiseplanlegging, 8002 stam.pe. I skyøkter: bruk forhåndsvisningen.
- Hooks (.claude/settings.json): oppstart.sh sjekker grenen mot origin og felles filer mot claude-oppsett — følg det den sier.
  valider.sh sjekker JSON/GeoJSON/YAML/Python etter endringer; sky-push.sh krever push i skyøkter. Hookene og /avslutt er kopier:
  endre originalen i claude-oppsett og kjør synk-repoer.sh der.
- Kode- og designoppgaver i en skyøkt: si fra tidlig at de egner seg bedre lokalt (fortsett hvis Pål vil).
- GitHub sletter grenen ved fletting; slett den selv bare hvis den ligger igjen (git ls-remote --heads origin).
- Én endring per gren. Små, selvstendige commits.

## Teknikk (kort — detaljer i HANDOVER.md)
- Løsninger som deles med reisekartet (kartbevegelse, søk, infoboks, språk, offline m.m.) skal være like:
  se «Felles med byguidene» i reiseplanleggingens HANDOVER.md, og endre begge.
- Ingen byggesteg, ingen rammeverk, ingen npm. Statiske filer: index.html, app.js, style.css, byer.json.
- MapLibre GL JS v5 fra unpkg, CARTO Voyager vektorstil omfarget til papirpaletten (KARTPALETT/STILREGLER).
- CARTO_KEY i app.js velges etter vertsnavn: én nøkkel for stam.pe, *.stam.pe og paalstampe.github.io,
  én for localhost og 127.0.0.1. Fra andre opphav blir kartet blankt — det er ikke en feil.
  Ikke commit endringer i nøklene.
- Kategorier, farger og ikoner defineres ett sted: KATEGORIER og IKONER øverst i app.js.
- Delingskort (og:image) og hjemskjermikoner lages med .claude/delingsbilder.sh (postkort per by, frimerke med bynavnet
  per by, «b» på forsiden). Ny by: kjør skriptet og kopier og:-taggene og ikonlenken fra london/index.html til stubben. delingsbilder.html finnes også i reiseplanlegging.
- Ikoner og delingsbilder som byttes, får nytt filnavn (iOS husker gamle bilder etter adresse). Se HANDOVER.
- «Del» lenker til en delingsside per sted (<by>/<slug>/), laget ved publisering av .github/stedsider.py (ikke committet).
  Siden er en stubb med data-sted, uten omdirigering (Meldinger kjører JS). Skriptet speiler lesMarkdown() og stedSlug()
  i app.js — endres de, endre skriptet også.
- Faste tekster finnes på norsk og engelsk i TEKST i app.js (og egen TEKST i index.html).
  Nye UI-tekster skal alltid ha begge språk.
- Koordinater: md-filene bruker breddegrad, lengdegrad (Google-rekkefølge);
  GeoJSON bruker lengdegrad, breddegrad.
- Mobil (< 700 px) er like viktig som desktop; 700–1023 px er nettbrett (meny 340 px ved siden av kartet).
  `viewport-fit=cover`: bruk env(safe-area-inset-*) der innhold kan havne under notch/Dynamic Island.
  Hover-effekter bare under (hover: hover) and (pointer: fine). Respekter prefers-reduced-motion.

## Design (retning A — redaksjonell)
- Playfair Display til navn og titler, Work Sans til brødtekst.
- Papirflate #F7F4EE, tekst #241F19, dempet #6B5D4A, aksent kobber #8A5A2B.
- Ingen skygger, ingen avrundede kort — kantlinjer og luft. Skal ligne en guidebok.
- Mørk modus følger enheten: @media nederst i style.css og MORK/KARTPALETT i app.js
  (papir #1B1814, tekst #ECE5D8, dempet #A6987F, kobber #C99158). Nye farger lages i begge utgaver.

## Miniatyrer (gjelder alle tre repoene)
Småbildene finnes flere steder, alle i en lys og en mørk utgave (`-mork.webp`, vises i mørk modus):
- stam.pe-forsiden og 404-siden (repo `paalstampe.github.io`): `bilder/byguider(-mork).webp` (tatt av Nice-guiden,
  `/byguider/nice/`) og `bilder/reiseplanlegging(-mork).webp`.
- Byguide-forsiden (repo `byguider`): `bilder/<by>(-mork).webp` for hver by, laget med `.claude/miniatyrer.sh`
  (lager begge utgavene).
Når et småbilde oppdateres — en app eller by har endret utseende, eller en ny by eller app kommer til —
oppdater alle bildene som viser den, i alle repoene og i begge utgavene, og sjekk forsidene i lys og mørk modus.
Oppskrift: viewport 1300×900, deviceScaleFactor 2, beskjær 1200×900 fra venstre, skaler til 360×270 webp,
Playwright med `colorScheme: 'light'` og `'dark'`. Ta bildene fra stam.pe etter at endringen er publisert.

## Data
- Én md-fil per by i data/. Format står som kommentar øverst i hver fil.
- ★ etter navnet = favoritt.
- Flyttes et sted fra ønskelista til hovedlista (fjern `status: onskeliste`), fjernes også ★ med mindre Pål sier noe annet
  (★ betyr «førstevalg» på ønskelista, men «favoritt» i hovedlista).
- Nye steder: hent alltid Google Place ID og koordinater fra Google Maps; bruk OpenStreetMap bare som reserve, og si fra
  hvis du er usikker på plasseringen. Ta bare med stedets egen nettside (ev. Instagram), ikke bookingtjenester eller guider.
  Restauranter får i tillegg `booking:` med selve bookingsiden (SevenRooms, OpenTable, Resy, Zenchef o.l., eller stedets egen side
  for bordbestilling) når de tar imot bestillinger. `python3 .claude/finnbooking.py [--by x] [--skriv]` foreslår den ut fra nettsiden;
  sjekk filialen, og bruk nettleserpanelet der skriptet ikke finner noe (JavaScript-sider).
  Oppskriftene (Place ID fra plass-URL, `slaopp.js`, kortlenker, nettside og adresse, delte lister) står i ny-by-skillen,
  «Google Maps-oppskrifter». `python3 .claude/googlesjekk.py` (`--tider`, `--lagre`) melder stengte steder og endrede tider.
- Restauranter, kaféer, butikker o.l.: første linje i notatet (og i en:) er området/nabolaget stedet ligger i
  (f.eks. «Marylebone»), som i New York. Slå det opp per sted; adressen kommer i teksten under.
- Nabolag får alltid omriss i data/<by>-geometri.geojson, i alle byer (også nye): et «område»-polygon
  med notat som skisserer hele nabolaget, avgrenset av navngitte gater (koordinater fra OpenStreetMap/Overpass).
  Kjerne er valgfritt — bare der den gir mening; da kommer den som et polygon nr. 2 etter skissen (som i New York),
  Kartet legger nabolagsknappen midt i kjernen, ellers midt i området — sted: (fra Google) brukes ikke til den.
  Gater Pål ber om å markere legges inn som «gate»: én enkel strek (ikke begge kjørebaner), innenfor nabolaget.
- Avgrensningen skal være presis, ikke en skisse med rette streker. Fremgangsmåte for nye nabolag:
  1. Finn definisjonen: søk bredt og dypt (byleksikon, Wikipedia, lokale kilder) og se etter offentlige grenser.
     Kildene per by (London, New York, Oslo, Tokyo, Bangkok, Mexico City, Kairo/Luxor) står i HANDOVER, punkt 4, «Nabolagsomriss: kilder per by».
  2. Passer en offentlig grense med nabolaget, bruk den (gjerne som kjerne hvis den er smalere enn nabolaget).
  3. Ellers: velg grensegatene og spor dem i OSM (Overpass) fra kryss til kryss, så omrisset følger gatene og
     kystlinjen. Hovedgaten skal ligge inni, ikke være kanten, når butikkene ligger på begge sider.
  Overpass (overpass-api.de) avviser kall uten User-Agent (406) og er ofte full (502): send `-A` og prøv igjen med pause.
  Elv eller kyst som grense: klipp mot vannflaten i OSM. Themsen er en relasjon med water=river, ikke natural=coastline.
  4. Forenkle til ca. 3–6 m, fjern pigger og brygger, sjekk at polygonet er gyldig, og se på resultatet på kartet
     (lokalt) før commit.
  5. Sett `kilde` (f.eks. «Islington Council (conservation area), planning.data.gov.uk» eller «OpenStreetMap»)
     og et kort `notat` i featuren. Si fra hvis grensen er usikker.
- Engelsk innhold via navn-en: og en: (valgfritt; mangler det, vises norsk).

## Ikke gjør
- Ikke legg inn avhengigheter, byggeverktøy eller rammeverk.
- Ikke slett uflettede grener eller force-push uten at Pål ber om det.

# NOTES — løpende status

Kort og oppdatert. Varig teknikk, datamodell og design står i HANDOVER.md; arbeidsregler i CLAUDE.md.
Oppdateres ved slutten av hver økt (`/avslutt`).
Eldre status per dato og hele beslutningsloggen ligger i ARKIV.md (lastes ikke automatisk; grep der ved behov).

## Status nå

Sist oppdatert: 12. desember 2026. Historikk per dato står i ARKIV.md.

- 12.12.: Brødsmulene sier «Hjem» / «Home» i stedet for «stam.pe», og lenkene er kobberfarget med understrek og større trykkflate (byguider PR #138, reiseplanlegging PR #67). Folk fant ikke tilbake til forsiden.
  Hjem og Byguider får `?lang=en` på engelsk (`data-lang-lenke`, PR #139), som i reiseplanleggingen.
- Live på https://stam.pe/byguider/ med seks byer: London (345 oppføringer, 172 på ønskelista), Oslo (133, 23), New York (96, 4),
  Nice (80, 8), Tokyo (86, 7), Bangkok (40, 4). Skjulte byer (`"skjult": true`): Berlin, Mexico City, Kairo og Luxor.
- Appen er i hovedsak ferdig: MapLibre med papirpalett og mørk modus, nabolag med presise omriss, kjerne og gater,
  flyttbar infoboks, gåturer, ønskeliste, «Nær meg», «Veibeskrivelse», «Del» med delingsside per sted, offline-lagring,
  norsk og engelsk. Mobil, liggende og nettbrett er testet (også i iOS-simulatoren).
- Arbeidet nå er data: nye steder, favoritter, notater, nabolagsomriss og åpningstider.
- Åpningstider: alle restauranter i Oslo, London og Nice har `åpent:` og `åpent-kilde:` (filteret «Åpent: Søndag · Mandag»,
  vises bare når valgt kategori har tider; skjuler steder som er stengt den dagen, PR #134). `tidssone:` i frontmatter.
- Skyjobber: månedlig sjekk (1. hver måned kl. 06; stengte steder, nettsider og bookinglenker, https://claude.ai/code/routines/trig_01DvX7PTCcLcRy2QmYL2Jrcj)
  og halvårlig tidssjekk (15.3. og 15.9.; `.claude/googlesjekk.py --tider`, https://claude.ai/code/routines/trig_012amhPG41tyfMW5ic5vLbG6).
- Publiseringen er felles for alle tre repoene (publiser.yml i paalstampe.github.io), hopper over uendret innhold og publiserer ikke dokumentasjon.
- 15.11.: Restauranter har fått `booking:` (bookingsiden; lenken «Bestill bord» mellom «Nettside» og «Del» i infoboksen), 260 av 331.
  Uten: steder som bare tar walk-in, bare har Instagram/Facebook, eller der lenken ikke kunne finnes (bl.a. Faros
  med utløpt sertifikat, Sachi med nedlagt bookingside). Campobaja (Mexico City): domenet er parkert, nettsiden bør byttes.
- 21.11.: Åpent-filteret skjuler stengte steder i stedet for å gråe dem ut (PR #134). Ingen andre steder gråes innhold ut.
- 11.12.: Åtte barer fra Pål på ønskelista i London: Lyaness (South, ny Barer-seksjon), og i East A Bar with Shapes for a Name,
  Chiave, Equal Parts, Satan's Whiskers, Seed Library, Tayēr + Elementary og Waltz. Tayēr + Elementary er midlertidig stengt etter brann
  i bygget (`åpent: midlertidig stengt`); sjekk ved neste månedlige sjekk. Notatene for Chiave, Equal Parts og Waltz er bare adressen.
- 9.12.: 17 barer på ønskelista i London (Marylebone, Mayfair, St James's, Fitzrovia, Soho, Holborn), Claudes forslag: klassiske hotellbarer
  (Fumoir, Rivoli, Vesper, Le Magritte, Scarfes, Punch Room, Parlour), Soho-klassikere (Bar Termini, Bar Américain, Swift, French House),
  eksperimentelle (Kwãnt, Three Sheets, SOMA, Kamara, Waeska) og vinbarer (Bar Crispin, The Remedy). Tider fra Google.
  Samme dag: sju til i Marylebone (Dive, Golden Eagle, Mour, Smokey Kudu, Temper Tantrums, The Wigmore, 28°–50°),
  og The Rivoli Bar flyttet til hovedlista. Blind Pig er nedlagt (Kamara har lokalet i Poland Street).
- 5.12.: The Polo Bar og 4 Charles Prime Rib lagt på ønskelista i New York (Polo Bar tar bare telefonbestilling, ingen booking:).
- 3.12.: Fem barer i hovedlista i London: 42, Artesian, Coburg Bar, The Connaught Bar og The Donovan Bar.
- 3.12.: Alle barer (57, ni byer) har fått `åpent:`, fra nettsiden der den har tider, ellers Google. `tidssone:` lagt inn for Bangkok, Berlin, Kairo, Mexico City, New York og Tokyo.
- 1.12.: Hely og Maison Joia lagt på ønskelista i Nice.
- 24.11.: Lasarett Matbar (Oslo) flyttet fra ønskelista til restaurantene, uten ★.
- 24.11.: blankt kart i Safari på Vibekes Mac (kom tilbake etter «Slett»). Årsak: `sw.js` lagret opake no-cors-svar fra CARTO for godt.
  Rettet i PR #136: bare lesbare svar lagres, opake kopier hentes på nytt, og sprite-adressen med `?key=` er rettet. Selve feilen
  lot seg ikke gjenskape i Playwright-WebKit. CARTO bruker nå versjonerte flisadresser (`/v/<dato>/`, «Voyager (Protomaps)» fra 18.11.).
- Ingen åpne grener utenom `main`.

## Neste steg

- Bookinglenker: Campobaja (Mexico City) har parkert domene som nettside; finn ny side eller Instagram. Faros (London) har utløpt
  sertifikat. Nye restauranter skal ha `booking:`; `.claude/finnbooking.py --by <by> --skriv` foreslår dem (sjekk filial i diffen).
- Åpningstider: kaféer i Oslo, deretter New York, Tokyo, Bangkok og de skjulte byene (barene er ferdige). Tidene bør sjekkes et par ganger
  i året (sommerstengt, nye tider); den halvårlige tidssjekken (15.3. og 15.9.) gjør det.
- Gjøremål (Pål sa ja 5.11.): endre `oppstart.sh` i claude-oppsett så den i skyøkter tilbakestiller lokal `main` til
  origin/main når den har gått fra hverandre og ikke har egne commits som mangler på origin. 5.11. hadde skykopien
  67 commits hver vei og `pull --ff-only` feilet. Kjør `synk-repoer.sh` etterpå.
- Månedlig sjekk 2026-12-01 (1057 nettsider og bookinglenker; Instagram/Facebook hoppet over; Google-sjekk av 1069 steder gikk fra skyen):
  - Stengt for godt hos Google: ingen. Ingen med annen status eller ikke funnet.
  - Ødelagt nettside: New York, L'Albero Dei Gelati (404 på alberodeigelati.com og www., nytt siden forrige sjekk; sjekk om den er nedlagt). Fortsatt: London, V&A East Storehouse (404 på vam.ac.uk/east/storehouse; trolig /visit); Mexico City, Blanco Colima (404 på /es, forsiden svarer 200); Oslo, Berre Lekkert (berrelekkert.no, DNS finnes ikke).
  - Ødelagte bookinglenker: ingen (OpenTable-lenkene svarer ikke på curl; usikre som vanlig).
  - Uklart (proxy/TLS/tidsavbrudd i skymiljøet, trolig ikke brudd): Spence Bakery, Maltby Street, Old Spitalfields Market, Boxcar, Moonstruck, Dilpasand, Gramercy Typewriter, Marga Schöller, Le Panier Gourmand, Maguchi Kazunari, TCDC, Mexico City: bibliotecacentral.unam.mx, bibliotecavasconcelos.gob.mx, estudiodiegorivera.bellasartes.gob.mx, looseblues.mx; 403/429 hos ca. 60 (hoteller, museer m.fl.).
  - Ingen lenker oppdatert.
- Fyll på data etter hvert som Pål kommer med steder og navneendringer, i alle byer.
- SMAK.md: Pål kan gi en liste over hoteller de liker godt; legg dem inn som eksempler under Hoteller.
  Oppdater profilen når Pål setter ★ eller sier hva han liker.
- Tokyo: flere notater er bare én linje («Sushi.», «Bar.», «Moderne vietnamesisk.»), og de 33 nye fra 30.10. er Claudes utkast.
  Fyll på når Pål har tekst.
- Bangkok: notatene er korte utkast (mange bare «Kafé.»/«Galleri.»). Fyll på når Pål har tekst. Mangler nettside: Charoen 43
  (bare Facebook) og some time blue cafe (bare Linktree).
- New York: notatene til de tolv nye stedene fra 30.10. er korte utkast (område, type, adresse). Fyll på når Pål har tekst.
- Stedene fra Påls liste 30.10. kveld (London, Bangkok, New York, Nice) har korte utkast til notater skrevet av Claude. Usikre: Azzurra
  («italiensk»), Monmouth Kitchen («italiensk og peruansk»), Tangible Bangkok (bare «Kafé»). Mangler nettside (finnes ikke i Google eller
  ved søk 4.11.): Storyline, Tangible, Bonjour Amour og SAVVA.
- Berlin: notatene til de sju restaurantene fra 31.10. er Claudes utkast. Sjekk stjerner og kokker (Horváth, Tulus Lotrek) når Pål har vært der.
- Bangkok: Phra Khanong er en grov sone rundt Sukhumvit Road og Soi 71. Tegn den presist når den går av ønskelista.
- Slett på byguide-forsiden er testet i Chromium, ikke i Safari på Mac. Pål sjekker der.
- Nye nabolag trenger alltid et presist omriss i `data/<by>-geometri.geojson`; fremgangsmåten står i CLAUDE.md, Data.
- Mulig etterarbeid: de 25 London-omrissene som ble beholdt (bl.a. Marylebone, Mayfair, Belgravia, Richmond, Kew Green)
  kan sjekkes mot conservation areas på samme måte hvis Pål ser noe som ikke stemmer.
- London: omrissene for Sydenham, Blackheath, Forest Hill, Balham, Streatham Hill, Tooting og Lower Clapton er soner rundt
  handlegatene. Prøvd tegnet etter kvartaler 4.11. uten at det ble bedre (se beslutningsloggen); la dem være med mindre Pål ser noe galt.
- Oppdater miniatyrene når en by endrer utseende merkbart (CLAUDE.md, Miniatyrer).
- Ny by eller navneendring: kjør `.claude/delingsbilder.sh` og legg og:-taggene i stubben (HANDOVER, «Ny by»).
- «Legg til på Hjem-skjerm» på en byside: ikonfilene (180×180, ett frimerke per by) er sjekket 4.11., men selve
  hjem-skjermen er ikke sett (Del-arket åpnet seg ikke i simulatoren). Pål kan prøve én by på telefonen.
- Et sted som bytter navn får ny lenke; delte lenker til det gamle navnet gir 404-siden.
- Kart: på mobil ligger nabolagsfirkantene tett på laveste zoom i London. Se om det trengs noe (f.eks. mindre
  firkanter ved lav zoom) når Pål har brukt det en stund. Å skjule steder under nabolagene er prøvd og forkastet.
- Firefox testes ikke (Pål droppet det 21.11.): Playwrights Firefox starter ikke («Could not find profile folder»), trolig fordi
  `~/Library/Application Support/Firefox` mangler og macOS ikke lar Claude lage den. Lages mappa i Terminal.app, kan det prøves igjen.

## Åpne spørsmål

- Kairo/Luxor: Winter Palace (Luxor) står på ønskelista, stengt for restaurering til Mandarin Oriental åpner (ventet 2027).
  Gaddis & Co. (bokhandel siden 1907 i Winter Palace-arkaden) er utelatt fordi det er uklart om den er åpen under restaureringen.
  Villa Fayoum finnes ikke i Google Maps ennå; kartet viser landsbyen Tunis. Abydos og Nye Gurna mangler Place ID (koordinater fra kart).
  Al-Bairat er en stor landsbyenhet (hele vestbredden mellom elva og fjellet), ikke et lite strøk.
- Mexico City: «Baleia» og «Tortillería» fra Påls liste finnes ikke i Google Maps i byen. Hvilke steder er det
  (kanskje i en annen by, eller Molino El Pujol / Siembra Tortillería)? LINA og Gaba mangler kjøkkentype i notatet.
- Azzurra og Monmouth Kitchen: stemmer kjøkkenet i notatene (italiensk; italiensk og peruansk)?
- Hrímnir – Fredensborg ligger øst for Maridalsveien (ved Vulkan), utenfor Fredensborg-omrisset.
- St John's Wood: er «Bank» boutiquen The Bank 102 (102 High Street)? Ingen annen «Bank» funnet i gaten.
- Parsons Green: er New King's Road fra Parsons Green Lane til Bradbourne Street riktig bit å markere?
- Park Slope: skal 7th Avenue være markert i tillegg til 5th Avenue, eller bare 5th?

## Beslutningslogg

Hele loggen står i ARKIV.md. Nye beslutninger skrives her og flyttes dit ved neste opprydding.

- 2026-12-12: Brødsmulene starter med «Hjem», ikke «stam.pe», og lenkene er kobber med understrek. Folk fant ikke tilbake: merkenavnet ble ikke lest som forsiden, og dempet grå tekst lignet en etikett. Ingen egen tilbakepil (overlapper brødsmulene).

- 2026-11-21: Åpent-filteret (Søndag/Mandag) skjuler steder som er stengt den dagen, i stedet for å tone dem ned (Pål ville ikke se dem). Steder uten åpningstider vises fortsatt.
- 2026-11-24: ★ fjernes når et sted flyttes fra ønskelista til hovedlista, med mindre Pål sier noe annet (★ betyr førstevalg på ønskelista, favoritt i hovedlista). Står i CLAUDE.md og i formatkommentaren i alle byfilene.
- 2026-11-24: `sw.js` lagrer aldri opake (no-cors) svar for kartet, og kartstilen fornyes ikke på alder: de lagrede offline-flisene hører til flisversjonen i den lagrede stilen, og CARTO svarer fortsatt på eldre versjoner.

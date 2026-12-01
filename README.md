# Kompass

Kompass hjelper deg å bestemme hvordan dagen skal se ut. Du skriver inn tallene fra Samsung Health om morgenen, sier hvordan du kjenner det selv, og får en dagsfarge med forslag til trening, ambisjon, fokusblokker og kveld. Du har alltid siste ord.

**Åpne appen:** https://kjerstiaga.github.io/kompass/

## Slik bruker du den

1. **Morgensjekk.** Skriv inn energiscore (0–100) og søvnpoengsum (0–100) fra Samsung Health, og trykk på et tall fra 1 til 10 for hvordan du kjenner det selv. Trykk «Vis forslag for dagen».
2. **Dagsfargen** bestemmes av det laveste tallet:

   | Farge | Når | Forslag |
   |---|---|---|
   | Grønn | energi ≥ 70, søvn ≥ 60 og følelse ≥ 6 | Dagens planlagte økt, full dag, 3 × 30 min fokus |
   | Gul | alt imellom | Rolig økt (qi gong i stedet for styrke), halv dag, 2 × 25 min fokus |
   | Rød | energi < 50, søvn < 40 eller følelse ≤ 3 | Vagus-flyt eller gåtur, bare ett anker, ingen fokusblokker, ingenting som teller |

3. **Overstyr** det du vil. Det du endrer, merkes «Valgt selv». Under forslagene ser du hvor mange av de siste 28 dagene du har overstyrt.
4. **Morgenrutine:** Medisin med B12 (markert til den er krysset av), Opp kl. 08, Ute i frisk luft, Strekk. Selve påminnelsen ligger som alarm på telefonen.
5. **Fokusblokker** starter med 2½ minutt vagus-oppvarming: tre fysiologiske sukk, blikk fra side til side, se tre ting i rommet, pust inn på 4 og ut på 6. Deretter vises bare den ene oppgaven og klokka.
6. **Kveld:** skjerm av 23:00 og i seng 00:00. Kan flyttes en halvtime tidligere eller senere for én kveld.

7. **Faser og daglige ankre.** Programmet går i faser på fire uker, regnet fra en startdato du velger under **Data**. Hver fase legger til ankre:

   | Fase | Uker | Ankre som gjelder |
   |---|---|---|
   | 1 Stabilisere | 1–4 | Morgenrutinen, Måltider (frokost, lunsj, middag) |
   | 2 Bygge | 5–8 | + Bevegelse (økt eller gåtur), Pust (én pusteøvelse) |
   | 3 Utvide | 9–12 | + Grensesetting (med valgfri notat om hva du satte grense for) |
   | Vedlikehold | 13 → | Alle |

   Ankre fra senere faser kan krysses av allerede. På røde dager er medisinen nok, og ankrene teller ikke. I fase 1 gir grønn dag 2 × 25 min fokus, så fokus bygges opp gradvis. Fasen kan også velges for hånd.
8. **Ukesinnsjekk** under **Uke**: hvordan var uka (1–10), hva gikk bra, hva var tungt og hva vil du prøve neste uke. Den dukker opp i «I dag» på søndag, og på mandag hvis forrige uke ikke er sjekket inn.
9. **Oppsummering til helseveilederen** under **Uke**: ren tekst med dagsfarger, snitt og spenn for energi, søvn og følelse, medisin, ankre, trening, fokusblokker, overstyringer, grenser som er satt og svarene fra ukesinnsjekken. Trykk «Kopier» eller «Del». Ingenting sendes før du gjør det selv.

Treningsforslaget følger ukeplanen i [Løft og løp](https://kjerstiaga.github.io/kari-trening/): mandag Styrke A, tirsdag og onsdag Kondisjon, torsdag Qi gong, fredag Styrke B, lørdag Kondisjon, søndag Bekkenbunn.

Står du fast, er det en lenke til [Brainwave-coachen](https://my-brainwave.base44.app/).

Grensene er et utgangspunkt, ikke medisinske råd.

## Installere på telefonen

Åpne adressen i Chrome eller Samsung Internet og velg «Legg til på startskjermen» / «Installer app». Appen virker uten nett etter første åpning.

## Data og sikkerhetskopi

Alt lagres bare i nettleseren på telefonen (localStorage, nøkkelen `kompass`). Ingenting sendes noe sted. Under **Data** kan du laste ned en sikkerhetskopi (JSON) og hente den inn igjen, for eksempel på en ny telefon. Kopien har med dager, ukesinnsjekker, startdato og valgt fase. Innhenting slår sammen dagene og ukene; finnes samme dag eller uke begge steder, vinner kopien. Data fra versjon 1 leses inn uten endringer.

## Teknisk

- Én `index.html` med HTML, CSS og JavaScript, uten rammeverk eller byggesteg.
- `sw.js` gjør appen tilgjengelig uten nett. Øk `VERSION` når filene endres, så gammelt lager ryddes.
- `manifest.webmanifest` og `icons/` (svg, png 192 og 512, maskerbar 512, apple-touch 180).
- Designet er Kraft fra Løft og løp: Bricolage Grotesque, Atkinson Hyperlegible Next og Mono, varm palett, lys og mørk etter telefonens innstilling. Dagsfargene har egne fargetokens.
- Tilgjengelighet: WCAG 2.2 AA. Hopp-lenke, synlig fokusring, trykkflater på minst 44 px, `100dvh` og safe-area, `prefers-reduced-motion`, `aria-live` for statusmeldinger, `aria-current` i menyen. Testet med axe-core i lys og mørk modus.

Kodegrunnlaget kommer fra visningen «I dag» i [kari-trening](https://github.com/kjerstiaga/kari-trening).

## Senere

- **Versjon 3:** import fra Samsung Health (CSV) og grenser etter egen baseline (7-dagers snitt).

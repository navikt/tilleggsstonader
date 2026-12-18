---
name: generer-internt-vedtak-testdata
description: Generer JSON-, HTML- og PDF-eksempler for internt vedtak i tilleggsstonader-sak. Bruk også ved opprydding i formateringsdiff etter generering og tilbakestilling av PDF-er med uendret HTML.
---

# Generer testdata for internt vedtak

## 1. Avgrens og bevar arbeidsområdet

- Finn checkoutene for `tilleggsstonader-sak` og `tilleggsstonader-htmlify` i meta-repoet.
- Les `git status --short` og relevant diff i begge repoer. Registrer eksisterende endringer før generering, inkludert usporede filer.
- Les `InterntVedtakGenereringTest.kt` og `util/FileUtil.kt` i sak. Kontroller hvilke stønadstyper de parametriserte testene dekker, hvordan skriveflagget leses, og hvor filene skrives.
- Avklar om brukeren ønsker JSON, HTML/PDF eller begge deler. Bruk de aktuelle testmetodene, ikke hele testpakken med skriveflagget på.
- Bruk bare syntetiske testdata. Bevar manuelle endringer. Hvis de ønskede stønadstypene avviker fra testens utvalg, avklar utvalget før du endrer det, og fjern bare din egen midlertidige endring etterpå.

Steget er ferdig når utvalg, genereringstype og eksisterende endringer er kjent.

## 2. Generer

Kjør kommandoene fra `tilleggsstonader-sak`.

### JSON

```bash
SKRIV_TIL_FIL=true ./gradlew test --rerun-tasks --tests \
'no.nav.tilleggsstonader.sak.interntVedtak.InterntVedtakGenereringTest.json til htmlify er riktig'
```

Denne testen skriver JSON-eksempler. Den trenger ikke en kjørende HTMLify.

### HTML og PDF

Kontroller at lokal HTMLify kjører oppdatert kode. Se `package.json` for startkommando; `yarn start:dev` kjører kildekoden med watch. En prosess som kjører et tidligere bygg må bygges og startes på nytt for å ta med endringene.

```bash
SKRIV_TIL_FIL=true HTMLIFY_URI=http://localhost:8001 \
./gradlew test --rerun-tasks --tests \
'no.nav.tilleggsstonader.sak.interntVedtak.InterntVedtakGenereringTest.lag html og pdf'
```

Testen bygger payload fra Kotlin-testdataene, ikke fra JSON-filene på disk. Den sender payloaden til HTMLify og HTML-en videre til PDF-tjenesten. Les testen for gjeldende PDF-endpoint og nettverkskrav. Bruk lokal HTMLify når lokale endringer skal med; dev-versjonen inneholder bare deployet kode.

HTML kan være skrevet selv om PDF-kallet feiler. Ved sandbox-avslag: stopp, rapporter kommando, endpoint og feilmelding, og be brukeren tillate tilgangen utenfor sandboxen. For proxy-403 til privat host er innstillingen `proxy.allow_private_domains`. Skill mellom generert HTML og PDF i statusen; ikke rapporter hele genereringen som bestått ved delvis feil.

Ved JSON-avvik etter skriving: forventningsfilen kan fortsatt være lest fra gamle testressurser. Verifiser med en ny kjøring uten skriveflagget før du endrer test eller produksjonskode.

## 3. Minimer diff uten å endre innhold

Sammenlign mot filenes tilstand før generering. Hvis de var rene, bruk `HEAD` som referanse. Ved eksisterende lokale endringer er referansen arbeidskopien fra steg 1, ikke `HEAD`.

### HTML

- Bruk installert Prettier fra HTMLify, `prettier.resolveConfig(filsti)` og `parser: 'html'`. Unngå standardinnstillinger som gir annen innrykk eller linjebredde enn repoet.
- Formater både referansen og den genererte HTML-en i minnet med samme konfigurasjon.
- Hvis de blir identiske, behold referansens eksakte filinnhold. Ellers behold den formaterte nye HTML-en og kontroller diffen for reelle innholdsendringer.

### JSON

- Sammenlign struktur og verdier uavhengig av whitespace og objektnøklenes rekkefølge. Rekkefølgen i lister skal fortsatt telle.
- Bruk en sammenligning som bevarer tallpresisjon. Vanlig JavaScript `JSON.parse` kan miste presisjon for store tall; ikke bruk en slik sammenligning som eneste grunnlag for å forkaste en filendring.
- Ved identisk innhold beholdes referansens eksakte filinnhold. Ved faktiske endringer tilpasses formateringen til referansen uten å endre verdier eller listerekkefølge.
- `291.9` og `291.90` har samme tallverdi. Ikke endre produksjonsberegning eller avrundingsregler for å rydde formateringsdiff.

### PDF

- Når brukeren har bedt om opprydding i PDF-diff: tilbakestill bare genererte PDF-er der tilsvarende HTML er uendret mot referansen.
- Behold ny PDF når HTML har innholdsendringer.
- Bevar PDF-er som var manuelt endret eller usporede før kjøringen. Avklar før de overskrives eller tilbakestilles.

Steget er ferdig når gjenværende tekstlig diff viser innholdsendringer, og hver beholdt eller tilbakestilt PDF kan knyttes til kontrollen av sin HTML.

## 4. Verifiser og rapporter

```bash
SKRIV_TIL_FIL=false ./gradlew test --tests \
'no.nav.tilleggsstonader.sak.interntVedtak.InterntVedtakGenereringTest'
```

- Kontroller `git diff --stat` og relevante tekstdiffer. Andre kode- og konfigurasjonsfiler skal være uendret av genereringen.
- Oppgi hvilke stønadstyper og filtyper som ble generert, hvilke PDF-er som ble tilbakestilt, og om verifiseringstesten bestod.
- Skill mellom vellykket generering og visuell PDF-kontroll. Kontroller faktisk PDF-en før du sier at bredde, kantlinjer eller sideskift er vurdert.
- La filene være ucommittet med mindre brukeren har bedt om commit.

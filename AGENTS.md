# Agents Instructions – Tilleggsstønader

## Oversikt

Dette er et meta-repo (via [meta fra gitkb](https://github.com/gitkb/meta)) som samler alle repoene til team tilleggsstønader. Vi bruker Rust-implementasjonen, installert med `brew install gitkb/tap/meta-cli`, ikke npm-pakken `meta`. Repoene er definert i `.meta`. Nye repoer legges til der og klones med `meta git update`; `meta project import` støttes ikke. Hvert sub-prosjekt er et selvstendig Git-repo inkludert som Gradle composite build via `settings.gradle.kts`.

### Sub-prosjekter

- **tilleggsstonader-sak** – Hovedbackend for saksbehandling (Spring Boot)
- **tilleggsstonader-sak-frontend** – Saksbehandler-frontend (React)
- **tilleggsstonader-soknad** – Søknadsdialog for innbyggere (React)
- **tilleggsstonader-soknad-api** – Backend for søknadsinnsending (Spring Boot)
- **tilleggsstonader-integrasjoner** – Sentralt integrasjonspunkt mot eksterne tjenester (Spring Boot)
- **tilleggsstonader-klage** – Klagebehandling (Spring Boot)
- **tilleggsstonader-arena** – Arena-integrasjon, kjører i FSS-kluster (Spring Boot, Oracle DB)
- **tilleggsstonader-kontrakter** – Delt bibliotek med DTOer/kontrakter (publisert til GitHub Packages)
- **tilleggsstonader-libs** – Delt bibliotek med fellesmoduler: util, log, sikkerhet, http-client, kafka, unleash, spring
- **tilleggsstonader-htmlify** – Node-tjeneste for HTML→dokument-konvertering (Express + React SSR)
- **tilleggsstonader-brev-sanity** – Sanity CMS studio for brevmaler
- **tilleggsstonader-docs** – Dokumentasjonsside (Docusaurus)
- **tilleggsstonader-slackbot** – Slack-integrasjonsbot

### Delte biblioteker

- **tilleggsstonader-libs** inneholder moduler som brukes på tvers: `util`, `log`, `sikkerhet`, `http-client`, `kafka`, `unleash`, `spring`
- HTTP-klienter har forhåndskonfigurerte auth-flows: `tokenExchange`, `azureClientCredential`, `azureOnBehalfOf`
- Feature toggles via Unleash: `Toggle.TOGGLE_NAVN`

## Team tilleggsstønader

GitHub-brukernavn til teamet. Bruk dem ved @-omtaler, reviewer-forslag og CODEOWNERS.

| Navn              | GitHub        |
| ----------------- | ------------- |
| Sigmund Berbom    | @sberbom      |
| Sara Hjelle       | @sarahjelle   |
| William Andersson | @anderssonw   |
| Nibedita Pahari   | @Nibeditanav  |
| Adnan Vrevic      | @Adnan-Vrevic |
| Andreas Strand    | @AStrand94    |

## Kotlin

- Ikke bruk `!!` i produksjonskode. Kast en feil med en beskrivende feilmelding i stedet, for eksempel `?: error("Mangler ...")` eller `requireNotNull(x) { "..." }`.
- `!!` er greit i tester.
- Bruk named arguments når du kaller funksjoner og konstruktører, for eksempel `opprett(behandlingId = id, saksbehandler = ident)`.

## Commits og PR-er

- Skriv på **norsk**.
- Beskriv domeneendringen, ikke det tekniske.
- Mottakeren kjenner domenet og repoene. Ikke forklar begreper, ikke gjenta kontekst som ligger i koden.
- Commit: én linje, helst under 72 tegn. Brødtekst bare når «hvorfor» ikke er opplagt.
- PR: en til tre setninger. Ingen oppsummering av diffen, ingen filliste, ingen «Testing»-seksjon med mindre noe avviker fra det vanlige.
- Ingen fyllord eller innledning («Denne PR-en introduserer ...»). Start med endringen.
- Kjør `./gradlew spotlessApply` (backend) eller `yarn lint` (frontend) før commit

Ved endringer i søknadsflyt eller nye søknadsfelt: les [docs/agent/dataflyt-soknad.md](docs/agent/dataflyt-soknad.md).

Når brukeren ber om å bevare beslutninger og læring fra sesjonen i repo-instruksjonene: bruk [.github/skills/oppdater-instruksjoner/SKILL.md](.github/skills/oppdater-instruksjoner/SKILL.md).

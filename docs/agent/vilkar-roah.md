# Vilkår for ROAH (reise ved oppstart, avslutning og hjemreise)

Domene og beslutninger: `tilleggsstonader-docs/docs/Saksbehandling/vilkår-roah.md`. Les den før du endrer ROAH-vilkår. Denne filen dekker bare det en agent trenger for å endre koden trygt.

## Hvor koden ligger

| Repo | Sti |
|---|---|
| `tilleggsstonader-sak` | `src/main/kotlin/no/nav/tilleggsstonader/sak/vilkår/stønadsvilkår/reiseOppstartAvslutningHjemreise/` (service, validering, DTO-er) |
| `tilleggsstonader-sak` | `src/main/kotlin/no/nav/tilleggsstonader/sak/vilkår/stønadsvilkår/regler/vilkår/roah/` (regeltrær, `ROAHRegelUtil`, `HjemreiseRegel`) |
| `tilleggsstonader-sak` | `VilkårperiodeService.validerAktivitetIkkeReferertAvVilkår` (sperre mot sletting av aktivitet) |
| `tilleggsstonader-sak-frontend` | Komponentene `Paraplyvilkår`, `MidlertidigBostedParaplyvilkår`, `ReiserIParaplyvilkår`, `ParaplyvilkårListe` |

## Regler som ikke må brytes

- All validering av ROAH-vilkår skal ligge i `ROAHVilkårValideringUtil`. Hjelpefunksjonene er `internal`, så de kan enhetstestes uten database.
- Resultatet på reiser lagres aldri. Det utledes i `VilkårService.hentVilkår` via `medResultatFraParent()`. Kopiering og nullstilling bruker det lagrede resultatet med vilje.
- Ikke endre navnene på `@JsonSubTypes` i `VilkårFakta`. Lagret JSON avhenger av dem.
- Endringer i diskriminatorer eller struktur i ROAH-DTO-ene er breaking. Backend og frontend må deployes samtidig. Si fra om dette.
- `DELETE /api/vilkar` skal ikke åpnes for ROAH, daglig reise, reise til samling eller flytting (`VilkårService.kanSlettesFraFellesSletteEndepunkt`).
- Nye fakta knyttet til en aktivitet skal implementere `KnyttetTilAktivitet`. Da gjelder sperren mot sletting automatisk.
- Brukerfeil (400) skal ha tekst for saksbehandler, med ordlyden «perioden hvor bruker bor borte». Ikke bruk ordet «paraplyvilkår» i slike feil.
- Regelmotoren krever unike `RegelId`-er. Grener med samme spørsmål og ulikt utfall får hver sin id.

## Navn

- Bruk forkortelsen ROAH i nye klasser og filer.
- Pakkenavnet `reiseOppstartAvslutningHjemreise`, togglen og noen testhjelpere har fortsatt det lange navnet. Ikke rename dem som en bieffekt av en annen endring.
- `FaktaOffentligTransport`, `FaktaPrivatBil` og `FaktaUbestemtType` finnes også i `dagligReise` og `reiseTilSamling`. Sjekk importen.

## Testing

- Enhetstester: `./gradlew test --tests '*ROAHVilkårValideringUtilTest' --tests '*ParentVilkårResultatTest'`
- Integrasjonstester: `ROAHVilkårControllerTest`. Ikke bruk filteret `*ReiseOppstartAvslutningHjemreise*`, for det tar med mange integrasjonstester.
- `RunCucumberTest` feiler alltid med testfilter («did not discover any tests»). Det er ikke en reell feil.
- Etter `SKRIV_TIL_FIL=true` på snapshot-testene: kjør `./gradlew spotlessApply`.
- Frontend: `yarn lint` og `yarn build`.

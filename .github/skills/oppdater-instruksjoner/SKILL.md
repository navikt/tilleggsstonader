---
name: oppdater-instruksjoner
description: Bruk når brukeren ber om å ta vare på læring eller beslutninger fra inneværende sesjon i repoets agentinstruksjoner. Ikke kjør automatisk etter kodeendringer.
---

# Oppdater agentinstruksjoner

Gjør dette bare etter en uttrykkelig forespørsel. Bruk kun konteksten som er tilgjengelig i denne sesjonen, bekreftede brukeravgjørelser og kode som faktisk er implementert. Diffen er støtte, ikke bevis for hele sesjonen; ikke ta med alt som finnes på branchen.

Hvis kontekst eller bevis mangler, still et målrettet spørsmål. Ikke fyll inn hull med antakelser.

## Finn riktig sted

1. Identifiser hvilke selvstendige repoer sesjonen faktisk berørte. Les gjeldende agentinstruksjoner og relevant kode i hvert repo før du endrer noe.
2. Ta bare med varige domeneregler, begrunnede løsningsmønstre og ikke-opplagte fallgruver. Hver regel skal påvirke neste agents valg. Skriv kort og imperativt; ta med hvorfor bare når det trengs.
3. Legg generelle regler i felles instruksjoner. Lag en egen temafil for domeneregler bare når det trengs. Ha én kilde per regel og bruk pekere i stedet for kopier.
4. Oppdater gjeldende regler i temaet: erstatt eller fjern foreldede og dupliserte regler. Ikke bygg på med alt fra sesjonen, og ikke rydd i uvedkommende temaer.

Utelat filoversikter, detaljer som er enkle å finne i koden, generell best practice, midlertidig status, todoer, historikk, ubekreftede antakelser, personopplysninger og hemmeligheter. Hvis en beslutning strider mot dagens kode, forklar avviket og spør før du gjør en plan om til en gjeldende instruks. Hvis sesjonen ikke ga varig verdi, ikke gjør noen endring.

## Plassering og kontroll

- For OpenCode: legg ved behov inn en kort, betinget lesepeker i repoets `AGENTS.md`. Ikke stol på Copilot-reglenes `applyTo` alene.
- For Copilot: bruk `.github/instructions/<tema>.instructions.md` med `applyTo`-globs som er verifisert mot filstiene i repoet. Ikke legg backendregler i frontend.
- Kontroller lenker, globs og faktapåstander mot hvert berørt repo. Kjør `git diff --check` i hvert berørt repo.
- Rapporter kort hva du la til, erstattet eller fjernet, hvilke kontroller du kjørte og hva du utelot. Ikke lag en oppsummeringsfil.

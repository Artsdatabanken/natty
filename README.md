# Rødlistede naturområder

Dette repositoriet inneholder to Windows-programmer for å definere og bruke
rødlisteklassifiseringer av norske naturområder. Klassifiseringene knyttes til
naturtypekoder og beskrivelsesvariabler fra Natur i Norge (NiN).

## Programmene

- **RødlisteKlassifiserer** brukes til å administrere klassifiseringsregler og
  vurderingsenheter. Programmet henter NiN-koder fra NiN Kode-API-et og leser
  vurderingsenheter fra Excel-filer.
- **NiNCoreKlassifiserer** bruker reglene til å finne NiN-naturområder som
  samsvarer med naturtypekoder og eventuelle beskrivelsesvariabler, og lagrer
  koblingene til klassifiseringene.

Begge programmene er Windows Forms-applikasjoner. Løsningen ligger i
`RødlistedeNaturområder.sln`.

## Teknologi

- C# og .NET Framework 4.6.1
- Windows Forms
- Entity Framework 6 og SQL Server
- Excel Interop for import fra Excel

## Bygging og kjøring

1. Åpne `RødlistedeNaturområder.sln` i Visual Studio på Windows.
2. Gjenopprett NuGet-pakkene og bygg løsningen.
3. Konfigurer databasetilkoblingene i hvert programs `App.config` slik at de
   peker på riktige SQL Server-databaser med forventet skjema og data.
4. Start `RødlisteKlassifiserer` for å vedlikeholde klassifiseringer, og start
   deretter `NiNCoreKlassifiserer` for å kjøre koblingen mot NiN-data.

Excel-importen bruker Microsoft Excel Interop og forutsetter at Excel er
tilgjengelig på maskinen der importen kjøres.

NiN-kodene hentes fra API-versjon 2.1B:

- Naturtypekoder: `https://nin-kode-api.artsdatabanken.no/v2.1b/koder/allekoder`
- Variasjonskoder: `https://nin-kode-api.artsdatabanken.no/v2.1b/variasjon/allekoder`

Swagger-dokumentasjonen markerer denne historiske API-versjonen som utgått,
men oppgir at rutene er beholdt av hensyn til kompatibilitet.

## Data og konfigurasjon

Datamodellene er definert med Entity Framework EDMX-filer i prosjektmappene.
SQL-filer for enkelte visninger og en generert databaseskriptfil ligger i
`RødlisteKlassifiserer/SQL/` og `RødlisteKlassifiserer/`.

Programmenes `App.config`-filer inneholder databasetilkoblinger. Tilpass disse
til ditt miljø, og unngå å legge passord eller andre hemmeligheter i versjonskontroll.

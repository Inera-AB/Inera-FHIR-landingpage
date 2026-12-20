# Tvärgående komponenter

Vissa frågor är desamma för alla Ineras tjänster som går från SOAP/RIV-TA till REST/FHIR. Var och en besvaras en gång, av en gemensam komponent med egen IG eller sida. En tjänste-IG upprepar inte komponenten. Den anger tjänstens val och avvikelser och länkar hit.

> **Princip:** Komponenten beskrivs en gång, med egen IG och tjänstesida. Tjänsten anger sina val och avvikelser och länkar dit.

!!! note "Skiss för diskussion"
    Sidan beskriver principen och ansvarsfördelningen. Detaljer för varje komponent fylls på när de är beslutade.

## Översikt

| Fråga | Beskrivs en gång i komponenten | Beskrivs uttryckligen per tjänst |
|---|---|---|
| [Autentisering och federativ tillit](#autentisering-och-federativ-tillit) | **Federation och tokentjänst**: tillitsramverk, gemensamt för alla tjänster | **Aktörer och behörigheter**: vilka scopes och intyg tjänsten kräver |
| [Aggregering, centralt index, prenumeration och gemensamma mönster](#tjanstekatalog-och-stodtjanster) | **Tjänstekatalog, EI, Logg, PU och andra stödtjänster**: egna IG:er och tjänstesidor | **Vad tjänsten nyttjar**: profilering eller referens |
| [Felhantering, paginering, generell sökning och referenser](#gemensamma-api-monster) | **Gemensamma API-mönster i en domängemensam bas-IG**: OperationOutcome, sidindelning, referenser, prenumeration | **Tjänstens tillämpning**: ärvs in när specen skrivs, bor i specen, till exempel sökparametrar |
| [Loggning och spårbarhet](#loggning-och-sparbarhet) | **Gemensam logg och korrelations-id**, till exempel AuditEvent och Provenance | **Vad som loggas för tjänstens ändamål**: patientens insyn i loggen |
| [Prestanda och SLA:er](#prestanda-och-slaer) | **Plattformens SLA**: APIM, index och federation | **Svarstider och volymer**: krav på producenternas svarstid |
| [Spärrar och filtrering](#sparr-och-samtyckeskontroll) | **Spärr- och samtyckeskontroll**: samspel med nationell spärrfunktion | **Var filtreringen sker**: konsument, producent eller plattform |
| [Stöd för övergången](#overgangen-fran-soap-till-fhir) | **APIM-adapter SOAP ↔ FHIR**: parallell drift och avveckling | **Tidplan och kontrakt som avvecklas**: migreringsguide för tjänsten |

Högerkolumnen beskrivs i tjänste-IG:n: profiler, mappning, krav och CapabilityStatement.

## Autentisering och federativ tillit

**Komponent: Federation och tokentjänst.** Ett tillitsramverk, gemensamt för alla tjänster. Federationen ligger utanför FHIR-IG:erna och beskrivs här.

**Varje tjänste-IG anger:** vilka aktörer som får använda tjänsten, och vilka scopes och intyg den kräver.

## Tjänstekatalog och stödtjänster

**Komponent: Tjänstekatalog, engagemangsindex (EI), Logg, PU och andra stödtjänster.** Varje stödtjänst har egen IG och tjänstesida, till exempel [EI-on-FHIR](https://fhir.inera.se/ig/engagementindex/).

**Varje tjänste-IG anger:** vilka stödtjänster den nyttjar, och om den profilerar dem vidare eller refererar till dem som de är.

## Gemensamma API-mönster

**Komponent: Gemensamma API-mönster i en domängemensam bas-IG.** OperationOutcome för fel, sidindelning, referenser och prenumeration beskrivs en gång.

**Varje tjänste-IG anger:** hur tjänsten tillämpar dem. Mönstren ärvs in när specifikationen skrivs och bor i specifikationen, till exempel som sökparametrar i CapabilityStatement.

## Loggning och spårbarhet

**Komponent: Gemensam logg och korrelations-id**, till exempel med AuditEvent och Provenance. Provenance (ägarskap), meta (visning för patient) och logg profileras i [Inera PDL och SVOD](https://fhir.inera.se/ig/inera-pdl-svod/).

**Varje tjänste-IG anger:** vad som loggas för tjänstens ändamål, och hur patientens insyn i loggen fungerar.

## Prestanda och SLA:er

**Komponent: Plattformens SLA**, för APIM, index och federation.

**Varje tjänste-IG anger:** krav på svarstider och volymer, inklusive krav på producenternas svarstid.

## Spärr- och samtyckeskontroll

**Komponent: Spärr- och samtyckeskontroll**, i samspel med den nationella spärrfunktionen. Spärrkontrollen ligger utanför FHIR-IG:erna och beskrivs här.

**Varje tjänste-IG anger:** var filtreringen sker: hos konsumenten, hos producenten eller i plattformen.

## Övergången från SOAP till FHIR

**Komponent: APIM-adapter SOAP ↔ FHIR**, som gör parallell drift och senare avveckling av SOAP-kontrakten möjlig.

**Varje tjänste-IG anger:** tidplan och vilka tjänstekontrakt som avvecklas, i en migreringsguide för tjänsten. Till exempel mappar 1177-on-FHIR tjänstekontraktet GetCareManagers mot profilerna för fasta kontakter.

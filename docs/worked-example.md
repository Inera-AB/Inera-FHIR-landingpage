# Från SOAP till FHIR, steg för steg

Den här sidan förklarar hur Ineras FHIR-specifikationer hänger ihop genom att följa en enda uppgift hela vägen: en patients **fasta vårdkontakt**, som visas för invånaren i 1177.

I dag utbyts uppgiften med RIV-TA-kontraktet `GetCareManagers`. Nedan ser du var varje del av meddelandet hamnar i FHIR, vilken IG som beskriver den och vem som ansvarar för vad.

!!! tip "Läsanvisning"
    Läs sidan uppifrån och ned första gången. Varje avsnitt besvarar en fråga och slutar med **Att ta med sig**, det viktigaste att komma ihåg.

---

## 1. Varför tre skikt?

I RIV-TA beskriver ett tjänstekontrakt allt på en gång: det kliniska innehållet, personer och organisationer, reglerna för åtkomst och själva API:et. När samma information behövs i en annan tjänst kopieras kontraktet och ändras.

I FHIR delar Inera upp beskrivningen i skikt, så att varje del beskrivs **en gång** och återanvänds.

```mermaid
flowchart TB
    subgraph S["Tjänsteskikt"]
        S1["1177-on-FHIR"]
        S2["Formulärtjänsten"]
    end
    subgraph D["Klinisk domän"]
        D1["JoL-on-FHIR<br/>CareTeam, på sikt Condition, Observation …"]
    end
    subgraph C["Gemensamt"]
        C1["Inera Core<br/>Patient, Practitioner, PractitionerRole,<br/>Organization, HealthcareService"]
        C2["Inera PDL och SVOD<br/>Provenance, meta, logg"]
    end
    S1 -- "plockar de profiler som ska stödjas" --> D1
    S1 -- "påför hela eller delar av" --> C2
    S2 -- "refererar till" --> C1
    D1 -- "refererar till" --> C1
    C2 -- "refererar till" --> C1
```

| Skikt | Besvarar frågan | Exempel |
|---|---|---|
| **Tjänst** | Vad behöver jag bygga för att ansluta till *den här* tjänsten? | 1177-on-FHIR |
| **Klinisk domän** | Hur ser den kliniska informationen ut, och hur motsvarar den informationsmodellen? | JoL-on-FHIR |
| **Gemensamt: grunddata** | Hur beskriver vi patienter, personal och organisationer? | Inera Core |
| **Gemensamt: regelverksskikt** | Hur förmedlar vi det som PDL och SVOD kräver? | Inera PDL och SVOD |

Vissa saker finns inte i någon IG alls: federation, spärrkontroll och de andra [tvärgående komponenterna](cross-cutting.md). De beskrivs en gång på den här webbplatsen.

**Att ta med sig:** En tjänste-IG är tunn. Den plockar, påför och pekar. Det tunga arbetet görs en gång, i de gemensamma skikten.

---

## 2. Det kliniska innehållet: en CareTeam

En fast vårdkontakt är en *relation* mellan en patient och en namngiven personal. FHIR har ingen resurs som heter "fast kontakt", men `CareTeam` har precis det som behövs: ett `subject` (patienten) och en `participant` med en `role`.

JoL-on-FHIR profilerar `CareTeam` som **Fast kontakt** (`IneraCareManager`):

| Element | Betydelse | Exempel |
|---|---|---|
| `identifier` | Uppgiftens id | `a1b2c3` |
| `subject` | Patienten | personnummer 19121212-1212 |
| `category` | Att det är en fast kontakt och inte ett team | `fast-kontakt` |
| `participant.role` | Vilken typ av fast kontakt | fast vårdkontakt |
| `participant.member` | Personalen, i sin roll vid en enhet | → `PractitionerRole` |

!!! question "Varför inte PractitionerRole direkt?"
    `PractitionerRole` beskriver en persons roll i en *organisation*, men kan inte peka på en patient. `CareTeam` klarar båda. En `CareTeam` beskriver en fast kontakt, så en patient med tre fasta kontakter har tre.

**Att ta med sig:** JoL-on-FHIR beskriver *informationen*, inte hur en viss tjänst utbyter den. Alla tjänster som behöver fasta kontakter återanvänder samma profil.

---

## 3. Grunddata: vem och var

`CareTeam` pekar på personalen via en `PractitionerRole`, som i sin tur pekar på personen och enheten. De beskrivs en gång, i Inera Core.

```mermaid
flowchart LR
    CT["CareTeam<br/><i>Fast kontakt</i>"] -- subject --> P["Patient<br/><i>personnummer</i>"]
    CT -- participant.member --> PR["PractitionerRole<br/><i>befattning: Sjuksköterska</i>"]
    PR -- practitioner --> PRA["Practitioner<br/><i>Eva Svensson, HSA-id</i>"]
    PR -- organization --> O["Organization<br/><i>Vårdcentralen Solrosen, HSA-id</i>"]
    O -- partOf --> O2["Organization<br/><i>vårdgivare</i>"]
```

I RIV-TA upprepades personalens namn, befattning och enhet i varje `careManager`. I FHIR är de egna resurser som det refereras till.

**Att ta med sig:** JoL och 1177 definierar aldrig egna Patient eller Organization. De använder Inera Core, så att en patient ser likadan ut i alla tjänster.

---

## 4. Regelverksskiktet: följesedeln

Varje svar i RIV-TA har en `accessControlHeader`: vem som äger uppgiften och när den dokumenterades. Mottagaren behöver det för spärrkontroll och åtkomst.

I FHIR följer samma uppgifter med i en **Provenance** som pekar på uppgiften. Tänk på den som en följesedel som sitter på paketet.

```mermaid
flowchart LR
    PV["Provenance<br/><i>följesedel</i>"] -- target --> CT["CareTeam"]
    PV -- "agent (custodian).who" --> U["Vårdenhet<br/><i>HSA-id</i>"]
    PV -- "agent (custodian).onBehalfOf" --> G["Vårdgivare<br/><i>HSA-id</i>"]
```

=== "RIV-TA"

    ```xml
    <accessControlHeader>
      <accountableHealthcareProviderId>SE2321000016-0001</accountableHealthcareProviderId>
      <accountableCareUnitId>SE2321000016-VC123</accountableCareUnitId>
      <blockComparisonTime>20260115100000</blockComparisonTime>
      <approvedForPatient>true</approvedForPatient>
    </accessControlHeader>
    ```

=== "FHIR"

    ```json
    {
      "resourceType": "Provenance",
      "target": [{ "reference": "CareTeam/a1b2c3" }],
      "recorded": "2026-01-15T10:00:00+01:00",
      "agent": [{
        "type": { "coding": [{
          "system": "http://terminology.hl7.org/CodeSystem/provenance-participant-type",
          "code": "custodian" }] },
        "who": { "identifier": {
          "system": "urn:oid:1.2.752.29.4.19", "value": "SE2321000016-VC123" } },
        "onBehalfOf": { "identifier": {
          "system": "urn:oid:1.2.752.29.4.19", "value": "SE2321000016-0001" } }
      }]
    }
    ```

| RIV-TA | FHIR |
|---|---|
| `accountableCareUnitId` (vårdenhet där uppgiften dokumenterats) | `Provenance.agent.who` |
| `accountableHealthcareProviderId` (uppgiftsägande vårdgivare) | `Provenance.agent.onBehalfOf` |
| `blockComparisonTime` | `Provenance.recorded` |
| `approvedForPatient` = false | `meta.security` = `NOPAT` på uppgiften |
| `sourceSystemId` | `meta.source` = källsystemets `Endpoint` i tjänstekatalogen |

De två sista ligger inte i Provenance. De ligger i uppgiftens egen `meta`, eftersom de beskriver uppgiften själv:

```json
"meta": {
  "source": "[tjänstekatalogen]/Endpoint/[id]",
  "security": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "NOPAT" }]
}
```

**Att ta med sig:** Den kliniska profilen hålls ren. Allt som lagen kräver förmedlas av regelverksskiktet, som beskrivs en gång i Inera PDL och SVOD.

---

## 5. Frågan: en sökning

Konsumenten frågar varje producent efter patientens fasta kontakter, och deras följesedlar, i en enda sökning:

```
GET [base]/CareTeam?subject:identifier=http://electronichealth.se/identifier/personnummer|191212121212
    &category=fast-kontakt
    &_revinclude=Provenance:target
```

| Del | Vad den gör |
|---|---|
| `subject:identifier=…` | Hittar patienten på personnummer, så producenten behöver ingen Patient-resurs |
| `category=fast-kontakt` | Ger fasta kontakter, inte team |
| `_revinclude=Provenance:target` | Tar med följesedeln för varje uppgift |

Svaret är en `Bundle` med en `CareTeam` per fast kontakt, var och en följd av sin `Provenance`.

**Att ta med sig:** En fråga ger konsumenten både informationen och det som behövs för att hantera den lagligt.

---

## 6. Vem gör vad?

```mermaid
sequenceDiagram
    participant Inv as Invånare (1177)
    participant K as 1177 (konsument)
    participant I as Infrastruktur<br/>(index, federation)
    participant P as Vårdsystem (producent)
    Inv->>K: Visa mina fasta kontakter
    K->>I: Vilka producenter har information?
    I-->>K: Producent A, Producent B
    K->>P: GET CareTeam?…&_revinclude=Provenance:target<br/>(åtkomsttoken med syfte)
    Note over P: Spärrkontroll<br/>Syfte från token<br/>Loggning
    P-->>K: Bundle: CareTeam + Provenance
    Note over K: Döljer uppgifter märkta NOPAT
    K-->>Inv: Fasta kontakter
```

| Vem | Ansvarar för |
|---|---|
| **Producent** (den som lämnar ut) | Spärrkontroll, syftet med åtkomsten (hämtat från åtkomsttoken) och loggning. Lämnar följesedeln. |
| **Infrastruktur** | Federation och token. Aggregering över producenter, baserat på ett index. |
| **Konsument** (1177) | Att fråga med rätt token. Att inte visa uppgifter märkta `NOPAT` för invånaren. |

**Att ta med sig:** Spärrkontroll, syfte och loggning finns *inte* i resursen. De görs av den som lämnar ut informationen.

---

## 7. Var beskrivs vad?

| Jag vill veta … | Titta i |
|---|---|
| Hur en fast kontakt ser ut | [JoL-on-FHIR](https://fhir.inera.se/ig/jol-on-fhir/) |
| Hur Patient, Practitioner och Organization ser ut | [Inera Core](https://fhir.inera.se/ig/inera-core/) |
| Hur följesedeln, `meta` och loggen fungerar | [Inera PDL och SVOD](https://fhir.inera.se/ig/inera-pdl-svod/) |
| Vad 1177 kräver, sökningen och mappningen från `GetCareManagers` | [1177-on-FHIR](https://fhir.inera.se/ig/1177-on-fhir/) |
| Federation, spärrkontroll, API-mönster, SOAP ↔ FHIR | [Tvärgående komponenter](cross-cutting.md) |

---

## 8. Checklistor

??? example "Jag är producent och ska ansluta till 1177"
    - [ ] Returnera `CareTeam`-resurser enligt **Fast kontakt** i JoL-on-FHIR.
    - [ ] Referera till personal och enheter med Inera Core-profilerna, med HSA-id.
    - [ ] Stöd `subject:identifier`, `category` och `_revinclude=Provenance:target` på `CareTeam`.
    - [ ] Returnera en **Provenance** för varje uppgift: custodian = vårdenhet, onBehalfOf = vårdgivare, `recorded` = dokumentationstidpunkt.
    - [ ] Sätt `meta.source` till ditt `Endpoint` i tjänstekatalogen.
    - [ ] Sätt `meta.security` = `NOPAT` på uppgifter som inte får visas för invånaren.
    - [ ] Gör spärrkontroll, hämta syftet från åtkomsttoken och logga åtkomsten.
    - [ ] Validera dina resurser med HL7 FHIR Validator och IG-paketen.

??? example "Jag skriver en ny tjänste-IG"
    - [ ] Plocka de kliniska profiler som tjänsten stöder från domän-IG:n. Kopiera dem inte.
    - [ ] Referera till Inera Core för patienter, personal och organisationer.
    - [ ] Ange vilka delar av Inera PDL och SVOD som tjänsten tillämpar, och hur.
    - [ ] Mappa de tjänstekontrakt som tjänsten ersätter.
    - [ ] Ange tjänstens val och avvikelser för varje [tvärgående komponent](cross-cutting.md) och länka dit.
    - [ ] Publicera ett CapabilityStatement.

---

## Ordlista

| Begrepp | Betydelse |
|---|---|
| **Fast kontakt** | En namngiven personal med samordnande roll för en patient |
| **Följesedel** | Den `Provenance` som förmedlar ägarskap och dokumentationstidpunkt för en uppgift |
| **Custodian** | Agenttypen för informationsägaren i `Provenance` |
| **NOPAT** | Säkerhetsmärkning som betyder "får inte visas för invånaren" |
| **PDL** | Patientdatalagen |
| **SVOD** | Sammanhållen vård- och omsorgsdokumentation |
| **HSA-id** | Identitet för personal och enheter i den nationella katalogen HSA |
| **RIV-TA** | Ineras SOAP-baserade ramverk för tjänstekontrakt, som FHIR ersätter |

# From SOAP to FHIR, step by step

This page explains how Inera's FHIR specifications fit together by following one piece of information all the way: a patient's **fast vårdkontakt** (designated care contact), shown to the patient in 1177.

Today this information is exchanged with the RIV-TA service contract `GetCareManagers`. Below you will see where each part of that message ends up in FHIR, which IG describes it, and who is responsible for what.

!!! tip "Reading guide"
    Read the page top to bottom the first time. Each section answers one question and ends with **Key point**, the one thing to remember.

---

## 1. Why three layers?

In RIV-TA, one service contract describes everything at once: the clinical content, the people and organisations, the rules for access and the API itself. When the same information is needed by another service, the contract is copied and changed.

In FHIR, Inera splits the description into layers, so that each part is described **once** and reused.

```mermaid
flowchart TB
    subgraph S["Service layer"]
        S1["1177-on-FHIR"]
        S2["Formulärtjänsten"]
    end
    subgraph D["Clinical domain"]
        D1["JoL-on-FHIR<br/>CareTeam, later Condition, Observation …"]
    end
    subgraph C["Common"]
        C1["Inera Core<br/>Patient, Practitioner, PractitionerRole,<br/>Organization, HealthcareService"]
        C2["Inera PDL och SVOD<br/>Provenance, meta, log"]
    end
    S1 -- "picks the profiles it supports" --> D1
    S1 -- "applies all or parts of" --> C2
    S2 -- "refers to" --> C1
    D1 -- "refers to" --> C1
    C2 -- "refers to" --> C1
```

| Layer | Answers the question | Example |
|---|---|---|
| **Service** | What must I build to connect to *this* service? | 1177-on-FHIR |
| **Clinical domain** | What does the clinical information look like, and how does it map to the information model? | JoL-on-FHIR |
| **Common: base data** | How do we describe patients, staff and organisations? | Inera Core |
| **Common: regulatory layer** | How do we carry what PDL and SVOD require? | Inera PDL och SVOD |

Some things are not in any IG at all: federation, block control (spärrkontroll) and the other [cross-cutting components](cross-cutting.md). They are described once on this site.

**Key point:** A service IG is thin. It picks, applies and points. The heavy lifting is done once, in the shared layers.

---

## 2. The clinical content: a CareTeam

A fast vårdkontakt is a *relationship* between a patient and a named member of staff. FHIR has no resource called "designated contact", but `CareTeam` has exactly what is needed: a `subject` (the patient) and a `participant` with a `role`.

JoL-on-FHIR profiles `CareTeam` as **Fast kontakt** (`IneraCareManager`):

| Element | Meaning | Example |
|---|---|---|
| `identifier` | The record's id | `a1b2c3` |
| `subject` | The patient | personnummer 19121212-1212 |
| `category` | That this is a fast kontakt, not a team | `fast-kontakt` |
| `participant.role` | Which kind of fast kontakt | fast vårdkontakt |
| `participant.member` | The member of staff, in their role at a unit | → `PractitionerRole` |

!!! question "Why not PractitionerRole directly?"
    `PractitionerRole` describes a person's role in an *organisation*, but it cannot point to a patient. `CareTeam` can do both. One `CareTeam` describes one fast kontakt; a patient with three has three.

**Key point:** JoL-on-FHIR describes the *information*, not how any service exchanges it. Any service that needs fasta kontakter reuses the same profile.

---

## 3. The base data: who and where

The `CareTeam` points to the member of staff through a `PractitionerRole`, which in turn points to the person and the unit. These are described once, in Inera Core.

```mermaid
flowchart LR
    CT["CareTeam<br/><i>Fast kontakt</i>"] -- subject --> P["Patient<br/><i>personnummer</i>"]
    CT -- participant.member --> PR["PractitionerRole<br/><i>position: Sjuksköterska</i>"]
    PR -- practitioner --> PRA["Practitioner<br/><i>Eva Svensson, HSA-id</i>"]
    PR -- organization --> O["Organization<br/><i>Vårdcentralen Solrosen, HSA-id</i>"]
    O -- partOf --> O2["Organization<br/><i>care provider</i>"]
```

In RIV-TA, the staff member's name, position and unit were repeated inside every `careManager`. In FHIR, they are separate resources that are referenced.

**Key point:** JoL and 1177 never define their own Patient or Organization. They use Inera Core, so a patient looks the same in every service.

---

## 4. The regulatory layer: the delivery note

Every response in RIV-TA carries an `accessControlHeader`: who owns the information and when it was documented. The receiver needs it for block control and access.

In FHIR, the same information travels in a **Provenance** that points to the record. Think of it as a delivery note (*följesedel*) attached to the parcel.

```mermaid
flowchart LR
    PV["Provenance<br/><i>delivery note</i>"] -- target --> CT["CareTeam"]
    PV -- "agent (custodian).who" --> U["Care unit<br/><i>HSA-id</i>"]
    PV -- "agent (custodian).onBehalfOf" --> G["Care provider<br/><i>HSA-id</i>"]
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
| `accountableCareUnitId` (unit where it was documented) | `Provenance.agent.who` |
| `accountableHealthcareProviderId` (owning care provider) | `Provenance.agent.onBehalfOf` |
| `blockComparisonTime` | `Provenance.recorded` |
| `approvedForPatient` = false | `meta.security` = `NOPAT` on the record |
| `sourceSystemId` | `meta.source` = the source system's `Endpoint` in the service catalogue |

The last two are not in the Provenance. They sit in the record's own `meta`, because they describe the record itself:

```json
"meta": {
  "source": "[service catalogue]/Endpoint/[id]",
  "security": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "NOPAT" }]
}
```

**Key point:** The clinical profile stays clean. Everything the law requires is carried by the regulatory layer, described once in Inera PDL och SVOD.

---

## 5. The request: one search

The consumer asks each producer for the patient's fasta kontakter, and their delivery notes, in a single search:

```
GET [base]/CareTeam?subject:identifier=http://electronichealth.se/identifier/personnummer|191212121212
    &category=fast-kontakt
    &_revinclude=Provenance:target
```

| Part | What it does |
|---|---|
| `subject:identifier=…` | Finds the patient by personnummer, so the producer does not need a Patient resource |
| `category=fast-kontakt` | Returns fasta kontakter, not teams |
| `_revinclude=Provenance:target` | Includes the delivery note for each record |

The answer is a `Bundle` with one `CareTeam` per fast kontakt, each followed by its `Provenance`.

**Key point:** One request gives the consumer both the information and what it needs to handle it lawfully.

---

## 6. Who does what?

```mermaid
sequenceDiagram
    participant Inv as Patient (1177)
    participant K as 1177 (consumer)
    participant I as Infrastructure<br/>(index, federation)
    participant P as Care system (producer)
    Inv->>K: Show my fasta kontakter
    K->>I: Which producers have information?
    I-->>K: Producer A, Producer B
    K->>P: GET CareTeam?…&_revinclude=Provenance:target<br/>(access token with purpose)
    Note over P: Block control<br/>Purpose from token<br/>Logging
    P-->>K: Bundle: CareTeam + Provenance
    Note over K: Hide records marked NOPAT
    K-->>Inv: Fasta kontakter
```

| Who | Is responsible for |
|---|---|
| **Producer** (the one who discloses) | Block control, the purpose of access (taken from the access token) and logging. Returns the delivery note. |
| **Infrastructure** | Federation and tokens. Aggregation across producers, based on an index. |
| **Consumer** (1177) | Asking with the right token. Not showing records marked `NOPAT` to the patient. |

**Key point:** Block control, purpose and logging are *not* in the resource. They are done by the one who discloses the information.

---

## 7. Where is each thing described?

| I want to know … | Look in |
|---|---|
| What a fast kontakt looks like | [JoL-on-FHIR](https://fhir.inera.se/ig/jol-on-fhir/) |
| How Patient, Practitioner and Organization look | [Inera Core](https://fhir.inera.se/ig/inera-core/) |
| How the delivery note, `meta` and the log work | [Inera PDL och SVOD](https://fhir.inera.se/ig/inera-pdl-svod/) |
| What 1177 requires, the search, and the mapping from `GetCareManagers` | [1177-on-FHIR](https://fhir.inera.se/ig/1177-on-fhir/) |
| Federation, block control, API patterns, SOAP ↔ FHIR | [Cross-cutting components](cross-cutting.md) |

---

## 8. Checklists

??? example "I am a producer connecting to 1177"
    - [ ] Return `CareTeam` resources that conform to **Fast kontakt** in JoL-on-FHIR.
    - [ ] Reference staff and units with the Inera Core profiles, with HSA-id.
    - [ ] Support `subject:identifier`, `category` and `_revinclude=Provenance:target` on `CareTeam`.
    - [ ] Return a **Provenance** for each record: custodian = care unit, onBehalfOf = care provider, `recorded` = time of documentation.
    - [ ] Set `meta.source` to your `Endpoint` in the service catalogue.
    - [ ] Set `meta.security` = `NOPAT` on records that must not be shown to the patient.
    - [ ] Do block control, take the purpose from the access token, and log the access.
    - [ ] Validate your resources with the HL7 FHIR Validator and the IG packages.

??? example "I am writing a new service IG"
    - [ ] Pick the clinical profiles the service supports from the domain IG. Do not copy them.
    - [ ] Refer to Inera Core for patients, staff and organisations.
    - [ ] State which parts of Inera PDL och SVOD the service applies, and how.
    - [ ] Map the service contracts the service replaces.
    - [ ] For each [cross-cutting component](cross-cutting.md), state the service's choices and deviations and link to it.
    - [ ] Publish a CapabilityStatement.

---

## Glossary

| Term | Meaning |
|---|---|
| **Fast kontakt** | A named member of staff with a coordinating role for a patient |
| **Följesedel** (delivery note) | The `Provenance` that carries ownership and time of documentation for a record |
| **Custodian** | The agent type for the information owner in `Provenance` |
| **NOPAT** | Security label meaning "not to be shown to the patient" |
| **PDL** | Patientdatalagen, the Swedish Patient Data Act |
| **SVOD** | Sammanhållen vård- och omsorgsdokumentation, shared care documentation |
| **HSA-id** | Identifier for staff and units in the national catalogue HSA |
| **RIV-TA** | Inera's SOAP-based service contract framework, which FHIR is replacing |

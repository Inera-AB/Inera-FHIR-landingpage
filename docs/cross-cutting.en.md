# Cross-cutting components

Some questions are the same for every Inera service that moves from SOAP/RIV-TA to REST/FHIR. Each of them is answered once, by a common component with its own IG or page. A service IG does not repeat the component. It states its own choices and deviations and links here.

> **Principle:** The component is described once, with its own IG and service page. The service states its choices and deviations and links there.

!!! note "Draft for discussion"
    This page describes the principle and the division of responsibility. Details for each component will be added as they are decided.

## Overview

| Question | Described once in the component | Described explicitly per service |
|---|---|---|
| [Authentication and federated trust](#authentication-and-federated-trust) | **Federation and token service**: trust framework, common to all services | **Actors and permissions**: which scopes and assertions the service requires |
| [Aggregation, central index, subscription and common patterns](#service-catalogue-and-support-services) | **Service catalogue, EI, Log, PU and other support services**: own IGs and service pages | **What the service uses**: profiling or reference |
| [Error handling, paging, general search and references](#common-api-patterns) | **Common API patterns in a domain-wide base IG**: OperationOutcome, paging, references, subscription | **The service's application**: inherited when the spec is written, lives in the spec, e.g. search parameters |
| [Logging and traceability](#logging-and-traceability) | **Common log and correlation id**, e.g. AuditEvent and Provenance | **What is logged for the service's purpose**: the patient's access to the log |
| [Performance and SLAs](#performance-and-slas) | **The platform's SLA**: APIM, index and federation | **Response times and volumes**: requirements on producers' response times |
| [Blocks and filtering](#block-and-consent-control) | **Block and consent control**: interplay with the national block function | **Where filtering happens**: consumer, producer or platform |
| [Support for the transition](#transition-from-soap-to-fhir) | **APIM adapter SOAP ↔ FHIR**: parallel operation and decommissioning | **Timeline and contracts being decommissioned**: migration guide for the service |

In the service IG, the right-hand column is described in the IG itself: profiles, mapping, requirements and CapabilityStatement.

## Authentication and federated trust

**Component: Federation and token service.** One trust framework, common to all services. Federation lies outside the FHIR IGs and is described here.

**Each service IG states:** which actors may use the service, and which scopes and assertions it requires.

## Service catalogue and support services

**Component: Service catalogue, engagement index (EI), Log, PU and other support services.** Each support service has its own IG and service page, for example [EI-on-FHIR](https://fhir.inera.se/ig/engagementindex/).

**Each service IG states:** which support services it uses, and whether it profiles them further or references them as they are.

## Common API patterns

**Component: Common API patterns in a domain-wide base IG.** OperationOutcome for errors, paging, references and subscription are described once.

**Each service IG states:** how the service applies them. The patterns are inherited when the specification is written and live in the specification, for example as search parameters in the CapabilityStatement.

## Logging and traceability

**Component: Common log and correlation id**, for example with AuditEvent and Provenance. Provenance (ownership), meta (display to the patient) and log are profiled in [Inera PDL och SVOD](https://fhir.inera.se/ig/inera-pdl-svod/).

**Each service IG states:** what is logged for the service's purpose, and how the patient's access to the log works.

## Performance and SLAs

**Component: The platform's SLA**, covering APIM, the index and federation.

**Each service IG states:** required response times and volumes, including requirements on producers' response times.

## Block and consent control

**Component: Block and consent control (spärr- och samtyckeskontroll)**, in interplay with the national block function. Block control lies outside the FHIR IGs and is described here.

**Each service IG states:** where filtering happens: at the consumer, at the producer or in the platform.

## Transition from SOAP to FHIR

**Component: APIM adapter SOAP ↔ FHIR**, which allows parallel operation and later decommissioning of the SOAP contracts.

**Each service IG states:** its timeline and which service contracts are decommissioned, in a migration guide for the service. For example, 1177-on-FHIR maps the service contract GetCareManagers to the profiles for fasta kontakter.

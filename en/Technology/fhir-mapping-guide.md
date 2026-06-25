# OpenMRS O3 to FHIR R4 Resource Mapping Guide

To accelerate structural migration away from legacy, undocumented REST endpoints to modern, standardized FHIR specifications (O3-4333).

## Direct Object Equivalencies

| OpenMRS Core | FHIR R4 Core | Status | Notes |
| :--- | :--- | :--- | :--- |
| Patient | `fhir.Patient` | Stable | Direct demographic link. |
| Encounter | `fhir.Encounter` | Stable | Captures distinct operational interactions. |
| Obs | `fhir.Observation` | Stable | Connects vitals and laboratory results. |

## Structural Mappings

* **Visits**: OpenMRS `Visit` objects carry no direct naming equivalent in the FHIR R4 schema. Developers must wrap and represent these administrative data wrappers as an overarching `fhir.Encounter` context.
* **REST Fallbacks**: If an implementation target lacks explicit FHIR coverage or requires custom localized metadata hooks, default to native OpenMRS backend REST modules.

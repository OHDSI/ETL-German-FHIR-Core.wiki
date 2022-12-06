# Consent Mapping

![fhir-to-omop-Consent](https://user-images.githubusercontent.com/111486373/205891716-2bc2895d-6dec-4090-be8a-d0fb2e2abda5.jpg)

:information_source: This mapping is only for Consent FHIR resource for `Resuscitation status`

## Consent to OBSERVATION

| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: |:------: |:------: |------ |
| | | observation_id | :heavy_check_mark: | This id is generated for each condition resource automatically. |
| patient.reference or <br> patient.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |observation_concept_id| :heavy_check_mark: | default value: 4127294 (Resuscitation status) |
|dateTime  |  :heavy_check_mark: |observation_date |:heavy_check_mark:| |
|dateTime | :heavy_check_mark:  |observation_datetime|| |
|   |  |observation_type_concept_id| :heavy_check_mark: |  default value: 32817 (EHR) |
| | | :x: value_as_number | | |
| | |  value_as_string | |Code from observation_source_value |
| | | :x: value_as_concept_id | | |
| | |  :x: qualifier_concept_id | | |
| | | :x: unit_concept_id | | |
| | | :x: provider_id | | |
|  | | :x:visit_occurrence_id | |  |
| | | :x: visit_detail_id| | |
| provision.code.coding.code | :heavy_check_mark: |observation_source_value || If the value of __observation_source_value__ has a value of `unkonown`, the FHIR resource will be skipped|
| | |observation_source_concept_id| | Code from observation_source_value  <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = observation_source_value  |
| | | :x: unit_source_value | | |
|  | |:x: qualifier_source_value | | |
| id | | fhir_logical_id | |prefix "dir-"|
| identifier.value| | fhir_identifier | |prefix "dir-" |

## Example
### Input Consent Resource

```json
{
    "resourceType": "Consent",
    "id": "e1c90e84-aa7b-4999-8036-27f88dd7b60e",
    "meta": {
        "profile":  [
            "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/do-not-resuscitate-order"
        ]
    },
    "status": "active",
    "scope": {
        "coding":  [
            {
                "system": "http://terminology.hl7.org/CodeSystem/consentscope",
                "code": "adr",
                "display": "Advanced Care Directive"
            }
        ]
    },
    "category":  [
        {
            "coding":  [
                {
                    "system": "http://terminology.hl7.org/CodeSystem/consentcategorycodes",
                    "code": "dnr",
                    "display": "Do Not Resuscitate"
                }
            ]
        }
    ],
    "patient": {
        "reference": "Patient/c786ac3c-0579-4aa2-adda-db784b214ad6"
    },
    "dateTime": "2021-09-01",
    "policy":  [
        {
            "uri": "https://www.aerzteblatt.de/archiv/65440/DNR-Anordnungen-Das-fehlende-Bindeglied"
        }
    ],
    "provision": {
        "code":  [
            {
                "coding":  [
                    {
                        "system": "http://snomed.info/sct",
                        "code": "304252001",
                        "display": "For resuscitation"
                    }
                ]
            }
        ]
    }
}
```

### Output OMOP table
+ OBSERVATION

|observation_id|person_id|observation_concept_id|observation_date|observation_datetime|observation_type_concept_id|value_as_number|value_as_string|value_as_concept_id|qualifier_concept_id|unit_concept_id|provider_id|visit_occurrence_id|visit_detail_id|observation_source_value|observation_source_concept_id|unit_source_value|qualifier_source_value|fhir_logical_id|fhir_identifier | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|1|2|3009854|2021-09-01|2021-09-01 00:00:00|32817||304252001|||||||304252001|4126324|||cons-e1c90e84-aa7b-4999-8036-27f88dd7b60e||

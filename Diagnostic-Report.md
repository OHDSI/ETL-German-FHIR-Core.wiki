# Diagnostic Report Mapping

![fhir-to-omop-DiagnosticReport](https://user-images.githubusercontent.com/111486373/205891297-5e82a383-e747-463c-97bf-85375a07ab31.png)

:information_source: The Diagnostic Report can be written to one of OMOP tables, namely MEASUREMENT, OBSERVATION and PROCEDURE_OCCURRENCE, due to the different domains of LOINC code in CONCEPT table.

## Diagnostic Report to MEASUREMENT

| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: |:------: |:------: |------ |
| | | measurement_id | :heavy_check_mark: | This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| code.coding.code| :heavy_check_mark:|measurement_concept_id| :heavy_check_mark: | CONCEPT.concept_id WHERE CONCEPT.concept_code = <code.coding.code> |
|effectiveDateTime.value or <br> effectivePeriod.start | (effective) :heavy_check_mark: |measurement_date |:heavy_check_mark:| |
|effectiveDateTime.value or <br> effectivePeriod.start | (effective) :heavy_check_mark:  |measurement_datetime|| |
| | | :x: measurement_time | | |
|  category.coding.code |  |measurement_type_concept_id| :heavy_check_mark: | Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is **Diag.Rep Category**. <br> If no mapping available, default value will be used: 32817 (EHR) |
| | |  operator_concept_id | | If the value of __measurement_source_value__ has a pattern like `118247008:{363713009=263654008,42752001=840539006}`, the value after `363713009=` will be used <br> example: CONCEPT.concept_id WHERE CONCEPT.concept_code = 263654008 |
| | | :x: value_as_number | | |
| | | :x: value_as_concept_id | | |
| | | :x: unit_concept_id | | |
| | | :x: range_low | | |
| | | :x: range_high | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| conclusionCode.coding.code | :heavy_check_mark: |measurement_source_value || If the value of __measurement_source_value__ has a pattern like `118247008:{363713009=263654008,42752001=840539006}`, the value of `118247008` will be used|
| | |measurement_source_concept_id| | SNOMED-code from measurement_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = measurement_source_value |
| | | :x: unit_source_value | | |
|  | | value_source_value | | SNOMED-code from measurement_source_value |
| id | | fhir_logical_id | |prefix "dir-"|
| identifier.value| | fhir_identifier | |prefix "dir-" |

## Diagnostic Report to OBSERVATION

| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: |:------: |:------: |------ |
| | | observation_id | :heavy_check_mark: | This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| code.coding.code| :heavy_check_mark:|observation_concept_id| :heavy_check_mark: | CONCEPT.concept_id WHERE CONCEPT.concept_code = <code.coding.code> |
|effectiveDateTime.value or <br> effectivePeriod.start | (effective) :heavy_check_mark: |observation_date |:heavy_check_mark:| |
|effectiveDateTime.value or <br> effectivePeriod.start | (effective) :heavy_check_mark:  |observation_datetime|| |
|  category.coding.code |  |observation_type_concept_id| :heavy_check_mark: | Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is **Diag.Rep Category**. <br> If no mapping available, default value will be used: 32817 (EHR) |
| | | :x: value_as_number | | |
| | |  value_as_string | |SNOMED-code from observation_source_value |
| | | :x: value_as_concept_id | | |
| | |  qualifier_concept_id | | SNOMED-code from __qualifier_source_value__ <br>  CONCEPT.concept_id WHERE CONCEPT.concept_code = qualifier_source_value|
| | | :x: unit_concept_id | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| conclusionCode.coding.code | :heavy_check_mark: |observation_source_value || If the value of __observation_source_value__ has a pattern like `118247008:{363713009=263654008,42752001=840539006}`, the value of `118247008` will be used|
| | |observation_source_concept_id| | SNOMED-code from observation_source_value  <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = observation_source_value |
| | | :x: unit_source_value | | |
|  | | qualifier_source_value | | If the value of __observation_source_value__ has a pattern like `118247008:{363713009=263654008,42752001=840539006}`, the value after `363713009=` will be used |
| id | | fhir_logical_id | |prefix "dir-"|
| identifier.value| | fhir_identifier | |prefix "dir-" |

## Diagnostic Report to PROCEDURE_OCCURRENCE

| FHIR |FHIR - required | OMOP | OMOP - required | Comments |
|:------: |:------: |:------: |:------: |------ |
| | | procedure_occurrence_id| :heavy_check_mark: |This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |procedure_concept_id| :heavy_check_mark: | CONCEPT.concept_id WHERE CONCEPT.concept_code = <code.coding.code> |
|effectiveDateTime.value or <br> effectivePeriod.start or <br> issued| (effective) :heavy_check_mark: |procedure_date| :heavy_check_mark: | |
|effectiveDateTime.value or <br> effectivePeriod.start or <br> issued| (effective) :heavy_check_mark: |procedure_datetime| | |
| category.coding.code| |procedure_type_concept_id| :heavy_check_mark: |Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is **Diag.Rep Category**. <br> If no mapping available, default value will be used: 32817 (EHR) |
|  | | modifier_concept_id | | SNOMED-code from __modifier_source_value__ <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = modifier_source_value |
| | | :x: quantity | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| conclusionCode.coding | :heavy_check_mark: |procedure_source_value| | If the value of __procedure_source_value__ has a pattern like `118247008:{363713009=263654008,42752001=840539006}`, the value of `118247008` will be used |
| | |procedure_source_concept_id| | Code from procedure_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = procedure_source_value|
|  | | modifier_source_value | | If the value of __procedure_source_value__ has a pattern like `118247008:{363713009=263654008,42752001=840539006}`, the value after `363713009=` will be used  |
| id | | fhir_logical_id | |prefix "dir-"|
| identifier.value| | fhir_identifier | |prefix "dir-" |

## Example
### Input Diagnostic Report Resource

```json
{
    "resourceType": "DiagnosticReport",
    "id": "ef35ac3c-da77-42d1-8d6b-284564adad43",
    "meta": {
        "profile":  [
            "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/diagnostic-report-radiology"
        ]
    },
    "status": "final",
    "category":  [
        {
            "coding":  [
                {
                    "system": "http://loinc.org",
                    "code": "18726-0",
                    "display": "Radiology studies (set)"
                },
                {
                    "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
                    "code": "RAD",
                    "display": "Radiology"
                }
            ]
        }
    ],
    "code": {
        "coding":  [
            {
                "system": "http://loinc.org",
                "code": "18748-4",
                "display": "Diagnostic imaging study"
            }
        ]
    },
    "subject": {
        "reference": "Patient/c786ac3c-0579-4aa2-adda-db784b214ad6"
    },
    "effectiveDateTime": "2020-09-30",
    "conclusion": "COVID-19-typischer Befund",
    "conclusionCode":  [
        {
            "coding":  [
                {
                    "system": "http://snomed.info/sct",
                    "code": "118247008:{363713009=263654008,42752001=840539006}",
                    "display": "|Radiologic finding (finding)|:{|Has interpretation (attribute)|=|Abnormal (qualifier value)|,|Due to (attribute)|=|Disease caused by severe acute respiratory syndrome coronavirus 2 (disorder)|}"
                }
            ]
        }
    ]
}
```

### Output OMOP table
+ OBSERVATION

|observation_id|person_id|observation_concept_id|observation_date|observation_datetime|observation_type_concept_id|value_as_number|value_as_string|value_as_concept_id|qualifier_concept_id|unit_concept_id|provider_id|visit_occurrence_id|visit_detail_id|observation_source_value|observation_source_concept_id|unit_source_value|qualifier_source_value|fhir_logical_id|fhir_identifier | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|1|2|3009854|2020-09-30|2020-09-30 00:00:00|32841||118247008:{363713009=263654008,42752001=840539006}||4135493|||||118247008:{363713009=263654008,42752001=840539006}|4041437||263654008|dir-ef35ac3c-da77-42d1-8d6b-284564adad43||

# Procedure Mapping

![fhir-to-omop-Procedure](https://user-images.githubusercontent.com/111486373/205888741-52c75265-8994-4d93-bda6-69d2240c5fda.jpg)

## Procedure to PROCEDURE_OCCURRENCE
| FHIR | FHIR - required | OMOP | OMOP - required |Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | procedure_occurrence_id | :heavy_check_mark: | This id is generated for each procedure resource automatically. | 
| subject.reference or <br> subject.identifier.value |:heavy_check_mark: | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. | 
| | | procedure_concept_id | :heavy_check_mark: | CONCEPT.concept_id WHERE CONCEPT.concept_code = procedure_source_value <br> for DICOM-code: Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is **Procedure DICOM**.|
| performedDateTime.value or <br> performedPeriod.start or <br> performedPeriod.end | (performed) :heavy_check_mark: | procedure_date | :heavy_check_mark: | |
| performedDateTime.value or <br> performedPeriod.start or <br> performedPeriod.end | (performed) :heavy_check_mark: | procedure_datetime |  | |
| | | procedure_type_concept_id | :heavy_check_mark: |default value: 32817 (EHR) |
| code.coding.(ops).extension.valueCoding.code oder <br> bodySite.coding.code | | modifier_concept_id | | value: R/85421007 → concept_id: 4310553 <br> value: L/31156008 → concept_id: 4149748 <br> value: 'B' → concept_id: 0 <br> value not mappable → concept_id: 0 |
| | | :x: quantity| | |
| | | :x: provider_id| | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| code.coding.code | :heavy_check_mark: | procedure_source_value | | OPS-code <br> SNOMED-code <br> DICOM-code |
| | | procedure_source_concept_id | |  CONCEPT.concept_id WHERE CONCEPT.concept_code = procedure_source_value <br> for DICOM-code: Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is **Procedure DICOM**. |
| code.coding.(ops).extension.valueCoding.code or <br> bodySite.coding.code | | modifier_source_value | | Extension WHERE url = "http://fhir.de/StructureDefinition/seitenlokalisation" |
| id | | fhir_logical_id| | prefix "pro-"|
| identifier.value | | fhir_identifier | | prefix "pro-"|

## Procedure to DEVICE_EXPOSURE
:information_source: The information from `Procedure.usedCode` is mapped to DEVICE_EXPOSURE in OMOP CDM.

:information_source: Procedure and its device(s) are linked in FACT_RELATIONSHIP table in OMOP CDM.

| FHIR | FHIR - required | OMOP | OMOP - required |Comments |
| :------: | :------: | :------: | :------: | ------ |
|||device_exposure_id|:heavy_check_mark:|This id is generated for each procedure resource automatically.|
|subject.reference or <br> subject.identifier.value|:heavy_check_mark:|person_id|:heavy_check_mark:|The patient reference is used to search for the person_id in PERSON.|
|||device_concept_id|:heavy_check_mark:|Code from **device_source_value** <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = device_source_value|
|performedDateTime.value or <br> performedPeriod.start|(performed) :heavy_check_mark:|device_exposure_start_date|:heavy_check_mark:||
|performedDateTime.value or <br> performedPeriod.start|(performed) :heavy_check_mark:|device_exposure_start_datetime|||
|performedDateTime.value or <br>  performedPeriod.end|(performed) :heavy_check_mark:|device_exposure_end_date|||
|performedDateTime.value or <br>  performedPeriod.end|(performed) :heavy_check_mark:|device_exposure_end_datetime|||
|||device_type_concept_id|:heavy_check_mark:|default value: 32817 (EHR)|
|||:x:unique_device_id|||
|||:x:quantity|||
|||:x:provider_id|||
|encounter.reference or <br> encounter.identifier.value||visit_occurrence_id||The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE.|
|||:x:visit_detail_id|||
|usedCode.coding.code||device_source_value|||
|||device_source_concept_id||Code from **device_source_value** <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = device_source_value|
| id | | fhir_logical_id| | prefix "pro-"|
| identifier.value | | fhir_identifier | | prefix "pro-"|

## Example
### Input Procedure Resource

```json
{
    "resourceType": "Procedure",
    "id": "ea6f5a49-ffc2-4b32-83e8-fcf82bc9abc2",
    "meta": {
        "profile":  [
            "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/respiratory-therapies"
        ]
    },
    "status": "in-progress",
    "category": {
        "coding":  [
            {
                "system": "http://snomed.info/sct",
                "code": "277132007",
                "display": "Therapeutic procedure (procedure)"
            }
        ]
    },
    "code": {
        "coding":  [
            {
                "system": "http://snomed.info/sct",
                "code": "80146002",
                "display": "Excision of appendix (procedure)"
            },
            {
                "system": "http://fhir.de/CodeSystem/dimdi/ops",
                "version": "2020",
                "code": "5-470",
                "display": "Appendektomie"
            }
        ]
    },
    "subject": {
        "reference": "Patient/c786ac3c-0579-4aa2-adda-db784b214ad6"
    },
    "performedDateTime": "2020-04-23",
    "usedCode":  [
        {
            "coding":  [
                {
                    "system": "http://snomed.info/sct",
                    "code": "426854004",
                    "display": "High flow oxygen nasal cannula (physical object)"
                }
            ]
        }
    ]
}
```

### Output OMOP table
+ PROCEDURE_OCCURRENCE

|procedure_occurrence_id|person_id|procedure_concept_id|procedure_date|procedure_datetime|procedure_type_concept_id|modifier_concept_id|quantity|provider_id|visit_occurrence_id|visit_detail_id|procedure_source_value|procedure_source_concept_id|modifier_source_value|fhir_logical_id|fhir_identifier |
| -- | -- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |
| 1 | 1 | 3286004|2020-04-23 | 2020-04-23 00:00:00 |32817 | |||| | 5-470| 42779146| pro-ea6f5a49-ffc2-4b32-83e8-fcf82bc9abc2 | |

+ DEVICE_EXPOSURE

| device_exposure_id|person_id|device_concept_id|device_exposure_start_date|device_exposure_start_datetime|device_exposure_end_date|device_exposure_end_datetime|device_type_concept_id|unique_device_id|quantity|provider_id|visit_occurrence_id|visit_detail_id|device_source_value|device_source_concept_id |fhir_logical_id|fhir_identifier |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|1|1|4139525|2020-04-23|2020-04-23 00:00:00|||32817||||||426854004|4139525|pro-ea6f5a49-ffc2-4b32-83e8-fcf82bc9abc2||

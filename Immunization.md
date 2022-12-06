# Immunization Mapping

![fhir-to-omop-Immunization](https://user-images.githubusercontent.com/111486373/205889430-f9368930-5984-48ee-9f40-4a8471e36301.jpg)

## Immunization to DRUG_EXPOSURE

| FHIR | FHIR - required | OMOP | OMOP - required |Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | drug_exposure_id | :heavy_check_mark: | This id is generated for each MedicationAdministration resource automatically. |
| patient.reference or <br> patient.identifier.value | | person_id | :heavy_check_mark: |The patient reference is used to search for the person_id in PERSON. |
| | | drug_concept_id | :heavy_check_mark: | SNOMED-code or ATC-code from drug_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = drug_source_value <br> not mappable: 0 |
| occurrenceDateTime.value | :heavy_check_mark: | drug_exposure_start_date | :heavy_check_mark: | |
| occurrenceDateTime.value |  :heavy_check_mark: | drug_exposure_start_datetime | | |
| occurrenceDateTime.value | :heavy_check_mark: | drug_exposure_end_date | :heavy_check_mark:| If end date in FHIR resource is NULL, the start date is used |
| occurrenceDateTime.value |:heavy_check_mark: | drug_exposure_end_datetime | | |
| | | :x: verbatim_end_date| | |
| | | drug_type_concept_id | :heavy_check_mark: | default value: 32817(EHR) |
| | | :x: stop_reason| | |
| | | :x: refills| | |
| doseQuantity.value | | quantity | | |
| | | :x: days_supply| | |
| | | :x: sig| | |
| | | :x: route_concept_id| | |
| | | :x: lot_number| | |
| | | :x: provider_id| | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | |:x: visit_detail_id | | |
| vaccineCode.coding.code | | drug_source_value | | Vaccine-Code presented using SNOMED CT or ATC-Code.|
| | | drug_source_concept_id | | SNOMED-code from drug_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = drug_source_value <br> not mappable: 0 |
| route.coding.code or <br> route.text | | route_source_value | | |
| doseQuantity.unit | | dose_unit_source_value | | |
| id | | fhir_logical_id | | prefix "imm-"|
| identifier.value | | fhir_identifier | | prefix "imm-"|

## Example
### Input Immunization Resource

```json
{
    "resourceType": "Immunization",
    "id": "c17f192c-f765-4729-818a-4ee55be5c87b",
    "meta": {
        "profile":  [
            "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/immunization"
        ]
    },
    "status": "completed",
    "vaccineCode": {
        "coding":  [
            {
                "system": "http://snomed.info/sct",
                "code": "1119349007",
                "display": "Vaccine product containing only Severe acute respiratory syndrome coronavirus 2 messenger ribonucleic acid (medicinal product)"
            }
        ]
    },
    "patient": {
        "reference": "Patient/21acfc9c-1fd6-43e6-a8fe-c6b6341b0fab"
    },
    "occurrenceDateTime": "2020-12-27",
    "protocolApplied":  [
        {
            "targetDisease":  [
                {
                    "coding":  [
                        {
                            "system": "http://snomed.info/sct",
                            "code": "840539006",
                            "display": "Disease caused by Severe acute respiratory syndrome coronavirus 2 (disorder)"
                        }
                    ]
                }
            ],
            "_doseNumberString": {
                "extension":  [
                    {
                        "url": "http://hl7.org/fhir/StructureDefinition/data-absent-reason",
                        "valueCode": "unknown"
                    }
                ]
            }
        }
    ]
}
```

### Output OMOP table
+ DRUG_EXPOSURE

| drug_exposure_id | person_id | drug_concept_id | drug_exposure_start_date | drug_exposure_start_datetime | drug_exposure_end_date | drug_exposure_end_datetime | verbatim_end_date | drug_type_concept_id | stop_reason | refills | quantity | days_supply | sig | route_concept_id | lot_number | provider_id | visit_occurrence_id | visit_detail_id | drug_source_value | drug_source_concept_id | route_source_value | dose_unit_source_value | fhir_logical_id | fhir_identifier |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|1|1|600591|2020-12-27|2020-12-27 00:00:00|2020-12-27| ||32817| | | | | || ||||||||imm-c17f192c-f765-4729-818a-4ee55be5c87b||

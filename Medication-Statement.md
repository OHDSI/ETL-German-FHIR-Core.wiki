# MedicationStatement Mapping

![fhir-to-omop-MedicationStatement](https://user-images.githubusercontent.com/111486373/205886264-61297cef-be95-4356-b0bc-26f7588d140f.png)

+ The clinical data of a MedicationStatement resource will be transferred into DRUG_EXPOSURE table.

## MedicationStatement to DRUG_EXPOSURE
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | drug_exposure_id | :heavy_check_mark: | This id is generated for each MedicationStatement resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id |:heavy_check_mark:| The patient reference is used to search for the person_id in PERSON. |
| | | drug_concept_id | :heavy_check_mark: |ATC-code from drug_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = drug_source_value <br> not mappable: 0 |
| effectiveDateTime.value or <br> effectivePeriod.start or <br> dateAsserted | (effective) :heavy_check_mark: | drug_exposure_start_date | :heavy_check_mark: | |
| effectiveDateTime.value or <br> effectivePeriod.start or <br> dateAsserted | (effective) :heavy_check_mark: | drug_exposure_start_datetime | | |
| effectivePeriod.end | | drug_exposure_end_date | :heavy_check_mark: | If end date in FHIR resource is NULL, the start date is used|
| effectivePeriod.end | | drug_exposure_end_datetime | | |
| | | :x: verbatim_end_date| | |
| | | drug_type_concept_id | :heavy_check_mark: | default value: 32810 (Claim) |
| | | :x: stop_reason| | |
| | | :x: refills| | |
| dosage.doseAndRate.doseQuantity.value or <br> mean value from dosage.doseAndRate.doseRange.high.value and <br> dosage.doseAndRate.doseRange.low.value| | quantity | | |
| | |:x: days_supply| | |
| | | :x: sig| | |
| | | route_concept_id| | SNOMED-code from route_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = route_source_value |
| | | :x: lot_number| | |
| | | :x: provider_id| | |
| context.reference or <br> context.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id | | |
| medicationReference.reference | | drug_source_value | | The medication reference is used to search for the ATC-code in MEDICATION_ID_MAP. |
| | | drug_source_concept_id | | ATC-code from drug_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = drug_source_value <br> not mappable: 0 |
| dosage.route.text | | route_source_value | | |
| dosage.doseAndRate.doseQuantity.code or <br> dosage.doseAndRate.doseRange.low.code| |dose_unit_source_value |  | |
| id | | fhir_logical_id| | prefix "mes-"|
| identifier.value | | fhir_identifier| | prefix "mes-"|

## Example

### Input MedicationStatement Resource

```json
{
   "resourceType":"MedicationStatement",
   "id":"1",
   "meta":{
      "profile":[
         "https://www.medizininformatik-initiative.de/fhir/core/modul-medikation/StructureDefinition/MedicationStatement"
      ]
   },
   "identifier":[
      {
         "value":"1",
         "system":"https://diz.uniklinikum-dresden.de/fhir/core/NamingSystem/MedicationStatementId"
      }
   ],
   "status":"unknown",
   "medicationReference":{
      "reference":"Medication/24003"
   },
   "subject":{
      "reference":"Patient/2002"
   },
   "context":{
      "reference":"Encounter/20"
   },
   "effectiveDateTime":"2020-01-02T09:30:00+02:00",
   "dosage":[
      {
         "doseAndRate":[
            {
               "doseQuantity":{
                  "unit":"mg",
                  "value":300.0
               }
            }
         ]
      }
   ]
}
```

### Output OMOP table
+ DRUG_EXPOSURE

|drug_exposure_id|person_id|drug_concept_id|drug_exposure_start_date|drug_exposure_start_datetime|drug_exposure_end_date|drug_type_concept_id|quantity|visit_occurrence_id|drug_source_value|drug_source_concept_id|dose_unit_source_value|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|4|3|21601747|2020-01-02|2020-01-02 09:30:00|2020-01-02|32810|300.0|1|C08CA01|21601747|mg|mes-1|mes-1|
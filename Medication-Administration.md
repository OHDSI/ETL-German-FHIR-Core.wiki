# MedicationAdministration Mapping

![fhir-to-omop-MedicationAdministration](https://user-images.githubusercontent.com/111486373/205885552-73f7aebd-900b-4bf2-8fe7-494e4bd3c1d1.png)

+ The clinical data of an administered medication will be transferred into DRUG_EXPOSURE table.

## MedicationAdministration to DRUG_EXPOSURE
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | drug_exposure_id | :heavy_check_mark: | This id is generated for each MedicationAdministration resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: |The patient reference is used to search for the person_id in PERSON. |
| | | drug_concept_id | :heavy_check_mark: | ATC-code from drug_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = drug_source_value <br> not mappable: 0 |
| effectiveDateTime.value or <br> effectivePeriod.start | (effective) :heavy_check_mark: | drug_exposure_start_date | :heavy_check_mark: | |
| effectiveDateTime.value or <br> effectivePeriod.start | (effective) :heavy_check_mark: | drug_exposure_start_datetime | | |
| effectivePeriod.end | | drug_exposure_end_date | :heavy_check_mark:| If end date in FHIR resource is NULL, the start date is used |
| effectivePeriod.end | | drug_exposure_end_datetime | | |
| | | :x: verbatim_end_date| | |
| | | drug_type_concept_id | :heavy_check_mark: | default value: 32830 (EHR medication list) |
| | | :x: stop_reason| | |
| | | :x: refills| | |
| dosage.dose.value | | quantity | | |
| | | :x: days_supply| | |
| | | :x: sig| | |
| | | :x: route_concept_id| | |
| | | :x: lot_number| | |
| | | :x: provider_id| | |
| context.reference or <br> context.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | |:x: visit_detail_id | | |
| medicationReference.reference | | drug_source_value | | The medication reference is used to search for the ATC-code in MEDICATION_ID_MAP. |
| | | drug_source_concept_id | | ATC-code from drug_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = drug_source_value <br> not mappable: 0 |
| dosage.route.text | | route_source_value | | |
| dosage.dose.unit | | dose_unit_source_value | | |
| id | | fhir_logical_id | | prefix "mea-"|
| identifier.value | | fhir_identifier | | prefix "mea-"|

## Example

### Input MedicationAdministration Resource

```json
{
   "id":"1",
   "meta":{
      "source":"https://diz.uniklinikum-dresden.de/information-mart_mii-kds_v001/dwh-to-fhir_v001/",
      "profile":[
         "https://www.medizininformatik-initiative.de/fhir/core/modul-medikation/StructureDefinition/MedicationAdministration"
      ]
   },
   "dosage":{
      "dose":{
         "unit":"mg",
         "value":1.0
      }
   },
   "status":"unknown",
   "context":{
      "reference":"Encounter/20"
   },
   "subject":{
      "reference":"Patient/2002"
   },
   "identifier":[
      {
         "value":"1",
         "system":"https://diz.uniklinikum-dresden.de/fhir/core/NamingSystem/MedicationAdministrationId"
      }
   ],
   "resourceType":"MedicationAdministration",
   "effectivePeriod":{
      "start":"2020-06-06T08:00:00+02:00"
   },
   "medicationReference":{
      "reference":"Medication/24003"
   }
}
```

### Output OMOP table
+ DRUG_EXPOSURE

|drug_exposure_id|person_id|drug_concept_id|drug_exposure_start_date|drug_exposure_start_datetime|drug_exposure_end_date|drug_type_concept_id|quantity|visit_occurrence_id|drug_source_value|drug_source_concept_id|dose_unit_source_value|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|3|3|21601747|2020-06-06|2020-06-06 08:00:00|2020-06-06|32830|1.0|1|C08CA01|21601747|mg|mea-1|mea-1|
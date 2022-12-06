# Encounter (Department case) Mapping

![fhir-to-omop-Department case](https://user-images.githubusercontent.com/111486373/205871509-8ded5053-d100-4036-aeb9-4e6a93102419.png)

## Encounter to VISIT_DETAIL

|FHIR|FHIR - required|OMOP|OMOP - required|Comments|
|:----:|:----:|:----:|:----:|----|
| | | visit_detail_id | :heavy_check_mark: | This id is generated for each encounter resource manually. |
| subject.reference or <br> subject.identifier.value| | person_id |:heavy_check_mark:| The patient reference is used to search for the person_id in PERSON. |
|class.code| :heavy_check_mark: |visit_detail_concept_id|:heavy_check_mark:|CONCEPT.concept_id WHERE CONCEPT.concept_code = class.code <br> value: "station" or "stationaer" → concept_id: 9201 (Inpatient Visit) |
|period.start or <br> location.period.start| :heavy_check_mark: <br> :heavy_check_mark: |visit_detail_start_date| :heavy_check_mark: | Resources without Encounter.Period.start will be skipped <br> Encounter.Period.start is used if Encounter.location.period.start not exists |
|period.start or <br> location.period.start| :heavy_check_mark: <br> :heavy_check_mark: |visit_detail_start_datetime| | Resources without Encounter.Period.start will be skipped <br> Encounter.Period.start is used if Encounter.location.period.start not exists |
|period.end or <br> location.period.end| | visit_detail_end_date | :heavy_check_mark: |Encounter.Period.end is used if Encounter.location.period.end not exists <br> If the end date of resource not exists and the VISIT_OCCURRENCE.visit_type_concept_id is 32220, the date of execution of the ETL process is used |
|period.end or <br> location.period.end| | visit_detail_end_datetime | | Encounter.Period.end is used if Encounter.location.period.end not exists <br> If the end date of resource not exists and the VISIT_OCCURRENCE.visit_type_concept_id is 32220, the date of execution of the ETL process is used |
|location.status or <br> encounter.status | <br> :heavy_check_mark: |visit_detail_type_concept_id| :heavy_check_mark: | Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is Visit Detail Status. <br> EXCEPTION: If a resource has no location.status and 1) the end date is NULL, the visit_type_concept_id is set as 32220 (Still patient), 2) the end date is not NULL, the visit_type_concept_id is set as 32817 (EHR) |
| | | :x: provider_id| | |
|serviceType.coding.code| :heavy_check_mark: | care_site_id| | CARE_SITE.care_site_id WHERE CARE_SITE.care_site_source_value = serviceType.coding.code|
|location.location.identifier.value <br> location.location.reference| |visit_detail_source_value| | |
| | | :x: visit_detail_source_concept_id| | |
| | |admitting_source_value | | See post processing for visit_detail |
| | | :x: admitting_source_concept_id | | |
| | | discharge_to_source_value | | See post processing for visit_detail |
| | | :x: discharge_to_concept_id | | |
| | | preceding_visit_detail_id | |See post processing for visit_detail |
| | | :x: visit_detail_parent| | |
| partOf.reference or <br> partOf.identifier.value | | visit_occurrence_id | :heavy_check_mark: | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| id | | fhir_logical_id | | prefix "enc-"|
| identifier.value | | fhir_identifier | | prefix "enc-"|

## Example

### Input Encounter Resource (Department case)

```json
{
   "id":"123",
   "meta":{
      "profile":[
         "https://fhir.miracum.org/core/StructureDefinition/Abteilungsfall"
      ]
   },
   "class":{
      "code":"station",
      "system":"https://www.medizininformatik-initiative.de/fhir/core/modul-fall/CodeSystem/Abteilungsfallklasse",
      "display":"stationäre Behandlung"
   },
   "partOf":{
      "reference":"Encounter/4567"
   },
   "period":{
      "end":"2020-02-20T08:09:00+01:00",
      "start":"2020-02-18T07:11:00+01:00"
   },
   "status":"finished",
   "subject":{
      "reference":"Patient/1234"
   },
   "location":[
      {
         "period":{
            "end":"2020-02-20T08:09:00+01:00",
            "start":"2020-01-28T13:00:00+01:00"
         },
         "status":"completed",
         "location":{
            "identifier":{
               "value":"DER-S2",
               "system":"https://miracum.org/fhir/CodeSystem/OrganisationAbteilungen"
            }
         }
      }
   ],
   "identifier":[
      {
         "value":"123",
         "system":"https://miracum.org/fhir/core/NamingSystem/Encounter/AbteilungsfallId"
      }
   ],
   "serviceType":{
      "coding":[
         {
            "code":"3400",
            "system":"https://www.medizininformatik-initiative.de/fhir/core/modul-fall/CodeSystem/Fachabteilungsschluessel",
            "display":"Dermatologie"
         }
      ]
   },
   "resourceType":"Encounter"
}
```

### Output OMOP Table

|visit_detail_id|person_id|visit_detail_concept_id|visit_detail_start_date|visit_detail_start_datetime|visit_detail_end_date|visit_detail_end_datetime|visit_detail_type_concept_id|care_site_id|visit_detail_source_value|visit_occurrence_id|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|----|----|----|----|----|
|1|1|9201|2020-01-28|2020-01-28 13:00:00|2020-02-20|2020-02-20 08:09:00|32817|45|DER-S2|1|enc-123|enc-123|
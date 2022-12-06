# Observation Mapping

![fhir-to-omop-Observation](https://user-images.githubusercontent.com/111486373/205886737-ba4032a6-0628-4ed3-b47a-262395d4dd74.png)

:information_source: This mapping will check the right domain for the LOINC code, which the FHIR resource contains, and then maps it to the right table in OMOP CDM.

:information_source: This mapping also includes the mapping for GECCO FHIR profiles

## Observation to MEASUREMENT

| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
|:----:|:----:|:----:|:----:|----|
|||measurement_id|:heavy_check_mark:|This id is generated for each observation resource automatically.|
|subject.reference or <br> subject.identifier.value||person_id|:heavy_check_mark:|The patient reference is used to search for the person_id in PERSON.|
|||measurement_concept_id|:heavy_check_mark: |LOINC code from measurement_source_value <br> CONCEPT.concept_id WHERE concept_code=measurement_source_value AND vocabulary_id='LOINC'|
|effectiveDateTime.value or <br> issued or <br> effectivePeriod.start or <br> effectiveTiming or <br> effectiveInstant| (effective) :heavy_check_mark:|measurement_date|:heavy_check_mark:| |
|effectiveDateTime.value or <br> issued or <br> effectivePeriod.start or <br> effectiveTiming or <br> effectiveInstant | (effective) :heavy_check_mark: |measurement_datetime|| |
| | | :x: measurement_time | | |
| category.coding.code (observation-category) ||measurement_type_concept_id|:heavy_check_mark:|Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Observation Category__ .|
|interpretation.coding.code||operator_concept_id| |Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Lab Interpretation__ . |
|valueQuantity.value or <br> valueInteger or <br> component.valueQuantity.value or <br> component.valueCodeableConcept.code ||value_as_number|| `component.valueQuantity.value`: GECCO FHIR profile `Diastolic/systolic blood pressure` <br> `valueCodeableConcept.code`: GECCO FHIR profile `SOFA score`. |
| valueCodeableConcept.text or <br> valueCodeableConcept.code | | value_as_concept_id | | See mapping in source_to_concept_map. |
|valueQuantity.code or <br> component.valuequantity.code||unit_concept_id||CONCEPT.concept_id WHERE concept_code = unit_source_value AND vocabulary_id='UCUM'|
|referenceRange.low.value||range_low|||
|referenceRange.high.value||range_high|||
| | | :x: provider_id | | |
|encounter.reference or <br> encounter.identifier.value||visit_occurrence_id||The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE.|
||| :x: visit_detail_id | | |
|code.coding.code or <br> component.code ||measurement_source_value|| `component.code` will only be used for GECCO FHIR profiles of `Diastolic/systolic blood pressure` and `SOFA score`. |
|||measurement_source_concept_id| |LOINC code from measurement_source_value <br> CONCEPT.concept_id WHERE concept_code=measurement_source_value AND vocabulary_id='LOINC'|
|valueQuantity.unit or <br> component.valuequantity.unit||unit_source_value|||
|valueCodeableConcept.text or <br> valueQuantity.value or <br> valueCodeableConcept.display or <br> valueInteger ||value_source_value|||
| id | | fhir_logical_id | | prefix "obs-"|
| identifier.value | | fhir_identifier | | prefix "obs-"|

## Observation to OBSERVATION

| FHIR | FHIR - required| OMOP | OMOP - required | Comments |
|:----:|:----:|:----:|:----:|----|
| | | observation_id | :heavy_check_mark: | This id is generated for each observation resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark:| The patient reference is used to search for the person_id in PERSON. |
| | | observation_concept_id | :heavy_check_mark:| LOINC code from observation_source_value <br> CONCEPT.concept_id WHERE concept_code=observation_source_value AND vocabulary_id='LOINC' |
| effectiveDateTime.value or <br> issued or <br> effectivePeriod.start or <br> effectiveTiming or <br> effectiveInstant| (effective) :heavy_check_mark: | observation_date | :heavy_check_mark: | |
| effectiveDateTime.value or <br> issued or <br> effectivePeriod.start or <br> effectiveTiming or <br> effectiveInstant| (effective) :heavy_check_mark: | observation_datetime | | |
| category.coding.code (observation-category) | | observation_type_concept_id | :heavy_check_mark: | Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Observation Category__ . |
| valueQuantity.value | | value_as_number | | |
| valueCodeableConcept.text | | value_as_string | | |
| valueCodeableConcept.code or <br> component(travelStartDate).code or <br> component(travelEndDate).code | | value_as_concept_id | | `component.code` will only be used for GECCO FHIR profile `History of travel`. |
| interpretation.coding.code | | qualifier_concept_id | | Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Lab Interpretation__ . |
| | | unit_concept_id | | CONCEPT.concept_id WHERE concept_code = unit_source_value AND vocabulary_id='UCUM' |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id | | |
| valueQuantity.value | | observation_source_value| | |
| code.coding.code | | observation_source_concept_id | | LOINC code <br> CONCEPT.concept_id WHERE concept_code=code.coding.code AND vocabulary_id='LOINC' |
| valueQuantity.unit | | unit_source_value | | |
| interpretation.coding.code | | qualifier_source_value | | |
| id | | fhir_logical_id | | prefix "obs-"|
| identifier.value | | fhir_identifier | | prefix "obs-"|

### Exception for GECCO FHIR profile `History of travel`
:information_source: The location information from this profile is transformed into LOCATION table in OMOP

#### Post process map

| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | id| | This id is generated for each patient resource with address information automatically. |
| | |type| |default value: OBSERVATION|
| component(city).valueCodeableConcept.code <br> component(country).valueCodeableConcept.code | | data_one|  | |
| component(state).valueCodeableConcept.code | | data_two| | |
| | | :x: omop_id | | |
| | |omop_table | | default value: LOCATION|
| id | | fhir_logical_id| | prefix "obs-" |
| identifier.value | | fhir_identifier | | prefix "obs-" |



# Example
## Input Observation Resource
+ Observation Resource to MEASUREMENT

```json
{
    "id": "id-017d8dc1aaad9b53",
    "code": {
        "coding": [{
                "code": "777-3",
                "system": "http://loinc.org"
            }
        ]
    },
    "meta": {
        "source": "#laboratory"
    },
    "method": {
        "coding": [{
                "system": "http://methodConcept"
            }
        ]
    },
    "status": "final",
    "subject": {
        "reference": "Patient/pid.001"
    },
    "category": [{
            "coding": [{
                    "code": "laboratory",
                    "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                    "display": "Laboratory"
                }
            ]
        }
    ],
    "encounter": {
        "reference": "Encounter/cid.001"
    },
    "identifier": [{
            "value": "id-017d8dc1aaad9b53",
            "system": "https://miracum.org/fhir/NamingSystem/identifier/LaboratorySurrogateObservationId"
        }
    ],
    "resourceType": "Observation",
    "valueQuantity": {
        "code": "10*3/uL",
        "unit": "10*3/uL",
        "value": 148,
        "system": "http://unitsofmeasure.org"
    },
    "interpretation": [{
            "coding": [{
                    "code": "L",
                    "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
                    "display": "Low"
                }
            ]
        }
    ],
    "referenceRange": [{
            "low": {
                "code": "10*3/uL",
                "unit": "10*3/uL",
                "value": 150,
                "system": "http://unitsofmeasure.org"
            },
            "high": {
                "code": "10*3/uL",
                "unit": "10*3/uL",
                "value": 400,
                "system": "http://unitsofmeasure.org"
            }
        }
    ],
    "effectiveDateTime": "2018-02-14T07:00:00+00:00"
}

```

+ Observation Resource to OBSERVATION

```json
{
   "id":"03aa9f14d64a3856f0362f084bb13b0741175878403cd9987f192df0cf0ed2d9",
   "code":{
      "coding":[
         {
            "code":"72089-6",
            "system":"http://loinc.org",
            "display":"Total score [NIH Stroke Scale]",
            "version":"2.68"
         }
      ]
   },
   "meta":{
      "source":"https://miracum.de/Device/neuro-to-fhir/v0.0.0-dev"
   },
   "issued":"2020-08-31T20:18:11.371000+00:00",
   "status":"final",
   "subject":{
      "reference":"Patient/pid.996",
      "identifier":{
         "type":{
            "text":"Medical record number",
            "coding":[
               {
                  "code":"MR",
                  "system":"http://terminology.hl7.org/CodeSystem/v2-0203"
               }
            ]
         },
         "value":"pid.996"
      }
   },
   "category":[
      {
         "coding":[
            {
               "code":"survey",
               "system":"http://terminology.hl7.org/CodeSystem/observation-category",
               "display":"Survey"
            }
         ]
      }
   ],
   "encounter":{
      "reference":"Encounter/e313ddaf2391edcb720f65c3015b7354540b93f4ee719299c69cbd40fd1019ac",
      "identifier":{
         "type":{
            "text":"Visit number",
            "coding":[
               {
                  "code":"VN",
                  "system":"http://terminology.hl7.org/CodeSystem/v2-0203"
               }
            ]
         },
         "value":"1111111111"
      }
   },
   "identifier":[
      {
         "type":{
            "text":"Observation Instance Identifier",
            "coding":[
               {
                  "code":"OBI",
                  "system":"http://terminology.hl7.org/CodeSystem/v2-0203"
               }
            ]
         },
         "value":"7-72089-6-0",
         "system":"https://miracum.de/NamingSystem/soarian/hObsExtraInfo/objectId"
      }
   ],
   "resourceType":"Observation",
   "valueQuantity":{
      "code":"{score}",
      "value":15,
      "system":"http://unitsofmeasure.org"
   }
}
```

## Output OMOP table
+ MEASUREMENT

|measurement_id|person_id|measurement_concept_id|measurement_date|measurement_datetime|measurement_type_concept_id|operator_concept_id|value_as_number|unit_concept_id|range_low|range_high|visit_occurrence_id|measurement_source_value|measurement_source_concept_id|unit_source_value|value_source_value|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|1|1|3024929|2018-02-14|2018-02-14 07:00:00|32856|4171754|148|8848|150|400|1|777-3|3024929|10*3/uL|148|obs-id-017d8dc1aaad9b53|obs-id-017d8dc1aaad9b53|

+ OBSERVATION

|observation_id|person_id|observation_concept_id|observation_date|observation_datetime|observation_type_concept_id|value_as_number|visit_occurrence_id|observation_source_value|observation_source_concept_id|fhir_logical_id|fhir_identifier|  
|----|----|----|----|----|----|----|----|----|----|----|----|
|1|1|42869844|2020-08-31|2020-08-31 20:18:11|32883|15|1|15|42869844|obs-03aa9f14d64a3856f0362f084bb13b0741175878403cd9987f192df0cf0ed2d9|obs-7-72089-6-0|
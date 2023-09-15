# Condition Mapping

![fhir-to-omop-Condition](https://user-images.githubusercontent.com/111486373/205883212-37eb6950-36a0-480f-afbc-dbc9e45262e2.png)

:information_source: Only Condition resources with one of the following verification status values are written to OMOP CDM: "provisional", "differential", "confirmed".

:information_source: Condition resources can contain multiple codes from different terminologies such as Orpha, ICD10GM or SNOMED. If multiple mappings occur in one Condition resource, only one terminology is mapped to OMOP CDM. The mapping order is as follows: Orpha -> ICD10GM -> SNOMED.

:information_source: All Orpha codes will be mapped to a SNOMED Code. The mapping information is available in OMOP in the `cds_etl_helper.TABLE.orpha_snomed_mapping`.

:information_source: All ICD10GM codes will be mapped to a SNOMED Code. The mapping information is available in OMOP in the `cds_etl_helper.MATERIALIZED VIEW.icd_snomed_domain_lookup`, which is generated from ICD10GM vocabulary (CONCEPT) and CONCEPT_RELATIONSHIP tables. 

:information_source: This mapper will check the right domain for the SNOMED code and then maps it to the right table in OMOP CDM.

## Condition to CONDITION_OCCURRENCE
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: |:------: |:------: |
| | | condition_occurrence_id | :heavy_check_mark:| This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | | condition_concept_id | :heavy_check_mark: | standard concept (SNOMED) associated with the source code from condition_source_value |
| recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> | condition_start_date | :heavy_check_mark: | |
| recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> | condition_start_datetime | | |
| onsetPeriod.end | | condition_end_date | | |
| onsetPeriod.end | | condition_end_datetime | | |
| | | condition_type_concept_id| :heavy_check_mark: | default value: 32817 (EHR) |
|code.coding.code.extension.valueCoding.code | | condition_status_concept_id | | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT" <br> Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Diagnostic Conf.__ |
| | | :x: stop_reason | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| code.coding.code | :heavy_check_mark: | condition_source_value | | Orpha/ICD10GM/SNOMED source code | 
| | | condition_source_concept_id | | concept id of the source code from condition_source_value |
|code.coding.code.extension.valueCoding.code | | condition_status_source_value| | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT"|
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

## Condition to MEASUREMENT
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: |:------: |:------: |:------: |
| | | measurement_id | :heavy_check_mark: | This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |measurement_concept_id| :heavy_check_mark: | standard concept (SNOMED) associated with the source code from condition_source_value |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |measurement_date |:heavy_check_mark:| |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br>  |measurement_datetime|| |
| | | :x: measurement_time | | |
| | |measurement_type_concept_id| :heavy_check_mark: | default value: 32817 (EHR) |
| | | :x: operator_concept_id | | |
| | | :x: value_as_number | | |
| code.coding.code.extension.valueCoding.code | | value_as_concept_id | | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT" <br> Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Diagnostic Conf.__ |
| | | :x: unit_concept_id | | |
| | | :x: range_low | | |
| | | :x: range_high | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| code.coding.code | :heavy_check_mark: |measurement_source_value || Orpha/ICD10GM/SNOMED source code |
| | |measurement_source_concept_id| | concept id of the source code from condition_source_value |
| | | :x: unit_source_value | | |
| code.coding.code.extension.valueCoding.code | | value_source_value | | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT" |
| id | | fhir_logical_id | |prefix "con-"|
| identifier.value| | fhir_identifier | |prefix "con-" |

## Condition to PROCEDURE_OCCURRENCE
| FHIR |FHIR - required | OMOP | OMOP - required | Comments |
|:------: |:------: |:------: |:------: |:------: |
| | | procedure_occurrence_id| :heavy_check_mark: |This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |procedure_concept_id| :heavy_check_mark: | standard concept (SNOMED) associated with the source code from condition_source_value |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |procedure_date| :heavy_check_mark: | |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |procedure_datetime| | |
| | |procedure_type_concept_id| :heavy_check_mark: |default value: 32817 (EHR) |
| code.coding.code.extension.valueCoding.code | | modifier_concept_id | | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT" <br> Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Diagnostic Conf.__ |
| | | :x: quantity | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| code.coding.code | :heavy_check_mark: |procedure_source_value| | Orpha/ICD10GM/SNOMED source code |
| | |procedure_source_concept_id| | concept id of the source code from condition_source_value |
| code.coding.code.extension.valueCoding.code | | modifier_source_value | | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT" |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

## Condition to OBSERVATION

### Information for diagnosis
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
|:------: |:------: |:------: |:------: |:------: |
| | | observation_id | :heavy_check_mark: |This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |observation_concept_id| :heavy_check_mark: | standard concept (SNOMED) associated with the source code from condition_source_value |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_date|:heavy_check_mark: | |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_datetime| | |
| | |observation_type_concept_id| :heavy_check_mark: |default value: 32817 (EHR) |
| | | :x: value_as_number | | |
| | | :x: value_as_string | | |
| | | :x: value_as_concept_id | | |
| code.coding.code.extension.valueCoding.code | | qualifier_concept_id | | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT" <br> Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is __Diagnostic Conf.__ |
| | | :x: unit_concept_id | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| code.coding.code | :heavy_check_mark: |observation_source_value| | Orpha/ICD10GM/SNOMED source code |
| | |observation_source_concept_id| | concept id of the source code from condition_source_value |
| | | :x: unit_source_value | | |
| code.coding.code.extension.valueCoding.code | | qualifier_source_value | | Extension WHERE system = "https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT" |
| id | | fhir_logical_id | |prefix "con-" |
| identifier.value| | fhir_identifier | | prefix "con-"|

### Information for site localization
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
|:------: |:------: |:------: |:------: |:------: |
| | | observation_id | :heavy_check_mark: |This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |observation_concept_id| :heavy_check_mark: | SNOMED concept associated with the value from observation_source_value <br> See mapping in source_to_concept_map. |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_date|:heavy_check_mark: | |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_datetime| | |
| | |observation_type_concept_id| :heavy_check_mark: |default value: 32817 (EHR) |
| | | :x: value_as_number | | |
| code.coding.code.extension.valueCoding.code | | value_as_string | | Extension WHERE system = "http://fhir.de/CodeSystem/kbv/s-icd-seitenlokalisation" |
| | | :x: value_as_concept_id | | |
| | | qualifier_concept_id | | default value: 4181514 (Finding site) |
| | | :x: unit_concept_id | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| code.coding.code.extension.valueCoding.code | |observation_source_value| | Extension WHERE url = "http://fhir.de/StructureDefinition/seitenlokalisation" |
| | | observation_source_concept_id| | SNOMED concept associated with the value from observation_source_value <br> See mapping in source_to_concept_map. |
| | | :x: unit_source_value | | |
| | | :x: qualifier_source_value | | |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

### Information for severity
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
|:------: |:------: |:------: |:------: |:------: |
| | | observation_id | :heavy_check_mark: |This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |observation_concept_id| :heavy_check_mark: | SNOMED-code from observation_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = observation_source_value AND CONCEPT.vocabulary_id = 'SNOMED' |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_date|:heavy_check_mark: | |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_datetime| | |
| | |observation_type_concept_id| :heavy_check_mark: |default value: 32817 (EHR) |
| | | :x: value_as_number | | |
| severity.coding.code | | value_as_string | | |
| | | :x: value_as_concept_id | | |
| | | qualifier_concept_id | | default value: 4077563 (Severity (attribute)) |
| | | :x: unit_concept_id | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| severity.coding.code | |observation_source_value| | |
| | | observation_source_concept_id| | SNOMED-code from observation_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = observation_source_value AND CONCEPT.vocabulary_id = 'SNOMED'|
| | | :x: unit_source_value | | |
| | | :x: qualifier_source_value | | |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

### Information for stage
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
|:------: |:------: |:------: |:------: |:------: |
| | | observation_id | :heavy_check_mark: |This id is generated for each condition resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| | |observation_concept_id| :heavy_check_mark: | SNOMED-code from observation_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = observation_source_value AND CONCEPT.vocabulary_id = 'SNOMED' |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_date|:heavy_check_mark: | |
|recordedDate or <br> onsetPeriod.start or <br> onsetDateTime.value | :heavy_check_mark: <br>  <br> |observation_datetime| | |
| | |observation_type_concept_id| :heavy_check_mark: |default value: 32817 (EHR) |
| | | :x: value_as_number | | |
| stage.summary.coding.code | | value_as_string | | |
| | | :x: value_as_concept_id | | |
| | | qualifier_concept_id | | default value: 4106767 (Stage (attribute)) |
| | | :x: unit_concept_id | | |
| | | :x: provider_id | | |
| encounter.reference or <br> encounter.identifier.value | | visit_occurrence_id | | The encounter reference is used to search for the visit_occurrence_id in VISIT_OCCURRENCE. |
| | | :x: visit_detail_id| | |
| stage.summary.coding.code | |observation_source_value| | |
| | | observation_source_concept_id| | SNOMED-code from observation_source_value <br> CONCEPT.concept_id WHERE CONCEPT.concept_code = observation_source_value AND CONCEPT.vocabulary_id = 'SNOMED'|
| | | :x: unit_source_value | | |
| | | :x: qualifier_source_value | | |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

## Condition to POST_PROCESS_MAP

### Information for primary and secondary ICD
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| ------ | ------ | ------ | ------ | ------ |
| | | data_id | | This id is generated for each condition resource automatically. |
| | | type | | default value: "CONDITION" |
| code.coding.code | :heavy_check_mark: | data_one | | It represents the linkage between the primary ICD code and its respective domain. |
| code.coding.code | :heavy_check_mark: | data_two | | It represents the linkage between the secondary ICD code and its respective domain. |
| | | omop_id | | This id represents the person_id of the PERSON table. |
| | | omop_table | | default value: "primary_secondary_icd" |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | |prefix "con-" |

### Information for site localization
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| ------ | ------ | ------ | ------ | ------ |
| | | data_id | | This id is generated for each condition resource automatically. |
| | | type | | default value: "CONDITION" |
| code.coding.code.extension.valueCoding.code | | data_one | | site localization + ":27" |
| code.coding.code.extension.valueCoding.code | | data_two | | concept id of the site localization |
| | | omop_id | | This id represents the person_id of the PERSON table. |
| | | omop_table | | default value: "site_localization" |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

### Information for severity
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| ------ | ------ | ------ | ------ | ------ |
| | | data_id | | This id is generated for each condition resource automatically. |
| | | type | | default value: "CONDITION" |
| severity.coding.code | | data_one | | severity + ":27" |
| severity.coding.code | | data_two | | concept id of the severity |
| | | omop_id | | This id represents the person_id of the PERSON table. |
| | | omop_table | | default value: "severity" |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

### Information for stage
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| ------ | ------ | ------ | ------ | ------ |
| | | data_id | | This id is generated for each condition resource automatically. |
| | | type | | default value: "CONDITION" |
| stage.summary.coding.code | | data_one | | stage + ":27" |
| stage.summary.coding.code | | data_two | | concept id of the stage |
| | | omop_id | | This id represents the person_id of the PERSON table. |
| | | omop_table | | default value: "stage" |
| id | | fhir_logical_id | | prefix "con-"|
| identifier.value| | fhir_identifier | | prefix "con-"|

## Example

### Input Condition Resource

```json
{
   "id":"id-1",
   "code":{
      "coding":[
         {
            "code":"Z71 Z50.1",
            "system":"http://fhir.de/CodeSystem/dimdi/icd-10-gm",
            "version":"2018",
            "extension":[
               {
                  "url":"http://fhir.de/StructureDefinition/icd-10-gm-haupt-kreuz",
                  "valueCoding":{
                     "code":"Z71",
                     "system":"http://fhir.de/CodeSystem/dimdi/icd-10-gm",
                     "version":"2018"
                  }
               },
               {
                  "url":"http://fhir.de/StructureDefinition/seitenlokalisation",
                  "valueCoding":{
                     "code":"B",
                     "system":"http://fhir.de/CodeSystem/kbv/s-icd-seitenlokalisation",
                     "display":"beiderseits",
                     "version":"1.00"
                  }
               },
               {
                  "url":"http://fhir.de/StructureDefinition/icd-10-gm-diagnosesicherheit",
                  "valueCoding":{
                     "system":"https://fhir.kbv.de/CodeSystem/KBV_CS_SFHIR_ICD_DIAGNOSESICHERHEIT",
                     "code":"G"
                  }
               }
            ]
         }
      ]
   },
   "severity":[
      {
         "coding":[
            {
               "code":"24484000",
               "system":"http://snomed.info/sct",
               "display":"Severe"
            }
         ]
      }
   ],
   "stage":  [
        {
            "summary": {
                "coding":  [
                    {
                        "system": "http://snomed.info/sct",
                        "code": "24484000",
                        "display": "Severe (severity modifier) (qualifier value)"
                    }
                ],
                "text": "Critical phase"
            },
            "type": {
                "coding":  [
                    {
                        "system": "http://loinc.org",
                        "code": "88859-4",
                        "display": "Disease stage score for risk calculation"
                    }
                ]
            }
        }
    ],
   "meta":{
      "source":"#p21"
   },
   "subject":{
      "reference":"Patient/pid.001"
   },
   "encounter":{
      "reference":"Encounter/cid.001"
   },
   "identifier":[
      {
         "value":"id-1",
         "system":"https://miracum.org/fhir/NamingSystem/identifier/P21SurrogateConditionId"
      }
   ],
   "recordedDate":"2018-02-15T17:25:00+00:00",
   "resourceType":"Condition"
}
```

### Output OMOP tables
+ CONDITION_OCCURRENCE

|condition_occurrence_id|person_id|condition_concept_id|condition_start_date|condition_start_datetime|condition_type_concept_id|visit_occurrence_id|condition_source_value|condition_source_concept_id|condition_status_source_value|condition_status_concept_id|fhir_logical_id|fhir_identifier|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|1|1|4295950|2018-02-15|2018-02-15 17:25:00|44786627|1|Z71|37097751|G|4230359|con-id-1|con-id-1|
|2|1|4238738|2018-02-15|2018-02-15 17:25:00|44786627|1|Z50.1|37097284|G|4230359|con-id-1|con-id-1|

+ OBSERVATION

Information for site localization
|observation_id|person_id|observation_concept_id|observation_date|observation_datetime|observation_type_concept_id|value_as_string|qualifier_concept_id|visit_occurrence_id|observation_source_value|observation_source_concept_id|fhir_logical_id|fhir_identifier|  
|----|----|----|----|----|----|----|----|----|----|----|----|----|
|1|1|4197258|2018-02-15|2018-02-15 17:25:00|32817|B|4181514|1|B|4197258|con-id-1|con-id-1|

Information for severity
|observation_id|person_id|observation_concept_id|observation_date|observation_datetime|observation_type_concept_id|value_as_string|qualifier_concept_id|visit_occurrence_id|observation_source_value|observation_source_concept_id|fhir_logical_id|fhir_identifier|  
|----|----|----|----|----|----|----|----|----|----|----|----|----|
|2|1|4087703|2018-02-15|2018-02-15 17:25:00|32817|24484000|4077563|1|24484000|4197258|con-id-1|con-id-1|

Information for stage
|observation_id|person_id|observation_concept_id|observation_date|observation_datetime|observation_type_concept_id|value_as_string|qualifier_concept_id|visit_occurrence_id|observation_source_value|observation_source_concept_id|fhir_logical_id|fhir_identifier|  
|----|----|----|----|----|----|----|----|----|----|----|----|----|
|3|1|4087703|2018-02-15|2018-02-15 17:25:00|32817|24484000|4106767|1|24484000|4197258|con-id-1|con-id-1|

+ POST_PROCESS_MAP

Information for primary and secondary ICD
|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| 1 | CONDITION | Z71:Condition | Z50.1:Condition | 1 | primary_secondary_icd |con-id-1|con-id-1|

Information for site localization
|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| 2 | CONDITION | B:27 | 4197258 | 1 | site_localization |con-id-1|con-id-1|

Information for severity
|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| 3 | CONDITION | 24484000:27 | 4087703 | 1 | severity |con-id-1|con-id-1|

Information for stage
|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| 4 | CONDITION | 24484000:27 | 4087703 | 1 | stage |con-id-1|con-id-1|

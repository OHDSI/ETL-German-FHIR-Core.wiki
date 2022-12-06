## Mapping for Patient

![fhir-to-omop-Patient](https://user-images.githubusercontent.com/111486373/205866173-eb3ac7ee-da67-416d-95dc-9a2d70c7a3a5.jpg)

+ The clinical data of a patient will be transferred into PERSON table.
+ The address information will be transferred into LOCATION table.
+ If the patient is dead, the patient's death information will be transferred into DEATH table.
+ If the patient has information of `dateTimeOfDocumentation` and `age`, this information will be transformed into OBSERVATION table.

## Patient to PERSON
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
|  | | person_id | :heavy_check_mark: | This id is generated for each patient resource automatically. |
| gender or <br> gender.extension.code | :heavy_check_mark: | gender_concept_id | :heavy_check_mark:| unavailable: 4214687 (Gender unknown) <br> not mappable: 0 |
| birthDate <br> age(Extension) | :heavy_check_mark: | year_of_birth |:heavy_check_mark:| Only if the `birthDate` of a patient is not available, the `ageExtension` is used to calculate the birth date of the patient, which is not as accurate as the original record. |
| birthDate <br> age(Extension)| :heavy_check_mark: | month_of_birth | |  |
| birthDate <br> age(Extension)| :heavy_check_mark: | day_of_birth |  | |
| | | :x: birth_datetime| | |
| ethnicGroup(Extension).valueCoding.code | | race_concept_id |:heavy_check_mark:| `ethnicGroup(Extension).valueCoding.code=2135-2(Hispanic or Latino) or 26242008(Mixed (qualifier value))`: 0 <br> all other used codes: ` SELECT concept_id FROM concept WHERE concept_code = '<ethnicGroupExtension.valueCoding.code>' AND vocabulary_id ='SNOMED'` <br> default value: 4218674 (Unknown racial group)|
| ethnicGroup(Extension).valueCoding.code | | ethnicity_concept_id |:heavy_check_mark:| `ethnicGroup(Extension).valueCoding.code=2135-2(Hispanic or Latino)`: 38003563(Hispanic or Latino)<br>default value: 0|
| | | location_id| | See post processing for location|
| | | :x: provider_id| | |
| | | :x: care_site_id| | |
| identifier.value | | person_source_value | | | 
| gender or <br> gender.extension.code | :heavy_check_mark: | gender_source_value| | |
| | | :x: gender_source_concept_id| | |
|ethnicGroup(Extension).valueCoding.code | |  race_source_value| | ethnicGroup(Extension).valueCoding.code|
| ethnicGroup(Extension).valueCoding.code| |  race_source_concept_id| | _race_concept_id_ |
| ethnicGroup(Extension).valueCoding.code| |  ethnicity_source_value| |ethnicGroup(Extension).valueCoding.code |
| ethnicGroup(Extension).valueCoding.code| |  ethnicity_source_concept_id| | _ethnicity_concept_id_ |
| id  | | fhir_logical_id| | prefix "pat-"|
| identifier.value | | fhir_identifier | | prefix "pat-" |

## Patient to POST_PROCESS_MAP

### Information for location
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | id| | This id is generated for each patient resource with address information automatically. |
| | |type| |default value: PATIENT|
| address.city <br> address.postalCode | | data_one|  | |
| address.state | | data_two| | |
| | | :x: omop_id | | |
| | |omop_table | | default value: LOCATION|
| id | | fhir_logical_id| | prefix "pat-" |
| identifier.value | | fhir_identifier | | prefix "pat-" |

### Information for death
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | id| | This id is generated for each patient resource with death information automatically. |
| | |type| |default value: PATIENT|
| deceasedDateTime | | data_one| | |
| deceasedDateTime | | data_two| | |
| | | omop_id | | default value: 38003569 (EHR record patient status "Deceased")|
| | |omop_table | | default value: death|
| id | | fhir_logical_id| | prefix "pat-" |
| identifier.value | | fhir_identifier | | prefix "pat-" |

### Information for age at diagnose
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | id| | This id is generated for each patient resource with death information automatically. |
| | |type| |default value: PATIENT|
| age(Extension).dateTimeOfDocumentation | | data_one | | |
| age(Extension).age.value <br> age(Extension).age.unit <br> age(Extension).age.code | |data_one | | |
| | | omop_id | | default value: 4307859 (Age at diagnosis) |
| | | omop_table | | default value: age_at_diagnosis |
| id | | fhir_logical_id| | prefix "pat-" |
| identifier.value | | fhir_identifier | | prefix "pat-" |

## Example

### Input FHIR Resource

```json
{
    "id": "pid.001",
    "meta": {
        "source": "#p21"
    },
    "gender": "male",
    "address": [{
            "city": "cityName",
            "postalCode": "123456"
        }
    ],
    "birthDate": "1953-01-01",
    "identifier": [{
            "use": "official",
            "value": "pid.001",
            "system": "https://miracum.org/fhir/NamingSystem/identifier/PatientId"
        }, {
            "use": "official",
            "type": {
                "coding": [{
                        "code": "GKV",
                        "system": "http://fhir.de/CodeSystem/identifier-type-de-basis",
                        "display": "Gesetzliche Krankenversicherung"
                    }
                ]
            },
            "value": "wiwifjlaskd9204c2934t"
        }
    ],
    "resourceType": "Patient"
    "deceasedDateTime": "2019-08-07T02:17:00+00:00"
}
```

```json
{
    "resourceType": "Patient",
    "extension": [
        {
            "url": "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/ethnic-group",
            "valueCoding": {
                "system": "urn:oid:2.16.840.1.113883.6.238",
                "code": "2135-2",
                "display": "Hispanic or Latino"
            }
        },
        {
            "extension": [
                {
                    "url": "dateTimeOfDocumentation",
                    "valueDateTime": "1990-12-28"
                },
                {
                    "url": "age",
                    "valueAge": {
                        "system": "http://unitsofmeasure.org",
                        "unit": "month",
                        "value": 1,
                        "code": "mo"
                    }
                }
            ],
            "url": "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/age"
        }
    ],
    "id": "codex-1",
    "identifier": [
        {
            "type": {
                "coding": [
                    {
                        "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                        "code": "ANON"
                    }
                ]
            },
            "system": "http://www.netzwerk-universitaetsmedizin.de/sid/crr-pseudonym",
            "value": "codex_6348Q7"
        }
    ],
    "text": {
        "status": "generated"
    }
}

```

### Output OMOP tables
#### PERSON table

| person_id| gender_concept_id| year_of_birth| month_of_birth|day_of_birth|birth_datetime|race_concept_id|ethnicity_concept_id|location_id|provider_id|care_site_id|person_source_value|gender_source_value|gender_source_concept_id|race_source_value|race_source_concept_id|ethnicity_source_value|ethnicity_source_concept_id|fhir_logical_id|fhir_identifier | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|1|8507|1953 | 1 | 1||4218674|0|1|||pid.001|male||||||pat-pid.001|pat-pid.001|
|2|4214687|1990||||4218674|38003563||||pid.001|male||||2135-2|38003563|pat-codex-1||

#### Information for location
##### POST_PROCESS_MAP

| id| type | data_one | data_two | omop_table |fhir_logical_id | fhir_identifier |
| ---- | ---- | ---- | ---- |---- |---- |---- |
| 1 | PATIENT| cityName 123456 | |LOCATION| pat-pid.001 | pat-pid.001 |

##### LOCATION

| location_id  |address_1  |address_2  |city  |state  |zip  |county  |location_source_value |
|--|--|--|--|--|--|--|--|
| 1|||cityName||123456||cityName 123456|

#### Information for death
##### POST_PROCESS_MAP

| id| type | data_one | data_two | omop_id | omop_table |fhir_logical_id | fhir_identifier |
| ---- | ---- | ---- | ---- |---- |---- |---- |---- |
| 2 | PATIENT| 2019-08-07 | 2019-08-07 02:17:00| 38003569 |death| pat-pid.001 | pat-pid.001 |

##### DEATH

|person_id|death_date|death_datetime|death_type_concept_id|cause_concept_id|cause_source_value|cause_source_concept_id|fhir_logical_id|fhir_identifier |
|--|--|--|--|--|--|--|--|--|
| 1|2019-08-07|2019-08-07 02:17:00|38003569||||pat-pid.001|pat-pid.001|

#### Information for age at diagnosis
##### POST_PROCESS_MAP

| id| type | data_one | data_two | omop_id | omop_table |fhir_logical_id | fhir_identifier |
| ---- | ---- | ---- | ---- |---- |---- |---- |---- |
| 3 | PATIENT| 1990-12-28T00:00 | 1:month:mo| 4307859 |age_at_diagnosis| pat-codex-1 | |

#### OBSERVATION

|observation_id|person_id|observation_concept_id|observation_date|observation_datetime|observation_type_concept_id|value_as_number|value_as_string|value_as_concept_id|qualifier_concept_id|unit_concept_id|provider_id|visit_occurrence_id|visit_detail_id|observation_source_value|observation_source_concept_id|unit_source_value|qualifier_source_value|fhir_logical_id|fhir_identifier | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|1|2|4307859|1990-12-28|1990-12-28T00:00|32817|1||||9580||||||month||pat-codex-1||

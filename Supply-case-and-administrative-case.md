## Encounter (supply case/administrative case) Mapping

![fhir-to-omop-Supply case_administrative case](https://user-images.githubusercontent.com/111486373/205868641-14e50571-1972-4693-b84b-9f66c1e60484.png)

## Encounter to VISIT_OCCURRENCE

| FHIR| FHIR - required | OMOP| OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | visit_occurrence_id| :heavy_check_mark: | This id is generated for each encounter resource automatically. |
| subject.reference or <br> subject.identifier.value | | person_id | :heavy_check_mark: | The patient reference is used to search for the person_id in PERSON. |
| class.code| | visit_concept_id|:heavy_check_mark:| Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is Visit Type |
| period.start| :heavy_check_mark: | visit_start_date | :heavy_check_mark: | Resources without start date will be skipped. <br> start date is stored temporarily in POST_PROCESS_MAP for post processing using SQL script|
| period.start| :heavy_check_mark: | visit_start_datetime | | |
| period.end| | visit_end_date |:heavy_check_mark:| if visit_type_concept_id = 32220 (still patient) or period.end is unavailable → execution time of the ETL-Job |
| period.end| | visit_end_datetime| | if visit_type_concept_id = 32220 (still patient) or period.end is unavailable → execution time of the ETL-Job |
| encounter.status | :heavy_check_mark: | visit_type_concept_id|:heavy_check_mark:| Detailed mapping is in SOURCE_TO_CONCEPT_MAP, where source_vocabulary_id is Visit Status. <br> EXCEPTION: If a resource has status as UNKNOWN, and the end data is NULL, the visit_type_concept_id is set as 32220 (Still patient) |
| | | :x: provider_id| | |
| | | :x: care_site_id| | |
| identifier.value| :heavy_check_mark: | visit_source_value| | |
| | | :x: visit_source_concept_id| | |
| | | :x: admitting_source_concept_id | | |
| | | :x: admitting_source_value| | |
| | | :x: discharge_to_concept_id | | |
| | | :x: discharge_to_source_value | | |
| | | :x: preceding_visit_occurrence_id| | |
| id | | fhir_logical_id| | prefix "enc-" |
| identifier.value | | fhir_identifier| | prefix "enc-" |

## Encounter to POST_PROCESS_MAP

### Information for observation_period
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | data_id | | This id is generated for each encounter resource automatically. |
| | | type | | default value: "ENCOUNTER" |
| period.start | :heavy_check_mark: | data_one | | It represents the visit_start_date of the visit_occurrence. |
| period.end | | data_two | | It represents the visit_end_date of the visit_occurrence. |
| subject.reference or <br> subject.identifier.value | | omop_id | | This id represents the person_id of the person table. |
| | | omop_table | | default value: "observation_period" |
| | | :x: fhir_logical_id| | |
| | | :x: fhir_identifier| | |

### Information for diagnosis rank
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | data_id | | This id is generated for each encounter resource automatically. |
| | | type | | default value: "ENCOUNTER" |
| diagnosis.condition.reference <br> diagnosis.condition.identifier.value | | data_one | | Linkage of logical id and identifier of the referenced condition resource  |
| diagnosis.rank | | data_two | | Linkage of rank and its concept_id (value: 1 → concept_id: 32902 <br> value: 2 → concept_id: 32908)|
|  | | omop_id | | Flag indicating whether the diagnosis and its rank information was written to OMOP CDM (0 -> not written; > 0 -> written) |
| | | omop_table | | default value: "rank" |
| id | | fhir_logical_id| | prefix "enc-" |
| identifier.value | | fhir_identifier| | prefix "enc-" |

### Information for diagnosis use
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | data_id | | This id is generated for each encounter resource automatically. |
| | | type | | default value: "ENCOUNTER" |
| diagnosis.condition.reference <br> diagnosis.condition.identifier.value | | data_one | | Linkage of logical id and identifier of the referenced condition resource  |
| diagnosis.use.coding.code | | data_two | | Linkage of use and its concept_id|
|  | | omop_id | | Flag indicating whether the diagnosis and its type information was written to OMOP CDM (0 -> not written; > 0 -> written) |
| | | omop_table | | default value: "use" |
| id | | fhir_logical_id| | prefix "enc-" |
| identifier.value | | fhir_identifier| | prefix "enc-" |

### Information for observation (example: discharge reason)
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | data_id | | This id is generated for each encounter resource automatically. |
| | | type | | default value: "ENCOUNTER" |
| period.end | | data_one | | |
| hospitalization.dischargeDisposition.coding.code | | data_two | | for system: https://www.medizininformatik-initiative.de/fhir/core/CodeSystem/Entlassungsgrund|
| subject.reference or <br> subject.identifier.value | | omop_id | | This id represents the person_id of the person table. |
| | | omop_table | | default value: "discharge_reason" |
| id | | fhir_logical_id| | prefix "enc-" |
| identifier.value | | fhir_identifier| | prefix "enc-" |

## Example 

### Input Encounter Resource

```json
{
    "id": "cid.001",
    "meta": {
        "source": "#p21"
    },
    "class": {
        "code": "IMP",
        "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
        "display": "inpatient encounter"
    },
    "period": {
        "end": "2018-02-23T00:21:00+02:00",
        "start": "2018-02-13T10:57:00+02:00"
    },
    "status": "finished",
    "subject": {
        "reference": "Patient/pid.001"
    },
    "diagnosis": [{
            "use": {
                "coding": [{
                        "code": "billing",
                        "system": "http://terminology.hl7.org/CodeSystem/diagnosis-role"
                    }
                ]
            },
            "rank": 2,
            "condition": {
                "reference": "Condition/id-1"
            }
        }
    ],
    "extension": [{
            "url": "https://fhir.miracum.org/core/StructureDefinition/aufnahmegrund",
            "extension": [{
                    "url": "aufnahmegrundPrefix",
                    "valueCoding": {
                        "code": "01",
                        "system": "https://fhir.miracum.org/core/CodeSystem/aufnahmegrundPrefix",
                        "display": "Krankenhausbehandlung, vollstationär"
                    }
                }, {
                    "url": "aufnahmegrundDritteStelle",
                    "valueCoding": {
                        "code": "0",
                        "system": "https://fhir.miracum.org/core/CodeSystem/aufnahmegrundDritteStelle",
                        "display": "Anderes"
                    }
                }, {
                    "url": "aufnahmegrundVierteStelle",
                    "valueCoding": {
                        "code": "7",
                        "system": "https://fhir.miracum.org/core/CodeSystem/aufnahmegrundVierteStelle",
                        "display": "Notfall"
                    }
                }
            ]
        }, {
            "url": "https://fhir.miracum.org/core/StructureDefinition/arbeitsfaehigkeit-bei-entlassung",
            "valueCoding": {
                "code": "9",
                "system": "https://fhir.miracum.org/core/CodeSystem/entlassgrundDritteStelle",
                "display": "keine Angabe"
            }
        }
    ],
    "identifier": [{
            "use": "usual",
            "value": "cid.001",
            "system": "https://miracum.org/fhir/NamingSystem/identifier/EncounterId"
        }
    ],
    "reasonCode": [{
            "coding": [{
                    "code": "A",
                    "system": "https://www.medizininformatik-initiative.de/fhir/core/CodeSystem/Aufnahmeanlass",
                    "display": "Verlegung mit Behandlungsdauer im verlegenden Krankenhaus bis zu 24 Stunden"
                }, {
                    "code": "A",
                    "system": "https://fhir.miracum.org/core/CodeSystem/aufnahmeanlass",
                    "display": "Verlegung mit Behandlungsdauer im verlegenden Krankenhaus bis zu 24 Stunden"
                }, {
                    "code": "hosp-trans",
                    "system": "http://terminology.hl7.org/CodeSystem/admit-source",
                    "display": "Transferred from other hospital"
                }
            ]
        }, {
            "coding": [{
                    "code": "01",
                    "system": "https://fhir.miracum.org/core/CodeSystem/aufnahmegrundPrefix",
                    "display": "Krankenhausbehandlung, vollstationär"
                }, {
                    "code": "01",
                    "system": "https://www.medizininformatik-initiative.de/fhir/core/CodeSystem/Aufnahmegrund",
                    "display": "Krankenhausbehandlung, vollstationär"
                }
            ]
        }
    ],
    "resourceType": "Encounter",
    "hospitalization": {
        "extension": [{
                "url": "https://www.medizininformatik-initiative.de/fhir/core/StructureDefinition/Entlassungsgrund",
                "valueCodeableConcept": {
                    "coding": [{
                            "code": "09",
                            "system": "https://fhir.miracum.org/core/CodeSystem/entlassgrundPrefix",
                            "display": "Entlassung in eine Rehabilitationseinrichtung",
                            "version": "0.3.0"
                        }, {
                            "code": "09",
                            "system": "https://www.medizininformatik-initiative.de/fhir/core/CodeSystem/Entlassungsgrund",
                            "display": "Entlassung in eine Rehabilitationseinrichtung",
                            "version": "0.9"
                        }, {
                            "code": "rehab",
                            "system": "http://terminology.hl7.org/CodeSystem/discharge-disposition"
                        }
                    ]
                }
            }
        ],
        "admitSource": {
            "coding": [{
                    "code": "A",
                    "system": "https://www.medizininformatik-initiative.de/fhir/core/CodeSystem/Aufnahmeanlass",
                    "display": "Verlegung mit Behandlungsdauer im verlegenden Krankenhaus bis zu 24 Stunden"
                }, {
                    "code": "A",
                    "system": "https://fhir.miracum.org/core/CodeSystem/aufnahmeanlass",
                    "display": "Verlegung mit Behandlungsdauer im verlegenden Krankenhaus bis zu 24 Stunden"
                }, {
                    "code": "hosp-trans",
                    "system": "http://terminology.hl7.org/CodeSystem/admit-source",
                    "display": "Transferred from other hospital"
                }
            ]
        },
        "dischargeDisposition": {
            "coding": [{
                    "code": "09",
                    "system": "https://fhir.miracum.org/core/CodeSystem/entlassgrundPrefix",
                    "display": "Entlassung in eine Rehabilitationseinrichtung",
                    "version": "0.3.0"
                }, {
                    "code": "09",
                    "system": "https://www.medizininformatik-initiative.de/fhir/core/CodeSystem/Entlassungsgrund",
                    "display": "Entlassung in eine Rehabilitationseinrichtung",
                    "version": "0.9"
                }, {
                    "code": "rehab",
                    "system": "http://terminology.hl7.org/CodeSystem/discharge-disposition"
                }
            ]
        }
    }
}

```

### Output OMOP tables

+ VISIT_OCCURRENCE

| visit_occurrence_id | person_id | visit_concept_id| visit_start_date| visit_start_datetime | visit_end_date| visit_end_datetime | visit_type_concept_id | visit_source_value | fhir_logical_id | fhir_identifier |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| 1| 1 |9201| 2018-02-13| 2018-02-13 10:57:00|2018-02-23 | 2018-02-23 00:21:00| 32817 | cid.001 | enc-cid.001 | enc-cid.001 |

+ POST_PROCESS_MAP

Information for observation_period
|data_id|type|data_one|data_two|omop_id|omop_table|
|----|----|----|----|----|----|
| 1 | ENCOUNTER | 2018-02-13 | 2018-02-23 | 1 | observation_period |

Information for diagnosis rank
|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|
| 2 | ENCOUNTER | con-id-1:con-id-1 | 2:32908 | 0 | rank | enc-cid.001 | enc-cid.001 |

Information for diagnosis use
|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|
| 3 | ENCOUNTER | con-id-1:con-id-1 | billing:0 | 0 | use | enc-cid.001 | enc-cid.001 |

Information for observation (discharge reason)
| id| type | data_one | data_two | omop_id | omop_table | fhir_logical_id | fhir_identifier |
| ---- | ---- | ---- | ---- |---- | ---- | ---- | ---- |
| 4 | ENCOUNTER| 2018-02-23 00:21:00;1 | 09 |1|discharge_reason| enc-cid.001 | enc-cid.001 |
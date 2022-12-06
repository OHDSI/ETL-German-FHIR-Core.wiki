# Medication Mapping

![fhir-to-omop-Medication](https://user-images.githubusercontent.com/111486373/205885102-6539912d-6c47-432e-8d53-4cdc00bdb7f2.png)

The content of medication resources is not directly used to fill an already existing table in OMOP. The reason for this is that the DRUG_STRENGTH table is already filled with the vocabulary for medications.

However, the MedicationMapper is used to obtain information about the ATC code of an administered medication. Therefore a new table in the "cds_etl_helper" schema called "MEDICATION_ID_MAP" is created. This table contains the mapping between the `fhir_logical_id` and `fhir_identifier` of a medication resource and the ATC code of the medication.

When processing MedicationAdministration/MedicationStatement resources, the table "MEDICATION_ID_MAP" is used. Each MedicationAdministration/MedicationStatement resource contains a reference to a medication resource. This reference (`fhir_logical_id` or `fhir_identifier` of the medication resource) can be used to search for the corresponding ATC code in the table.

## Medication to MEDICATION_ID_MAP
| FHIR | FHIR - required | OMOP | OMOP - required | Comments |
| :------: | :------: | :------: | :------: | ------ |
| | | fhir_omop_id | | This id is generated for each medication resource automatically. |
| | | type | | default value: "MEDICATION" |
| id | | fhir_logical_id | | prefix "med-"|
| identifier.value | | fhir_identifier | | prefix "med-" |
| | | omop_id | | This id is generated for each medication resource manually. |
| code.coding.code | | atc | | ATC-Code <br> WHERE system = "http://fhir.de/CodeSystem/dimdi/atc" |

## Example

### Input Medication Resource

```json
{
   "id":"id-d10af0f92b077d2d",
   "code":{
      "coding":[
         {
            "code":"J02AC04",
            "system":"http://fhir.de/CodeSystem/dimdi/atc",
            "version":"ATC/DDD Version 2020"
         }
      ]
   },
   "meta":{
      "source":"#p21"
   },
   "status":"active",
   "identifier":[
      {
         "value":"id-d10af0f92b077d2d",
         "system":"https://miracum.org/fhir/NamingSystem/identifier/P21SurrogateMedicationId"
      }
   ],
   "ingredient":[
      {
         "itemCodeableConcept":{
            "coding":[
               {
                  "code":"J02AC04",
                  "system":"http://fhir.de/CodeSystem/dimdi/atc"
               },
               {
                  "code":"6TK1G07BHZ",
                  "system":"http://fdasis.nlm.nih.gov"
               },
               {
                  "code":"29576",
                  "system":"http://fhir.de/CodeSystem/ask"
               },
               {
                  "code":"171228-49-2",
                  "system":"urn:oid:2.16.840.1.113883.6.61"
               }
            ]
         }
      }
   ],
   "resourceType":"Medication"
}
```

### Output OMOP table
+ MEDICATION_ID_MAP

|fhir_omop_id|type|fhir_logical_id|fhir_identifier|omop_id|atc|
|----|----|----|----|----|----|
|1|MEDICATION|med-id-d10af0f92b077d2d|med-id-d10af0f92b077d2d|1|J02AC04|
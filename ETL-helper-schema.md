# cds_etl_helper schema
To prevent RAM overload and remain efficient during the transformation of FHIR resources to OMOP CDM, we created a helper schema called `cds_etl_helper`. This schema is only used for the ETL process and not for analytic purposes. Consequently, it has no impact on the analysis of observational data in OMOP CDM using OHDSI tools like ATLAS. The schema contains two tables called `post_process_map` and `medication_id_map` and three materialized views called `icd_snomed_domain_lookup`, `snomed_race_standard_lookup` and `snomed_vaccine_standard_lookup`. The following sections describe the tables and materialized views in more detail.


## **Tables**
**post_process_map**

The table `post_process_map` represents a cache of clinical data extracted from FHIR resources. It only stores clinical data with a complex mapping to OMOP CDM, e.g. the relationship between primary and secondary diagnosis (see table below) or the calculation of observation_periods. The table consist of the following columns:  

| Column| description | example |
| :------: | :------: | :------: |
| data_id | This id is generated for each record automatically. | 1 |
| type | Type of the FHIR resource | CONDITION|
| data_one | To be transformed data | I63.1:Condition |
| data_two | To be transformed data |G46.4*:Condition |
| omop_id | (concept_)ID in OMOP CDM to identify corresponding entities (e.g. person_id) | 10|
| omop_table | Meta information about the type of clinical data | primary_secondary_icd |
|fhir_logical_id| Logical id of the FHIR resource| con-123|
|fhir_identifier| Identifier of the FHIR resource| con-123 |

The table is filled during the ETL process. The data in the table is subsequently extracted and transformed by Structured Query Language (SQL) scripts. Using this approach, data recombination from different FHIR resources can be performed at the database level. Considering the performance of the ETL-process, the post-processing is executed as the final Step of the ETL process.

**medication_id_map**

The content of FHIR medication resources is not directly used to fill an already existing table in OMOP CDM. The reason for this is that the drug_strength table is already filled with the vocabulary for medications. However, the MedicationMapper is used to obtain information about the ATC code of an administered medication. Therefore a new table called `medication_id_map` is created. This table contains the mapping between the fhir_logical_id and fhir_identifier of a FHIR medication resource and the ATC code of the medication. The following table describes the columns of the medication_id_map in more detail:

| Column| description | example |
| :------: | :------: | :------: |
| fhir_omop_id | This id is generated for each record automatically. | 1 |
| type | Type of the FHIR Medication resource | MEDICATION|
|fhir_logical_id| Logical id of the FHIR Medication resource| med-123|
|fhir_identifier| Identifier of the FHIR Medication resource| med-123 |
|atc| ATC code extracted from the FHIR Medication resource | N02BH10 |


## **Materialized Views**
The materialized views facilitate the mappings from non-standard-concepts to standard-concepts in the concept_relationship table (relationship_id = ‘Maps to’). By using the materialized views we reduce the lookup complexity and the associated impact of the ETL performance. 

**icd_snomed_domain_lookup**

The `icd_snomed_domain_lookup` view contains the mapping of non-standard ICD10GM codes (International Classification of Diseases, Tenth Revision, German Edition) to standard SNOMED codes. 

**snomed_race_standard_lookup**

The `snomed_race_standard_lookup` view contains the mapping of non-standard ethnic groups codes (SNOMED) (FHIR ValueSet = https://simplifier.net/packages/de.gecco/1.0.5/files/415363) to standard Race codes.

**snomed_vaccine_standard_lookup**

The `snomed_vaccine_standard_lookup` view contains the mapping of non-standard vaccine codes (SNOMED) (FHIR ValueSet = https://simplifier.net/packages/de.gecco/1.0.5/files/415198) to standard RxNorm codes.
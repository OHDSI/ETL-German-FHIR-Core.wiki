# cds_etl_helper


## **Tables**
**post_process_map**

To prevent RAM overload and remain efficient, we created a helper table called POST_PROCESS_MAP in the OMOP CDM database that is filled during the transformation process. The data in the table is subsequently extracted and transformed by Structured Query Language (SQL) scripts (see example in supplementary file S1). Using this approach, data recombination from different FHIR resources can be performed at the database level. Considering the performance of the ETL-process, this will be executed as the final Step.

**medication_id_map**

## **Materialized Views**
**icd_snomed_domain_lookup**

**snomed_race_standard_lookup**

**snomed_vaccine_standard_lookup**
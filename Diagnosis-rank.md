# Diagnosis rank

> The information of whether a diagnosis is primary or secondary is stored in Encounter FHIR resource. This information is recorded in `cds_etl_helper.POST_PROCESS_MAP`.

The SQL script is loaded at the very end of the job, so that the information whether a diagnosis is primary or secondary could be added to `CONDITION_OCCURRENCE`, `PROCEDURE_OCCURRENCE`, `MEASUREMENT` and `OBSERVATION` in OMOP.

:information_source: The associated SQL script in the ETL process is currently commented out and is undergoing a refactoring due to performance issues.

# Example

## POST_PROCESS_MAP

|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|
|2|ENCOUNTER|con-id-1:con-id-1|2:32908|0|rank|enc-cid.001|enc-cid.001|

The column `omop_id` is a flag indicating whether the diagnosis and its rank information was written to OMOP CDM (0 -> not written; > 0 -> written).

# SQL script

```sql


```
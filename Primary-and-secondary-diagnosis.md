# Primary and secondary diagnosis

:information_source: The relationship between primaryICD and secondaryICD is stored in FACT_RELATIONSHIP table.

:information_source: The original data is written in the `cds_etl_helper.POST_PROCESS_MAP` table, which was read from Encounter FHIR resource. 

## POST_PROCESS_MAP to FACT_RELATIONSHIP
| OMOP (source)| OMOP (target) | OMOP (target) - required | Comments |
| :------: | :------: | :------: | ------ |
| omop_table | domain_concept_id_1 | :heavy_check_mark: | domain :star:|
| omop_table | fact_id_1 | :heavy_check_mark: | ID of this ICD code in CONDITION_OCCURRENCE table|
| omop_table | domain_concept_id_2 | :heavy_check_mark: | domain :star:|
| omop_table | fact_id_2 | :heavy_check_mark: |ID of this ICD code in CONDITION_OCCURRENCE table|
|  | relationship_concept_id | :heavy_check_mark: | IF `fact_id_1` is from a *primary* ICD -> Has associated finding (44818770) SNOMED <br> IF `fact_id_1` is from a *secondary* ICD -> Associated finding of (44818868 ) SNOMED |

:star: Domain mapping table

| Domain | ID | Comments|
| :------: | :------: |----|
| Condition | 19 | If the domain_id of the ICD code is `Condition`, this ICD Code is mapped to __CONDITION_OCCURRENCE__ table.|
| Observation | 27 |If the domain_id of the ICD code is `Observation`, this ICD Code is mapped to __OBSERVATION__ table.|
| Procedure | 10|If the domain_id of the ICD code is `Procedure`, this ICD Code is mapped to __PROCEDURE_OCCURRENCE__ table.|
| Measurement| 21|If the domain_id of the ICD code is `Measurement`, this ICD Code is mapped to __MEASUREMENT__ table.|

## Example

### POST_PROCESS_MAP

|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|
|1|CONDITION|J65:Condition|Z50.3:Procedure|1| primary_secondary_icd |con-id-2|con-id-2|

### FACT_RELATIONSHIP

|domain_concept_id_1|fact_id_1|domain_concept_id_2|fact_id_2|relationship_concept_id|
|----|----|----|----|----|
|19|7|10|1|44818770|
|10|1|19|7|44818868|

+ The `domain_concept_id` stands for the concept_id of different domains (for more details please see [Condition Mapping](Condition Mapping)).
+ The `fact_id` is the id of the table, where the ICD is written in.
+ The `relationship_concept_id` shows the relationship between the two ICDs:
   + `44818770` <-> PrimaryICD   :   SecondaryICD
   + `44818868` <-> SecondaryICD :   PrimaryICD

## SQL Script
```sql
 -- primary ICD and secondary ICD
DO
$$
DECLARE v_rowCount int;
BEGIN
WITH icdpair AS
(
    SELECT
        split_part(data_one, ':', 1)   AS primary_code
        , split_part(data_one, ':', 2) AS primary_domain
        , split_part(data_two, ':', 1) AS secondary_code
        , split_part(data_two, ':', 2) AS secondary_domain
        , fhir_logical_id
        --, fhir_identifier
    FROM cds_etl_helper.post_process_map
    WHERE type = 'CONDITION'
      AND omop_table = 'primary_secondary_icd'
)
, fact_relationship_map AS
(
    SELECT DISTINCT
        primary_code
        , primary_domain
        , d.domain_concept_id AS primary_domain_code
        , COALESCE(p.procedure_occurrence_id, c.condition_occurrence_id, m.measurement_id, o.observation_id) AS primary_id
        , secondary_code
        , secondary_domain
        , dd.domain_concept_id AS secondary_domain_code
        , COALESCE(pp.procedure_occurrence_id, cc.condition_occurrence_id, mm.measurement_id, oo.observation_id) AS secondary_id
    FROM icdpair ip
    LEFT JOIN cds_cdm.procedure_occurrence p
           ON ip.primary_code = p.procedure_source_value
          AND ip.fhir_logical_id = p.fhir_logical_id
          --AND ip.fhir_identifier = p.fhir_identifier
    LEFT JOIN cds_cdm.procedure_occurrence pp
           ON ip.secondary_code = pp.procedure_source_value
          AND ip.fhir_logical_id = pp.fhir_logical_id
          --AND ip.fhir_identifier = pp.fhir_identifier
    LEFT JOIN cds_cdm.condition_occurrence c
           ON ip.primary_code = c.condition_source_value
          AND ip.fhir_logical_id = c.fhir_logical_id
          --AND ip.fhir_identifier = c.fhir_identifier
    LEFT JOIN cds_cdm.condition_occurrence cc
           ON ip.secondary_code = cc.condition_source_value
          AND ip.fhir_logical_id = cc.fhir_logical_id
          --AND ip.fhir_identifier = cc.fhir_identifier
    LEFT JOIN cds_cdm.measurement m
           ON ip.primary_code = m.measurement_source_value
          AND ip.fhir_logical_id = m.fhir_logical_id
          --AND ip.fhir_identifier = m.fhir_identifier
    LEFT JOIN cds_cdm.measurement mm
           ON ip.secondary_code = mm.measurement_source_value
          AND ip.fhir_logical_id = mm.fhir_logical_id
          --AND ip.fhir_identifier = mm.fhir_identifier
    LEFT JOIN cds_cdm.observation o
           ON ip.primary_code = o.observation_source_value
          AND ip.fhir_logical_id = o.fhir_logical_id
          --AND ip.fhir_identifier = o.fhir_identifier
    LEFT JOIN cds_cdm.observation oo
           ON ip.secondary_code = oo.observation_source_value
          AND ip.fhir_logical_id = oo.fhir_logical_id
          --AND ip.fhir_identifier = oo.fhir_identifier
    LEFT JOIN cds_cdm.domain d
           ON ip.primary_domain = d.domain_id
    LEFT JOIN cds_cdm.domain dd
           ON ip.secondary_domain = dd.domain_id
)
, primary_insert AS
(
	INSERT INTO cds_cdm.fact_relationship
    (
        domain_concept_id_1
        , fact_id_1
        , domain_concept_id_2
        , fact_id_2
        , relationship_concept_id
    )
    SELECT
        primary_domain_code
        , primary_id
        , secondary_domain_code
        , secondary_id
        , 44818770
    FROM fact_relationship_map
    WHERE primary_id IS NOT NULL
      AND secondary_id IS NOT NULL
    RETURNING *
)
INSERT INTO cds_cdm.fact_relationship
(
    domain_concept_id_1
    , fact_id_1
    , domain_concept_id_2
    , fact_id_2
    , relationship_concept_id
)
SELECT
    domain_concept_id_2
    , fact_id_2
    , domain_concept_id_1
    , fact_id_1
    , 44818868
FROM primary_insert
;
GET DIAGNOSTICS v_rowCount = ROW_COUNT;
RAISE NOTICE 'Affected % rows in fact_relationship for primary and secondary ICD.',v_rowCount;
END;
$$;

```
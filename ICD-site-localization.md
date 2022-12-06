# ICD site localization

:information_source: The relationships between an ICD code and its site localization are written to FACT_RELATIONSHIP table as new records.

:information_source: The original data is written in the `cds_etl_helper.POST_PROCESS_MAP` table, which was read from Condition FHIR resource.

### POST_PROCESS_MAP to FACT_RELATIONSHIP 

(ICD code -> ICD site localization)
| OMOP (source) | OMOP (target) | OMOP (target) - required | Comments |
| :----------------: | :----------------: | :----------------: | ---------------- |
| data_two | domain_concept_id_1 | :heavy_check_mark: | domain :star: |
| data_two | fact_id_1 | :heavy_check_mark: | ID of this ICD code in * table |
| data_one | domain_concept_id_2 | :heavy_check_mark: | 27 |
| data_one | fact_id_2 | :heavy_check_mark: | ID of the ICD site localization record in OBSERVATION table |
| | relationship_concept_id | :heavy_check_mark: | IF `fact_id_1` is an ICD code -> Has finding site (SNOMED) (44818762) <br> IF `fact_id_1` is ICD site localization -> Finding site of (SNOMED) (44818860) |

:star: Domain mapping table

| Domain | ID | Comments|
| :------: | :------: |----|
| Condition | 19 | If the domain_id of the ICD code is `Condition`, this ICD Code is mapped to __CONDITION_OCCURRENCE__ table.|
| Observation | 27 |If the domain_id of the ICD code is `Observation`, this ICD Code is mapped to __OBSERVATION__ table.|
| Procedure | 10|If the domain_id of the ICD code is `Procedure`, this ICD Code is mapped to __PROCEDURE_OCCURRENCE__ table.|
| Measurement| 21|If the domain_id of the ICD code is `Measurement`, this ICD Code is mapped to __MEASUREMENT__ table.|

## Example

### Input POST_PROCESS_MAP
|data_id|type|data_one|data_two|omop_id|omop_table|fhir_logical_id|fhir_identifier|
|----|----|----|----|----|----|----|----|
| 2 | CONDITION | B:Observation | Z71:Condition | 1 | site_localization |con-id-1|con-id-1|

### OUTPUT FACT_RELATIONSHIP
|domain_concept_id_1|fact_id_1|domain_concept_id_2|fact_id_2|relationship_concept_id|
|----|----|----|----|----|
| 19 | 1 | 27 | 1 | 44818762 |
| 27 | 1 | 19 | 1 | 44818860 |

## SQL Script
```sql
-- ICD site localization
DO
$$
DECLARE v_rowCount int;
BEGIN
WITH icdsitelocalization AS
(
    SELECT
        split_part(data_one, ':', 1) AS site_localization
        , split_part(data_one, ':', 2) AS site_localization_domain
        , split_part(data_two, ':', 1) AS icd_code
        , split_part(data_two, ':', 2) AS icd_domain
        , fhir_logical_id
        --, fhir_identifier
    FROM cds_etl_helper.post_process_map
    WHERE type = 'CONDITION' AND omop_table = 'site_localization'
)
, fact_relationship_map AS
(
    SELECT DISTINCT
        sl.icd_code
        , sl.icd_domain
        , d.domain_concept_id AS icd_domain_code
        , coalesce(p.procedure_occurrence_id, c.condition_occurrence_id, m.measurement_id, o.observation_id) AS icd_id
        , sl.site_localization
        , sl.site_localization_domain
        , dd.domain_concept_id AS site_domain_code
        , oo.observation_id AS site_localization_id
    FROM icdsitelocalization sl
    LEFT JOIN procedure_occurrence p
           ON sl.icd_code = p.procedure_source_value
          AND sl.fhir_logical_id = p.fhir_logical_id
          --AND sl.fhir_identifier = p.fhir_identifier
    LEFT JOIN condition_occurrence c
           ON sl.icd_code = c.condition_source_value
          AND sl.fhir_logical_id = c.fhir_logical_id
          --AND sl.fhir_identifier = c.fhir_identifier
    LEFT JOIN measurement m
           ON sl.icd_code = m.measurement_source_value
          AND sl.fhir_logical_id = m.fhir_logical_id
          --AND sl.fhir_identifier = m.fhir_identifier
    LEFT JOIN observation o
           ON sl.icd_code = o.observation_source_value
          AND sl.fhir_logical_id = o.fhir_logical_id
          --AND sl.fhir_identifier = o.fhir_identifier
    LEFT JOIN observation oo
           ON sl.site_localization = oo.observation_source_value
          AND sl.fhir_logical_id = oo.fhir_logical_id
         -- AND sl.fhir_identifier = oo.fhir_identifier
    LEFT JOIN domain d
           ON sl.icd_domain = d.domain_id
    LEFT JOIN domain dd
           ON sl.site_localization_domain = dd.domain_id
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
        icd_domain_code
        , icd_id
        , site_domain_code
        , site_localization_id
        , 44818762
    FROM fact_relationship_map
    WHERE icd_id IS NOT NULL
      AND site_localization_id IS NOT NULL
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
    , 44818860
FROM primary_insert;
GET DIAGNOSTICS v_rowCount = ROW_COUNT;
RAISE NOTICE 'Affected % rows in fact_relationship for ICD site localization.',v_rowCount;
END;
$$;

```
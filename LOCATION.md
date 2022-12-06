> Inserts LOCATION table and updates location_id column in PERSON table as post-processing to prevent `dead lock` error.
> Inserts LOCATION table with information from `History of travel` (GECCO Observation FHIR profile).

# Mappings
## POST_PROCESS_MAP to LOCATION
| OMOP (source)| OMOP (target) | OMOP (target) - required | Comments |
| :------: | :------: | :------: | ------|
|  | location_id | :heavy_check_mark: | This id is generated for each patient resource manually. |
| data_two | address_1| | |
| data_two | address_2| | This column will be filled with address data, if the address_1 column reaches its capacity (varchar(50))|
| data_one | city | | |
| data_one | state | | |
| data_one | zip | | |
| data_two | county | | |
| | location_source_value | | The value of this column combines the values from `zip` and `city` with a space in between |

# Example
## Input POST_PROCESS_MAP

| id| type | data_one | data_two | omop_id | omop_table | fhir_logical_id | fhir_identifier |
| ---- | ---- | ---- | ---- |---- |---- |---- |---- |
| 1 | PATIENT| 10178;Berlin;DA | Anna-Louisa-Karsch Str. 2 ;DE-BE||LOCATION| pat-pid.001 | pat-pid.001 |

## Output tables
### LOCATION

| location_id | address_1 | address_2| city |state| zip |county| location_source_value |
| ---- | ---- | ---- | ---- |---- | ---- |---- | ---- |
| 1 | Anna-Louisa-Karsch Str. 2 | |Berlin|DA|10178|DE-BE| 10178 Berlin |

### PERSON

| person_id | gender_concept_id | year_of_birth | month_of_birth | day_of_birth | race_concept_id | ethnicity_concept_id | person_source_value | gender_sorce_value | fhir_logical_id | fhir_identifier |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----| ---- | ---- | ---- |
| 1 | 8507 | 2003 | 1 | 1 | 4218674 | 0 | pid.001 | MALE | pat-pid.001 | pat-pid.001 |

## SQL Script

```sql
-- upsert into location
DO
$$
DECLARE v_rowCount int;
BEGIN
WITH post_locations AS
(
    SELECT DISTINCT
        SUBSTRING(Split_part(data_one, ';', 2) FOR 50) AS city
        , SUBSTRING(Split_part(data_one, ';', 1) FOR 9) AS zip
        , SUBSTRING(concat(Split_part(data_one, ';', 1),' ',Split_part(data_one, ';', 2)) FOR 50) AS source_value
        , SUBSTRING(Split_part(data_one, ';', 3) FOR 2) AS country
        , SUBSTRING(Split_part(data_two,';',1) FOR 50)  AS line1
        , SUBSTRING(Split_part(data_two,';',1),51,101)  AS line2
        , SUBSTRING(Split_part(data_two,';',2) FOR 20)  AS county
    FROM cds_etl_helper.post_process_map
    WHERE omop_table = 'LOCATION'
)
, new_locations AS
(
    SELECT
        pl.city
        , pl.zip
        , pl.source_value
        , pl.country
        , pl.line1
        , pl.line2
        , pl.county
    FROM post_locations pl
    LEFT JOIN cds_cdm.location l
           ON l.location_source_value = pl.source_value
    WHERE l.location_id IS NULL
)
INSERT INTO cds_cdm.location
    (
        city
        , zip
        , location_source_value
        , state
        , address_1
        , address_2
        , county
    )
SELECT
    city
    , zip
    , source_value
    , country
    , line1
    , line2
    , county
FROM
    new_locations
;
GET DIAGNOSTICS v_rowCount = ROW_COUNT;
RAISE NOTICE 'Upserted % rows in location.',v_rowCount;
END;
$$;

-- update location_id in person table
DO
$$
DECLARE v_rowCount int;
BEGIN
WITH location_reference AS
(
    SELECT
        split_part(data_one,';',1) as zip
        , substring(split_part(data_one,';',2) for 50) as city
        , fhir_logical_id
        --, fhir_identifier
    FROM cds_etl_helper.post_process_map
    WHERE omop_table = 'LOCATION'
)
, reference AS
(
    SELECT
        lr.zip
        , lr.city
        , lr.fhir_logical_id
        --, lr.fhir_identifier
        , l.location_id
    FROM location_reference lr
    LEFT JOIN cds_cdm.location l
           ON l.city = lr.city
          AND l.zip = lr.zip
)
UPDATE person
   SET location_id = r.location_id
FROM reference r
WHERE (r.fhir_logical_id = person.fhir_logical_id)
   --OR (r.fhir_identifier = person.fhir_identifier)
;
GET DIAGNOSTICS v_rowCount = ROW_COUNT;
RAISE NOTICE 'Updated % rows in person.',v_rowCount;
END;
$$;

```
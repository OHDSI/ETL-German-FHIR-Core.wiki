:information_source: Start this ETL job for intial load!

The ETL job FHIR-to-OMOP can be executed as bulk load. If the job runs as bulk load, all previously filled tables in OMOP CDM will be truncated at the beginning. In addition, the CARE_SITE table is filled with data from `CARE_SITE.csv`, and the SOURCE_TO_CONCEPT_MAP table is filled with data from `SOURCE_TO_CONCEPT_MAP.csv`.

In general the bulk load is used as initial load to read all FHIR resources from FHIR Gateway and writes them to OMOP CDM. All resources in FHIR Gateway marked as 'deleted' will be ignored. To respect referencing between FHIR resources, the resources are processed in a specific order depending on their type. The following graph shows the processing order of the resources:

```mermaid
graph LR;
  Patient-->Versorgungsfall/Verwaltungsfall-->Fachabteilungsfall-->Medication-->MedicationStatement-->MedicationAdministration-->Condition-->Observation-->Procedure; 

```

❗ MedicationStatement ❗

Reading, processing and writing of MedicationStatement resources to OMOP CDM depends on the `APP_WRITEMEDICATIONSTATEMENT_ENABLED` parameter in the config file. If the parameter is set `true`, MedicationStatement resources will be considered during the ETL process. Otherwise (`false`) they will not be processed by the ETL process.

## Single Step
Since it is possible, that the MII FHIR profiles will be changed from time to time, for saving some transformation time the ETL process provides a `single step` function. This function is able to transform only one type of FHIR resource at a time.

Set the parameter `APP_STARTSINGLESTEP` in the `.env` file with one of the following values to transform the desired FHIR resources to trigger the single step function:
`Observation`, `Condition`, `MedicationAdministration`, `MedicationStatement`, `Medication`, `DepartmentCase` or `Procedure`
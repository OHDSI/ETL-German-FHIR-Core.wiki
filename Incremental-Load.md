:information_source: Start this ETL Job for incremental load

The ETL job FHIR-to-OMOP can be executed as incremental load. The incremental load is used to load FHIR resources from FHIR Gateway to OMOP CDM that have been changed (inserts, updates, deletions) since the last bulk load or incremental load. To ensure that the ETL job only uses the new, changed or deleted resources, the resources in the FHIR Gateway are filtered using the `last_updated_at` column. Because filtering is based on the **DATA_BEGINDATE** and **DATA_ENDDATE** parameters in the `sample.env` file, both parameters have to be adjusted before running the ETL job.

When the job runs as incremental load, each FHIR resource read in must be checked to see if it marked as 'deleted'. For Patient, Encounter (Supply/Administrative Case) and Medication resources will be checked for existence and the updates are performed on the existing record in OMOP CDM. If the resource is marked as deleted, this record in OMOP and all other records referenced to this record will be deleted from OMOP CDM.
For all other resources, the update is done by deleting the old record in OMOP CDM and writing the read resource as a new record to OMOP CDM. If the resource is marked as deleted, no further tranformation will be occured after the deletion.
That is the reason why processing FHIR resources during incremental load is more complex than bulkload. 

The special feature of OMOP CDM is that the primary keys (e.g. person_id) of the tables are automatically generated independently of the identifiers used in FHIR. This means that after transforming FHIR resources to OMOP CDM, the identifying data for linking to other FHIR resources will be lost. For this reason, it is necessary to store the mapping of identifiers used in FHIR with ids used in OMOP CDM. The tables in OMOP CDM do not provide the possibility to store id as well as identifier of FHIR resources. Therefore, our approach was to create two new columns in the tables in OMOP CDM called `fhir_logical_id` and `fhir_identifier`. These columns can be used to store meta information about id and identifier of the respective FHIR resource. In addition, a prefix is added to `fhir_logical_id` and `fhir_identifier` when processing, (e.g. `pat-` for patient resources) to specify the FHIR resource type from which the record in OMOP CDM originates.

The following sections provide an overview of the data flow and processing of resources during incremental load.

# Data flow

## Patient
<p>
<details>
<summary> Show data flow of Patient resources </summary>

---
When a Patient resource is read in, the job first checks whether this Patient resource is marked as 'deleted'. If so, this Patient record in OMOP CDM and all other records referenced to this will be delted. If not, the job checks whether this Patient resource already exists in OMOP CDM. This is done in the PERSON table using `fhir_logical_id` or `fhir_identifier`. If the Patient resource already exists in OMOP CDM, an update will take place in OMOP CDM based on the corresponding `person_id`. If the Patient resource does not exist in OMOP CDM, it will be written to OMOP CDM as a new resource.

![inkrementellesLaden-Patient](https://user-images.githubusercontent.com/111486373/205902348-a2e38bdf-9daf-441d-b6e8-0fd5864d1182.png)

</details>
</p>

## Supply/Administrative Case
<p>
<details>
<summary> Show data flow of Encounter resources </summary>

---
When an Encounter resource is read in, the job first checks whether this Encounter resource is marked as 'deleted'. If so, this Encounter record in OMOP CDM and all other records referenced to this will be delted. If not, the job checks whether the referenced Patient resource already exists in OMOP CDM. This is done in the PERSON table using `fhir_logical_id` or `fhir_identifier` from the referenced FHIR Patient resource. If the referenced Patient resource already exists in OMOP CDM, the existing `person_id` will be used. Otherwise the Encounter resource is skipped.

Next, the job checks if the Encounter resource already exists in OMOP CDM. This is done in the VISIT_OCCURRENCE table using `fhir_logical_id` or `fhir_identifier`. If the Encounter resource does not exist in OMOP CDM, it will be written to OMOP CDM as a new resource. If the Encounter resource already exists in OMOP CDM, an update will take place in OMOP CDM based on the corresponding `visit_occurrence_id`.

![inkrementellesLaden-Encounter](https://user-images.githubusercontent.com/111486373/205902389-0a61ba0d-12db-4cb6-89c3-f8f4838501de.png)

</details>
</p>

## Medication
<p>
<details>
<summary> Show data flow of Medication and MedicationAdministration/MedicationStatement resources </summary>

---
### Medication

When a Medication resource is read in, the job first checks whether this Medication resource already exists in OMOP CDM. This is done in the MEDICATION_ID_MAP table using `fhir_logical_id` or `fhir_identifier`. If the Medication resource does not yet exist in OMOP CDM, it will be written to OMOP CDM as a new resource. If the Medication resource already exists in OMOP CDM, an update will take place in MEDICATION_ID_MAP. 

### MedicationAdministration/MedicationStatement

When a MedicationAdministration/MedicationStatement resource is read in, the job first tries to delete possible already existing records in OMOP CDM for this resource. This is done in `DRUG_EXPOSURE` table using `fhir_logical_id` or `fhir_identifier` of the read resource.


Next, it checks whether the referenced Medication resource already exists in OMOP CDM. This is done in the MEDICATION_ID_MAP table using `fhir_logical_id` or `fhir_identifier`. If the referenced Medication resource already exists in OMOP CDM, the ATC-code from the column `atc` is used for further processing of the MedicationAdministration/MedicationStatement resource.

If the referenced Medication resource is not yet available in OMOP CDM, the Medication reference of the MedicationAdministration/MedicationStatement resource is set as `drug_source_value` in DRUG_EXPOSURE. After all resources have been processed, post-processing takes place. During a next incremental loading, the referenced Medication resource is searched in the MEDICATION_ID_MAP table using the Medication reference in `drug_source_value`. If this Medication resource exists in OMOP CDM, an update in DRUG_EXPOSURE takes place.

![inkrementellesLaden-Medication](https://user-images.githubusercontent.com/111486373/205902432-942f0d7c-2291-473d-8e2f-16aa3748a77a.png)

</details>
</p>

## Department Case, Procedure, Observation, MedicationAdministration, MedicationStatement, Condition
<p>
<details>
<summary> Show data flow of Encounter, Procedure, Observation, MedicationAdministration, MedicationStatement and Condition resources </summary>

---
When an Encounter/Procedure/Observation/MedicationAdministration/MedicationStatement/Condition resource is read in, the job first tries to delete possible already existing records in OMOP CDM using `fhir_logical_id` or `fhir_identifier`. If the resource is marked as 'deleted', no further transfomation will be occured. Otherwise the read resource is processed as a new resource (analog bulk load).

The job checks whether the referenced Patient resource already exists in OMOP CDM. This is done in PERSON and table using `fhir_logical_id` or `fhir_identifier`. If the referenced Patient resource is not available in OMOP CDM, the read Encounter/Procedure/Observation/MedicationAdministration/MedicationStatement/Condition resource is skipped. If the referenced Patient resource already exists in OMOP CDM, the existing `person_id` will be used. After this step, the further processing of the read resource is done analog to bulk load.

![inkrementellesLaden-Others](https://user-images.githubusercontent.com/111486373/205903180-6c20826f-d12e-4520-a917-cbf6e69b8f69.png)

</details>
</p>
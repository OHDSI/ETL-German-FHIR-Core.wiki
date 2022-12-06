# Participation in international studies using OMOP
It is possible to use this FHIR-to-OMOP ETL job to fill OMOP CDM and participate in an international studies.
For example [EHDEN](https://www.ehden.eu/).

# Adjusting concept_ids to be conform to OHDSI international standards
After the [ITTM](https://www.ittm-solutions.com/) team reviewed our mapping tables, they have suggested some changes on concept_ids to stay OHDSI conform. In order to support a specific use case in Germany ([UC1: Clinical Trials Recruitment Support System](10.3233/SHTI200142 )) and stay OHDSI conform at the same time, we offer a SQL script to change the concept_ids.

The following table shows the different usage of **\*_type_concept_id** between UC1 and EHDEN.

| Catgeory of the Observation FHIR resource| UC1 |EHDEN|
| ------ | ------ |------ |
| vital-signs| 44806924 (Vital signs chart) |32817 (EHR)|
|laboratory|32856 (Lab)| 32856 (Lab)|
| procedure <br>imaging<br>therapy<br>activity<br>| 0 (No matching concept)|32817 (EHR)|
|survey|32883 (Survey)|32883 (Survey)|
|social-history|32865 (Patient self-report)|32865 (Patient self-report)	|
|exam| 44818701 (From physical examination)|32817 (EHR) |
|_NULL_|32817 (EHR)|32817 (EHR)|

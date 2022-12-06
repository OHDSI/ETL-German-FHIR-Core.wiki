> The frequently asked questions about FHIR-to-OMOP Job are listed on this page.

<p>
<details>
<summary>Q: Which tables are emptied when the job is started as bulkload?</summary>

When the job is started as bulkload, the following tables are emptied in OMOP CDM:

in cds_cdm schema
- PERSON
- DEATH
- LOCATION
- VISIT_OCCURRENCE
- VISIT_DETAIL
- OBSERVATION_PERIOD
- OBSERVATION
- MEASUREMENT
- CONDITION_OCCURRENCE
- FACT_RELATIONSHIP
- PROCEDURE_OCCURRENCE
- DRUG_EXPOSURE

in cds_etl_helper schema
- MEDICATION_ID_MAP
- POST_PROCESS_MAP

</details>
</p>

<p>
<details>
<summary>Q: What date range should I set?</summary>
<details>
<summary>If you have only daily updated data in FHIR Gateway</summary>

Use the default setting, so that the ETL process will read all data in FHIR Gateway without filtering by the values from last_updated_at.

</details>
<details>
<summary>If you have all data in FHIR Gateway</summary>

Set the DATA_BEGINDATE and DATA_ENDDATE as set the date as you wish.

For example

DATA_BEGINDATE=2022-01-01

DATA_ENDDATE=2022-01-01

this date range will be translate to: 2022-01-01 00:00:00 to 2022-01-01 23:59:59
</details>
</details>
</p>

<p>
<details>
<summary>Q: When can I run the ETL process with SingleStep function?</summary>

The SingleStep function works only when the ETL process runs as BulkLoad. 

You have to be sure, that all data are existing in FHIR Gateway (not only the daily updated data!). The SingleStep function will clean up the corresponding tables/data in OMOP CDM before the transformation.
</details>
</p>

<p>
<details>
<summary>Q: How can I use FHIR server as source?</summary>

Set the URL, user name and password of your FHIR server in the `.env` file

```
DATA_FHIRSERVER_BASEURL=http://localhost:8080/fhir
DATA_FHIRSERVER_USERNAME=username
DATA_FHIRSERVER_PASSWORD=password
```

</details>
</p>

<p>
<details>
<summary>Q: What should I do, if I get a 'TimeOut' error from FHIR server?</summary>

Try to set following parameters with smaller values

```
BATCH_CHUNKSIZE=5000
BATCH_PAGINGSIZE=200000
```

And at the same time set following parameters with bigger values

```
DATA_FHIRSERVER_CONNECTIONTIMEOUT=3000
DATA_FHIRSERVER_SOCKETTIMEOUT=3000
```

</details>
</p>

<p>
<details>
<summary>Q: What should I do, if I get a 'Certificate' error?</summary>

If you FHIR server does not requires a Certificate, you must comment out the following lines in `docker-compose.yml` file

```
volumes:
      - ./cacerts:/etc/ssl/certs/java/cacerts
```

</details>
</p>

<p>
<details>
<summary>Q: Why do I have more condition data in OMOP CDM than in FHIR?</summary>

This is because the ICD10GM codes can be mapped to four different domains in OMOP CDM.
For more details please see [Condition](Condition Mapping).

</details>
</p>

<p>
<details>
<summary>Q: What should I do, if I want to execute an older version of the ETL-process?</summary>

Change the value in the following line in `.env` file with the desired version:

```
IMAGE_TAG=v1.16.1
```

</details>
</p>
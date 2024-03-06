Welcome to the data-brewery-pipeline wiki!

Each pipeline run creates a new parquet partition (date_request=YYYYMMDD_hhmmss folder) of the obtained data in each data lake layer(1:Bronze, 2:Silver and 3:Gold).

Bucket folders for Dataproc cluster metainfo, pyspark code and the data lake:

![buckets_001](https://github.com/Lesseux/data-brewery-pipeline/assets/64799181/90f16f88-6d7d-4538-a363-926c3399e470)

GCP Composer V2 enviroment:

![composer_v2_enviroment](https://github.com/Lesseux/data-brewery-pipeline/assets/64799181/ec65cfe8-2d48-4c65-a43a-566deac4c6de)

Dag folder: 

![buckets_002](https://github.com/Lesseux/data-brewery-pipeline/assets/64799181/e489d3c2-c54c-4a40-8524-8a09c98e0682)

Airflow UI showing DAG graph after a succesfull run:

![airflow_dag_diagram](https://github.com/Lesseux/data-brewery-pipeline/assets/64799181/d2a1bce3-5599-4caa-97cc-6f5900360a8f)

Dataproc job details:

![dataproc_job_details](https://github.com/Lesseux/data-brewery-pipeline/assets/64799181/20b36917-b84c-462d-b350-fe8c845dfb41)

Resulting data:
data_lake_1:

data_lake_2:

data_lake_3:


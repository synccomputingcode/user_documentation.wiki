Obtaining cluster and Apache Spark configuration recommendations requires the Apache Spark event logs.

To enable storing the event logs to an accessible Google cloud storage requires adding specific properties during cluster creation.  

Example below is using the gcloud command line:  
```
gcloud dataproc clusters create {cluster-name} \
    --region={region} \
    --image-version={version} \
    --enable-component-gateway \
    --properties='dataproc:job.history.to-gcs.enabled=true,
spark:spark.history.fs.logDirectory=gs://{bucket-name}/{directory}/spark-job-history,
spark:spark.eventLog.dir=gs://{bucket-name}/{directory}/spark-job-history'
```

If the Dataproc REST API is employed, the an example snippet below in the cluster 
```
    "softwareConfig": {
        "properties": {
            "spark.history.fs.logDirectory": "gs://{bucket-name}/{directory}/spark-job-history",
            "spark.eventLog.dir": "gs://{bucket-name}/{directory}/spark-job-history"
        }
    }
```
See guidance in GCP Dataproc documentation [here](https://cloud.google.com/dataproc/docs/concepts/jobs/history-server#set_up_a_job_cluster).

# Collecting Spark Event Logs  

Obtaining the Spark History Server event logs requires enabling the cluster log delivery.  In other words, if it is not turned on, you would have to update the settings on your jobs/clusters to enable it.  

There are two ways to do so as hinted in the Databricks [docs](https://docs.databricks.com/clusters/configure.html#cluster-log-delivery-1).  

1. Through the console by setting the Cluster Log Path, with either an s3 or dbfs destination, under Advanced Options
https://docs.databricks.com/_images/log-delivery-aws.png

2.  Or with an insertion to the new cluster entry of the cluster config json that is used to create clusters.  It would be akin to inserting something like the below.  To save to s3 involves replacing the below `dbfs` parameter with an `s3` parameter.

```
"cluster_log_conf": {
        "dbfs": {
            "destination": "dbfs:/cluster-logs"
        }
    }
```

For example, the relevant event log file in the path below.  The parts in {} may vary from job to job

dbfs:/cluster-logs/{cluster_job_identifier}/eventlog/{another_cluster_job_identifier}/{numeric_identifier}/eventlog
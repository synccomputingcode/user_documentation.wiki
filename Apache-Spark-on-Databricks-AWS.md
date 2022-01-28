
# Collecting Spark Event Logs  

The only way to get the Spark History Server event logs is to enable the cluster log delivery.  In other words, if it is not turned on, you would have to update the settings on your jobs/clusters to enable it.  

There are two ways to do so as hinted in the Databricks docs (https://docs.databricks.com/clusters/configure.html#cluster-log-delivery-1).  

1. Through the console by setting the Cluster Log Path, with either an s3 or dbfs destination, under Advanced Options
image.png  

2.  Or with an insertion to the new cluster entry of the cluster config json that is used to create clusters.  I believe you folks mention you use this method.  It would be akin to inserting something like the below.

```"cluster_log_conf": {
        "dbfs": {
            "destination": "dbfs:/cluster-logs"
        }
    }```

I ran a job with the above destination and found the relevant event log file in the path below.  The parts in blue may vary from job to job.

dbfs:/cluster-logs/0930-211444-wrapt500/eventlog/0930-211444-wrapt500_10_193_249_135/5679826758380769330/eventlog
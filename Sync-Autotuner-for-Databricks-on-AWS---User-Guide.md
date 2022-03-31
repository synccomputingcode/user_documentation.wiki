Below is a guide to help you through receiving a set of predictions from the Sync Autotuner for Databricks on AWS. The below assumes you have registered as a user, and been granted free trial access.

1. Select the Databricks on AWS tile from the "Start" tab. This will bring you to the screen where you can provide input data to the Autotuner. 

![Spark on AWS](https://user-images.githubusercontent.com/1730755/160964454-83f2b444-f20b-4962-9650-9a60d32fd5a1.png)

2. Select your AWS Compute Type. If you aren't sure, you can review the Databricks pricing page here: https://databricks.com/product/aws-pricing

![add compute type](https://user-images.githubusercontent.com/1730755/160964459-252c14bd-93e3-44e1-b6e6-e31743b64eee.png)

3. Upload your event log file. The Autotuner supports compressed (.tar.gz, .gz, .zip, .log) and uncompressed logs. If you have multiple rollover log files, please compress them into one file for upload. If you aren't sure how to access the correct Spark Event Logs, see guidance here: https://github.com/synccomputingcode/user_documentation/wiki/Apache-Spark-on-Databricks-(AWS,-Azure,-or--GCP)

![upload log file](https://user-images.githubusercontent.com/1730755/160964459-252c14bd-93e3-44e1-b6e6-e31743b64eee.png)

4. Once the cluster information is added, and the log file is uploaded, the Autotuner will begin the process of creating cost and runtime predictions across various Spark configurations and AWS infrastructure. If you want, you can close your browser at this point and you will receive an email when the predictions are complete. If you receive an error at this stage, please email support@synccomputing.com for assistance. 

![predictions running](https://user-images.githubusercontent.com/1730755/149559814-26b567ba-23ae-4442-8099-b334312c184b.png)

5. When processing is complete, you will be forwarded to your Autotuner prediction results. To quickly select a new configuration for your job, you can pick either the Performance, Balanced, or Economy options. If you want to pick a custom configuration, each dot on the graph is a possible configuration with an associated cost and runtime. You can compare that to your current configuration, which is represented by the back dot on the graph. 

![prediction results](https://user-images.githubusercontent.com/1730755/149559812-97e20c70-b96f-4e27-86bb-b244aeeabc4d.png)

6. Once you have selected your preferred configuration, scroll down to see the configuration details, which you can copy to your clipboard, and import into terraform, or your tool of choice to update your Spark and Cluster configuration, and re-run your job. 

![selected config](https://user-images.githubusercontent.com/1730755/149559995-c83fbfaf-4c1d-44bc-b0d3-73790757da26.png)

7. You can always access your previous predictions on the history page.

![history](https://user-images.githubusercontent.com/1730755/149559803-4b08cd2f-1588-47ff-8e06-2e58118e7df7.png)

8. We would appreciate any and all feedback, in particular new log files after you re-ran your job with one of our predictions. Please feel free to email us at support@synccomputing.com, or open a github issue here: https://github.com/synccomputingcode/user_documentation/issues
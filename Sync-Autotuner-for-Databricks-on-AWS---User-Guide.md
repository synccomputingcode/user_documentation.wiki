Below is a guide to help you through receiving a set of predictions from the Sync Autotuner for Databricks on AWS. The below assumes you have registered as a user, and been granted free trial access.

1. Select the Databricks on AWS tile from the "Start" tab. This will bring you to the screen where you can provide input data to the Autotuner. 

<img width="500" alt="start-page" src="https://user-images.githubusercontent.com/1730755/161113524-bf71939d-eefe-4f73-9c99-d0599f15f1bb.png">


2. Select your AWS Compute Type. If you aren't sure, you can review the Databricks pricing page here: https://databricks.com/product/aws-pricing

3. Upload your event log file. The Autotuner supports compressed (.gz, .zip) and uncompressed (no extension, or .log) logs for Databricks. If you have multiple rollover log files, please compress them into one .zip file for upload (you may .zip up multiple .gz files). If you aren't sure how to access the correct Spark Event Logs, see guidance here: https://github.com/synccomputingcode/user_documentation/wiki/Apache-Spark-on-Databricks-(AWS,-Azure,-or--GCP)

<img width="500" alt="DB Input" src="https://user-images.githubusercontent.com/1730755/161113897-cf487594-f1af-4406-9b9f-42797dbed709.png">

4. Once the compute type is added, and the log file is uploaded, the Autotuner will begin the process of creating cost and runtime predictions across various Spark configurations and AWS infrastructure. If you want, you can close your browser at this point and you will receive an email when the predictions are complete. If you receive an error at this stage, please email support@synccomputing.com for assistance. 

<img width="500" alt="loading" src="https://user-images.githubusercontent.com/1730755/161113517-49efbe12-3ec6-40df-b1c9-d9d21124fcef.png">

5. When processing is complete, you will be forwarded to your Autotuner prediction results. To quickly select a new configuration for your job, you can pick either the Performance, Balanced, or Economy options. If you want to pick a custom configuration, each dot on the graph is a possible configuration with an associated cost and runtime. You can compare that to your current configuration, which is represented by the back dot on the graph. 

<img width="500" alt="recommendation" src="https://user-images.githubusercontent.com/1730755/161113520-552b0c8c-491b-4129-b035-6b352b9e1517.png">

6. Once you have selected your preferred configuration, scroll down to see the configuration details, which you can copy to your clipboard, and import into terraform, or your tool of choice to update your Spark and Cluster configuration, and re-run your job. 

<img width="500" alt="json" src="https://user-images.githubusercontent.com/1730755/161113506-43490187-160f-4ae3-9f47-82bceb3f13b1.png">

7. You can always access your previous predictions on the history page.

<img width="500" alt="history" src="https://user-images.githubusercontent.com/1730755/161113497-0647c89b-4315-4843-8ad1-626aaa7dcc23.png">

8. We would appreciate any and all feedback, in particular new log files after you re-ran your job with one of our predictions. Please feel free to email us at support@synccomputing.com, or open a github issue here: https://github.com/synccomputingcode/user_documentation/issues
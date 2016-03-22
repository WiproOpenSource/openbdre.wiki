1) #####RDBMS Ingestion (with data load enabled)
	a)Create the job from Data Ingestion -> Import from RDBMS. Check if the file exported from RDBMS table is                    
registered in BDRE metadata's file table.
	b)Check if tables are created and populated in raw and base (or corresponding) databases in hive
	
2) Data Load
	a)Try loading data into hive from Delimited,Json,XML,Mainframe formats under Data Ingestion-> Load File in Hive
	b)Verify the corresponding table partitions from hive
	
3) Web crawler
	a)Test the output in HDFS under the configured directory.
	
4) Monitor Directory & Ingestion
	a)Test the output in HDFS under the configured directory.
	
5) Test data generation
	a)Configure the job with different datatypes like date,string,number with multiple columns and check if the order of columns is maintained in the final HDFS file.
	
6) Data Quality
	a)Ensure drools is setup and corresponding rule is created.
	b)Ensure the good file is registered in the file table, if DQ succeeded.
	c)Also make sure Process-Logs are registered for this DQ job
	
7) Twitter ingestion
	a)Ensure that files are being registered in the file table as the Flume Twitter Ingestion keeps running.

8) App Store
        a)Go to the  Job Management -> App store. Go to any desired domain and choose any app, click to install the app. Once it shows the message that 'App installed successfully', verify that the new job is registered properly in BDRE metadata. 
        b)Also you may check in the ${user.home}/bdre-wfd/ (Eg: /home/cloudera/bdre-wfd) to verify whether the corresponding app content have been copied successfully or not.

9) Job export
        a)Go to Job Definitions -> Processes and choose a process and click on the 'export' button against each process.
        b)Choose Download zip option and verify that the download is successful and the downloaded zip contains process json and any related content.
        c)In the export screen, instead of Download zip, choose 'Export to App Store' and verify that on clicking it, an entry is made in Job Management -> App Deployment page against the current app. You may also login as admin and check whether merge and reject are working properly

10) Job import
        a)Download the zip of any app by exporting it (you may try to obtain the zip from a different environment) and navigate to Job management -> Job Import Wizard, and upload the zip. Once import is successful, you may check the process page to verify if a new app/process is registered and the corresponding content is uploaded in ${user.home}/bdre-wfd/ just as in the case of app store install. 

11) Workflow Creator
        a)Navigate to Metadata management -> Job Definitions -> Workflow Creator and try to create a workflow graphically. Add different sub processes of different kinds like Hive, Map reduce, Shell, Spark, R etc. and configure each job by providing   properties. Make sure the job is created successfully in the process page.
        b)After creating the workflow, go to the process page and click on the 'display' button to check the process pipeline, followed by oozie xml and diagram.

12) Process Deployment
        a)Choose any process from the process page and click on the deploy button. Then, either navigate to Job Management -> Process Deployment and ensure a new record is added to the queue, or make sure the deploy status of the process in the process page keeps updating till the job is successfully deployed.
        b)If the deployment fails, check the logs and make sure the deploy scripts are working properly for different types of jobs.

13) Process Execution
        a)Once the job deployment is successful for a given job, click on the execute button against each job to make sure the job is launched successfully (check both oozie and stand alone jobs)
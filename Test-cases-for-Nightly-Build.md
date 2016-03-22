1) RDBMS Ingestion (with data load enabled)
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
        a)Go to the  Job Management -> App store. Go to any desired domain and choose any app, click to install the app. Once it shows the message that 'App installed successfully', verify that the new job is registered properly in BDRE metadata. Also you may check in the 
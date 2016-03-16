1) RDBMS Ingestion (with data load enabled)
	a)Check if tables are created and populated in raw and base (or corresponding) databases
	b)Check if a file entry is added in the file table
	
2) Data Load
	a)Try loading from Delimited,Json,XML,Mainframe formats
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
	

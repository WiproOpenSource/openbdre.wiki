### DATA INTEGRITY

Data integrity refers to maintaining and assuring the accuracy and consistency of data over its entire life-cycle, and is a critical to any enterprise environment or data warehouse.  
Data integrity in our Metadata Framework is imposed at its design stage through the use of standard rules and is maintained through the use of error checking and validation routines at the necessary steps, listed below :   
Attempting to simultaneously run a job more than once by accident could compromise with the Data Integrity. So, before running a job, our metadata framework makes sure that the job is not already running. Else, error is thrown. This ensures that there are no multiple running instances of a particular job at any point of time.   
 
A job is composed of several steps which contribute to its successful completion. These steps come into picture only after the main job starts running. The metadata framework validates that the main job is successfully running before running any of the sub- steps. This ensures that no step can run unless the main job which comprises those steps is already running.   
 
The general flow of any job goes like :    
 **Main job begins --> Sub-steps begin --> Sub-steps end --> Main job ends**     

Accidentally attempting to end the job having one or more running sub-steps could hamper the data integrity. Hence, our framework makes sure that all sub-steps have ended before the main job can be ended.   
 
A job consists of various steps which run towards the completion of the job. These steps take inputs in the form of ‘input batches’ and the main job produces output in the form of a single ‘output batch’.
Before running a job, it is made sure that all its sub-steps have their respective input batches available to them, failing which the job does not begin to run.     
During transfer and/or transformation of data from files to tables, the framework confirms data integrity by using a 2 stage load process. This prevents any possible corruption of data that is finally inserted into the target table.   
 
### RUN CONTROLS

The framework automatically synchronizes the metadata with any changes to the data set in real time. This results in the metadata always being up-to-date.   
Here, 3 terms are to be understood:   
 **1.      Main job**  
 **2.      Sub-steps**  
 **3.      Enqueuing job**  
  
The main job consists of the sub-steps, as explained earlier. The successful running and completion of all the sub-steps is mandatory for the successful completion of the main job. These steps take inputs in the form of ‘input batches’ and the main job produces output in the form of a single ‘output batch’. These input batches to the sub-steps are provided by what is called an enqueuing job. Hence, an enqueuing job functions as the source of input batches for the sub-steps.        
When we end a main job, it automatically inputs the output batch generated to all its downstream processes, i.e. the processes whose enqueuing job is this main job that we are trying to end. This ensures the availability of necessary and sufficient batches to the downstream steps so that they can successfully begin when required.         
This whole process is automated and synchronized to keep the metadata up-to-date dynamically.    
 
### AUTOMATED WORKFLOW GENERATION

The metadata framework automatically generates the entire workflow based on workflow specification. Simply knowing the order in which jobs are to run suffices in generating the workflow. For example, there is a job consisting of 25 sub-steps , few running sequentially , others in parallel. Writing the workflow would be a tedious, time-consuming and error-prone task of writing 1500 lines of code. The auto generated workflow feature in our metadata framework takes care of this complex task, by forming relationships internally and also taking care of not just sequential jobs but also jobs that run in parallel.   

Apart from the automated workflow, a pictorial/graphical representation of the entire workflow is also generated in dot format, which could be read in graphviz or OmniGraffle and rendered in graphical form, also generated automatically It is also convertible to pdf format. It is a flow diagram that clearly shows how the entire workflow runs. The most important advantage of this is the clear understanding it provides to a person who would otherwise have to read each and every line in the code to visualize the workflow. Another advantage is it eliminates the need to run the workflow every time the correctness of the workflow is to be tested. One could simply see the error through this graphical representation and fix it appropriately.  
 
### RESTARTABILITY

The framework is capable of resuming from the last successful step in case of occurrence of a failure.  The entire workflow need not run again. Suppose the last step under some job failed. The framework is capable of capturing the last but one step which ran successfully. The job need not run from step 1 all over again, but could simply run from the captured step and complete the job.This feature allows jobs to restart from the most recent checkpoint, rather than from the beginning.   

![image](https://gitlab.com/bdre/documentation/uploads/3acd7c556a873303767cff3dbe827483/image.png)


### METADATA DRIVEN DEPENDENCY MANAGEMENT

Provides us the flexibility of selecting upper limit for batches in two ways :      
                       1. Setting the maximum number of batches, i.e. max batch
                       2. A batch cut pattern, which would be matched with incoming batches and a cut would be made thereby.This prevents overloading of batches that are being processed.   

Sub - steps process the input batches and the main job produces an output batch. The input batches to the sub - steps are provided by their respective enqueuing jobs. So, the availability of batches to sub- steps is dependent on the defined relationships in the metadata framework.  

![image](https://gitlab.com/bdre/documentation/uploads/a9c4d6b2878838436dc87c5ea9c6ecce/image.png)

### AUDITING & LINEAGE

Our metadata contains information about the origins of a particular data set and is granular enough to define information at the attribute level. Our metadata also maintains auditable information about applications, and processes that create, delete, or change data, the exact time stamp, etc.                         
Our metadata stores relevant history about the running/ completed/ failed jobs in various fields of the metadata tables. It enables customers to retrace back to the source of any change and read the information pertaining to the change. The metadata hence stores information like batch history, file history, job history, etc. This helps maintain information that could be used during auditing.                   

### INCREMENTAL PROCESSING ENABLEMENT

The metadata provides parameters using which partitioning is done on tables, thereby supporting Delta/incremental Processing.    
 
### DATA INGESTION AND LOADING

Our metadata framework captures end to end metadata during file ingestion and file load processes. It supports metadata capture in file to core operations. During a file to core process, the framework facilitates us to retrace from a particular partition of the core table to its origin, i.e the corresponding source file.

### REDUCED DEVELOPMENT COST ACROSS DATA PATTERNS

Our metadata framework ensures this.

### SEMANTIC OPERATION SUPPORT

Our framework supports the metadata capture during semantic operations also. 

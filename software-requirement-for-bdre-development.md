- Oracle JDK 7 [Download for Windows](https://s3.amazonaws.com/bdre-public/software/jdk-7u79-windows-x64.exe)
- Git Command line Client (For Windows - GitBash)[Download for Windows](https://git-scm.com/download/win)
- Maven [Download for Windows](http://apache.mirrors.pair.com/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.zip)
- IntelliJ Idea (any other IDE is also okay )[Download for Windows](https://www.jetbrains.com/idea/download/)
- MySQL 5.6 (5.1 won't work) [Download for Windows](https://s3.amazonaws.com/bdre-public/software/mysql-installer-community-5.6.25.0.msi)
- MySQL Workbench [Download for Windows](https://s3.amazonaws.com/bdre-public/software/mysql-workbench-community-6.3.3-win32-noinstall.zip)
- A SSH Client [Download Putty for Windows](https://s3.amazonaws.com/bdre-public/software/putty.zip)
- Chrome browser
- Active MQ
- HotronWorks Sandbox (optional)
- Jenkins
- Tomcat

### Software requirement for BDRE development VM

Following are required for building the full BDRE development environment and locally run jobs. Your machine should have Need 8 GB RAM atleast for this. These are not needed to just run the BDRE UI. You won't be able to deploy or run the jobs though.

- Vagrant [Download for Windows](https://s3.amazonaws.com/bdre-public/software/vagrant_1.7.2.msi)
- Virtual Box [Download for Windows](https://s3.amazonaws.com/bdre-public/software/VirtualBox-4.3.28-100309-Win.exe)
- CentOS Image [Download](https://s3.amazonaws.com/bdre-public/sandboxes/CentOS-6.4-x86_64-v20131103.box)

## Installation Instructions
### Git
While installing, in "Adjusting your PATH enviroment" select third option "Use Git and optional Unix tools from the windows comand prompt"
### Maven
Change PATH enviroment variable and add maven's bin dirictory to it. [Reference](https://www.microsoft.com/resources/documentation/windows/xp/all/proddocs/en-us/sysdm_advancd_environmnt_addchange_variable.mspx?mfr=true)

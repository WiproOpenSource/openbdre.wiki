# Running BDRE Sandbox scripts
* Get into machine as 'root' user. Then create three scripts :- 
  1. Neutron.sh
  2. Jupiter.sh
  3. Hadoop.sh 
(If hadoop environment is already installed in your machine, do not create Hadoop.sh as well as Comment out the part in Jupiter.sh which calls Hadoop.sh)
* Give these scripts execution permissions (chmod +x <Script-Name>.sh)
* First run Neutron.sh and then follow it by Jupiter.sh

# Ports And Credential for various services and softwares installed
* The IP of AWS instance is say a.b.c.d, you can ssh into the box using given key “*****.ppk”.   
BDRE UI url : a.b.c.d:8080/mdui/pages/content.page  credentials : username = admin password = zaq1xsw2   
Hue url : a.b.c.d:8000 credentials : username = hue password = zaq1xsw2   
Jenkins url : a.b.c.d:8100 credentials : not required   
MySql database is used for metadata management. Credential : username = root Password = root Database Name = platmd    
Linux user named "dropuser" is created password = zaq1xsw2

# Configuration required for Jenkins
* As jenkins encrypts key specific to machine, so you have to re-enter few passwords again in jenkins management.    
  1. Go to a.b.c.d:8100 and click on "Manage Jenkins".  
  2. On next page, click on "Manage Credentials".  
  3. Retype password for username=bdrereadonly as wipro123. 
  4. Click on save. It will bring you to home page of Jenkins.   
  5. Click on "Manage Jenkins" again.   
  6. And then click on "Configure System".    
  7. GO to "jenkins Location" and then update "Jenkins URL" with "http://a.b.c.d:8100".   
  8. Go further down to "SSH servers" for "hadoop_edge_node" click on "Advanced" button and retype password for dropuser "zaq1xsw2" in "Passphrase/password" column. Test Configuration : It should give you successful result.
  9. Test Configuration md_mysql_node as well. If it fails then click on Advanced button and provide key here. As it will be given to you "****.ppk".
   





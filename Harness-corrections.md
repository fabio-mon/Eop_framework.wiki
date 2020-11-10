# Overview      
In order to extract the harness corrections, the bin/LaserMonitoring.exe program, described in the [[ECAL scale monitoring]] page, has to run separately for each harness. Afterwards, the information has to be extracted from the monitoring output trees. 

# Run the harness monitoring    
The python script python/harness_monitoring.py is defined to handle the creation of the configuration files to run the harness monitoring, and the submission on HTCondor queues. The scripts requires as input a template configuration file consisting in a configuration file 

# Extract the harness corrections
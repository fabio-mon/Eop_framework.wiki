The ECAL energy scale can be monitored using the E/p method with different granularities. 
The monitoring is handled by the `bin/LaserMonitoring.exe` program. Prior to any operation,
one should set a configuration file to define the ntuples to be considered, and the event selection criteria.
As extensively discussed in the [ECAL Calibration Section](#set-the-ecalelf-ntuples-to-be-used-in-calibrationpy), 
there are two different types of ECALELF ntuples:
* **selected** that contain the supercluster info
* **extraCalibTree** that contain the rechit info     
The selected ntuples are always required, while the extraCalibTree ntuples are required only when 



The program runs the monitoring in 2-3 steps:
1. Build a template distribution with the option `--buildTemplate`       
2. Divide the dataset in (run,lumi.time) bins with approximately the same number of events with the option `--`    
3. Derive the ECAL scale in each bin

  





This distribution will be used in the last step to build a template function to extract the energy scale from a template fit. If you don't want to extract the energy scale through the template fit, you can skip this test. 
2.   



Typically, during the Run 2 the machinery is run for the EB with harness granularity (100/200 crystals).   
 
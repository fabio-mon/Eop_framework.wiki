# Overview      
The ECAL energy scale can be monitored using the E/p method with different granularities. 
The monitoring is handled by the `bin/LaserMonitoring.exe` program. 
The program runs the monitoring in 2-3 steps:
1. Build a template distribution with the option `--buildTemplate`       
2. Divide the dataset in (run,lumisection,time) bins with approximately the same number of events with the option `--runDivide`    
3. Derive the ECAL scale in each bin with the option `--scaleMonitor`
```
bin/LaserMonitoring.exe --cfg path/to/configfilename.cfg --buildTemplate --runDivide --scaleMonitor 
```
The configuration file defines the input ntuples to be used, the event selection criteria, possible (time-dependent) input IC, and the settings to run the requested step. An example of configuration file is provided in [here](https://github.com/fabio-mon/Eop_framework/blob/master/cfg/monitoring_test2_withIC.cfg).         
        
The three steps can be run simultaneously or separately. This is useful for example when the template distributions are already available, or the (run,lumisection,time) bins are already defined.       
   
This executive guide will focus on the description of the configuration file option:
* [[Basic input settings]]
* Build the template
* Dataset division in (run,lumisection,time) bins  
* ECAL scale derivation       

Typically, during the Run 2 the machinery is run for the EB with harness granularity (100/200 crystals) to derive the harness corrections. Python scripts are defined to handle the bin/LaserMonitoring.exe execution and the derivation of the harness corrections as described in the Page [[Harness corrections]].

# Basic input settings       
## Input ntuples     
As extensively discussed in the [ECAL Calibration Section](#set-the-ecalelf-ntuples-to-be-used-in-calibrationpy), 
there are two different types of ECALELF ntuples:
* **selected** that contain the supercluster info 
* **extraCalibTree** that contain the rechit info     
In `bin/LaserMonitoring.exe` the selected ntuples are always required, while the extraCalibTree ntuples are required only when re-computing the supercluster energy with (time-dependent) input IC. The input ntuples can be provided in the configuration file in the <Input> block in the following way:
```
<Input>
  [other settings...]             
  treelist selected extraCalibTree        
  <selected>         
    filelist path/to/one/selectedfile.root path/to/another/selectedfile.root         
  </selected>         
  <extraCalibTree>           
    filelist path/to/one/extracalibtreefile.root path/to/another/extracalibtreefile.root          
  </extraCalibTree>           
</Input>      
```

## Event selection criteria
As for the ECAL calibration configfile, the selection criteria are provided as a string in the same format that you would provide to the method TTree::Draw("variable(s)","event_selection"). The selection criteria are applied to all the electrons of the event. For example to select the electrons in the barrel:
```
<Input>
[...]
  selection 'abs(chargeEle)==1 && fabs(etaSCEle) > 0. && fabs(etaSCEle) < 1.477' #for bad reconstructed electrons, or empty entries in the arrays, the chargeEle is set to a default value far from +-1 (maybe -999)    
[...] 
</Input>    
```
You can apply any selection on the variables stored in the "selected" or "extraCalibTree" trees.

## Input (time-dependent) IC      
The ECAL energy scale, as well as the template functions can be derived on top of time-dependent or constant input IC. 
### Constant input IC as TH2 objects in .root files. 
```
<Input>
[...]
  inputIC 'objectname' path/to/file.root    
[...] 
</Input>    
```
if 'objectname' contains the label 'EEp'('EEP') or 'EEm'('EEM'), the IC will be assigned to the EE+ or EE- channels, respectively, otherwise the IC wil be assigned by default to the EB channels.
 
### Constant input IC as text files
```
<Input>
[...]
  inputIC txtIC path/to/ICfile.txt    
[...] 
</Input>    
```
The text file must have the standard syntax `ix iy iz ICvalue ICvalueuncertainty` 

### Time-dependent input IC     
```
<Input>
[...]
  inputIC txtICdictionary path/to/ICdictionaryfile.txt    
[...] 
</Input>    
```
The IC dictionary file defines (run,lumisection) intervals and the path to the corresponding txtIC file
with the syntax `runmin lumisectionmin runmax lumisectionmax path/to/textIC.txt`. For example:
```
314472	53	315506	111	/eos/user/f/fmonti/www/EOverpMonitoring/IC0.txt
315509	1	315713	1128	/eos/user/f/fmonti/www/EOverpMonitoring/IC1.txt
315721	31	316058	410	/eos/user/f/fmonti/www/EOverpMonitoring/IC2.txt
```

## Label 
The label controls the name of the output objects in the rootfiles.
```
<Input>
[...]
  label mymonitoringtest    
[...] 
</Input>    
```

# Define variable to be monitored
The LaserMonitoring.exe program is designed to allow the monitoring of a large number of observables, as for example the E/p ratio, the Zee-mass, or the average laser correction. The variable to be monitored can be any variable in the selected and extracalibtree ntuples or a function of them. The variable is defined in the configuration file within the `<LaserMonitoring>` block. For example to monitor the electron E/p ratio:
```
<LaserMonitoring>
variable 'energy_ECAL_ele/pAtVtxGsfEle'
[...]
</LaserMonitoring>
Special keywords has to be used to compute the E/p ratio and the Mee mass recomputing the supercluster energy with custom input IC. Those keywords are 'ICenergy_over_p' and 'ICMee'.

# Build the template
The template distribution will be used to derive the ECAL scale through a template fit. If you don't want to extract the energy scale through the template fit, you can skip this step. In order to build the template, a set of options have to be provided within the `<LaserMonitoring>` block. 

NOTE: for now the template can not be built using the custom input IC (with the special keywords variables). --> to be fixed in the future 


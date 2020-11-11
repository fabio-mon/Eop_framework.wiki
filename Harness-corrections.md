# Overview  
A harness is a set of 100 or 200 adjacent crystals sharing the same PN diode. For the modules 1,2,3, and 4, a harness corresponds to half a module, while for the module 0 it matches with the full module. For example, the harnesses with smallest iphi in EB+ (and the exact opposite for EB-) are:
* Module 0:  1 <= iphi <= 20 && 1  <= ieta <= 5
* Module 1:  1 <= iphi <= 10 && 6  <= ieta <= 25
* Module 2:  1 <= iphi <= 10 && 26 <= ieta <= 45
* Module 3:  1 <= iphi <= 10 && 46 <= ieta <= 65
* Module 4:  1 <= iphi <= 10 && 66 <= ieta <= 85        
        
In order to extract the harness corrections, the bin/LaserMonitoring.exe program, described in the [[ECAL scale monitoring]] page, has to run separately for each harness. Afterwards, the correction for the drift has to be extracted from the monitoring output trees. For a complete understanding of this page, the reader is invited to read the [[ECAL scale monitoring]] page beforehand.

# Run the harness monitoring    
The python script [python/harness_monitoring.py](https://github.com/fabio-mon/Eop_framework/blob/master/python/harness_monitoring.py) can handle the submission of the harness monitoring jobs on HTCondor queues. The scripts requires as input a template configuration file consisting in a configuration file with keywords for some specific configuration field. The python script take care of generating a configuration file for each harness replacing the keywords with the specific parameters for each harness. An example of template configuration file can be found [here](https://github.com/fabio-mon/Eop_framework/blob/master/cfg/monitoring_template.cfg).

## Build the template configuration file

### Label and selection
An electron is associated to an harness if the supercluster seed belongs to that harness. Therefore, the harness selection corresponds to a seed position selection. In the template configuration file, any occurrence of the keywords IETAMIN, IETAMAX, IPHIMIN, and IPHIMAX is replaced with the values corresponding to a specific harness to build the configuration file for that harness.  In addition, a specific label should be defined for each harness.
```
<Input>
  label IEta_IETAMIN_IETAMAX_IPhi_IPHIMIN_IPHIMAX
  selection '(xSeedSC) >= IETAMIN && (xSeedSC) <= IETAMAX && (ySeedSC) >= IPHIMIN && (ySeedSC) <= IPHIMAX && abs(chargeEle)==1 && abs(etaEle) < 1.47'
  [...]
<\Input>
```

### Input files
The list of input files can be provided manually as described in the [monitoring Section](#input-ntuples), or the field can be (semi-)automatically filled by the harness_monitoring.py script. In the latter case, the 'SELECTED_INPUTFILE', and possibly 'EXTRACALIBTREE_INPUTFILE', keywords can be used in the template configuration file, to be replaced by the corresponding file lists:
```
<Input>
  treelist selected 
  <selected>
    filelist SELECTED_INPUTFILE
  </selected>
</Input>
```
The file lists are retrieved by setting properly [some parameter hard-coded in the harness_monitoring.py script](https://github.com/fabio-mon/Eop_framework/blob/master/python/harness_monitoring.py#L22-L26):
```
#ntuple_dir is the parent folder containing all the ntuples of interest    
ntuple_dir = "/eos/cms/store/group/dpg_ecal/alca_ecalcalib/ecalelf/ntuples/13TeV/ALCARERECO/2018/102X_dataRun2_Sep2018Rereco_v1_ULbaseCond/"     
       
#tag_list can be any label in the ntuple path identifying uniquely the ntuples of interest     
tag_list = ["Run2018A","Run2018B","Run2018C","Run2018D"]      
       
#ntuples containing anywhere in the path these labels will be ignored (eg corrupted files within the given tag_list)        
ignored_ntuples_label_list = ["obsolete","failed"]
```

# Extract the harness corrections
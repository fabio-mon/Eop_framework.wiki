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
</Input>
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

### Input/output
In the <BuildTemplate>, <RunDivide>, and <scaleMonitor> blocks of the template configuration file, the input and output should be properly named to avoid to overwrite the same target file. The keywords 'OUTPUT_RUNDIVIDE' and 'OUTPUT_SCALEMONITORING' can be used in the template configuration file to let the script define automatically the output targets.      
The output folder, which should be provided to the harness_monitoring.py script, can also be used in the template configuration file through the keyword 'OUTPUT_FOLDER'.

```
<LaserMonitoring>
  [...]
  <RunDivide>
    [...]
    output OUTPUT_RUNDIVIDE
  </RunDivide>

  <scaleMonitor>
    runranges OUTPUT_RUNDIVIDE
    output OUTPUT_SCALEMONITORING
    fitplots_folder 'OUTPUT_FOLDER/'
    [...]
  </scaleMonitor>
</LaserMonitoring>
```
The BuildTemplate does not have such a keyword for the output file because typycally it is run only once, possibly with a different spatial granularity (merging more harnesses), or with a smaller dataset (e.g. only the first 30/fb of the year).     

## Run [python/harness_monitoring.py](https://github.com/fabio-mon/Eop_framework/blob/master/python/harness_monitoring.py)       
An example command is:
```
python python/harness_monitoring.py --label testthemonitoring --outdir /absolute/path/to/output/directory/ --exedir /absolute/path/to/executable/directory/ --cfg path/to/templateconfigfile.cfg --task runDivide,scaleMonitor 
```
for the full set of options you can execute `python python/harness_monitoring.py --help`        
       
In case of a succesfull completion of the jobs, in the output folder you should have one folder for each harness. In each harness folder are the output rootfiles produced by the LaserMonitoring.exe program.  

# Extract the harness corrections
The harness correction can be derived in two different ways:
* A fit of a linear function to the E/p scale as a function of the integrated luminosity. This is the default approach used for the Run 2 Ultra Legacy.
* A point correction: in a (run, lumisection) the correction is equal to the inverse of the E/p scale extracted in that (run, lumisection, time) bin for that harness. This requires to use the same (run, lumisection, time) binning for all the harnesses.  
      
The python script [python/harness_corrections.py](https://github.com/fabio-mon/Eop_framework/blob/master/python/harness_corrections.py) is defined to extract the harness corrections from the output of the harness monitoring jobs, and possibly produce useful plots.    

## Make plots of harness drift
The following commands can be used to produce the plots:
you can draw a set of default plots with the option `--DrawDefaultPlots`, as:
```
python python/harness_corrections.py --DrawDefaultPlots -i /harness/monitoring/output/folder/ -x '0.5*(timemin+timemax)' --t_min 1522540800 --t_max 1537056000 --outdir /path/to/output/folder/
```
NOTE: this requires to have in the trees the branches 'scale_Eop_mean', 'scale_Eop_median', 'scale_Eop_templatefit' obtained through a [proper definition of the monitored scale names](https://github.com/fabio-mon/Eop_framework/blob/7ccab2cf0e5a45bdad1bc7db772e9fe18ec13135/cfg/monitoring_template.cfg#L33)        

Specific plots for the defined estimator can be produced with the option `--DrawPlots`, as:      
```
python python/harness_corrections.py --DrawPlots -i /harness/monitoring/output/folder/ -x '0.5*(timemin+timemax)' --t_min 1522540800 --t_max 1537056000 -y scale_Eop_median --yuncname scale_unc_Eop_median --outdir /path/to/output/folder/
```

The command options are explained below:
* `-x` is the TTree branch name of the variable appearing on the x axis in the plots. In some default plots the timemin and timemax is used. For now no uncertainty on the x values is assumed --> this can be modified in the future.
* `-y` is the TTree branch name of the variable appearing on the y axis in the plots. In the default plots 'scale_Eop_mean', 'scale_Eop_median', 'scale_Eop_templatefit' are used instead.
* `--yuncname` is the TTree branch name of the y uncertainty
* `--t_min` and `--t_max` to consider only the (run, lumi, time) bins within that time interval. The time must be provided as unix timestamp (you can use [this website](https://www.unixtimestamp.com/index.php) for conversion)

## Harness corrections from a fit with a linear function      
A command as below should be used:
```
python python/harness_corrections.py --LinearFit -i /harness/monitoring/output/folder/ -x '0.5*(intlumimin+intlumimax)' --t_min 1522540800 --t_max 1537056000 -y scale_Eop_templatefit --yuncname scale_unc_Eop_templatefit --outdir /path/to/output/folder/
```
This command perform a fit for each harness. The `t_min` and `t_max` options set the fit range (in terms of time). The output consist in two text files, one containing the slopes, and the other containing the intercepts (FIXME: this has to be ported from the old program version). In addition, the plots of the fits, as well as summary plots of the resulting drifts in the EB and the fits qualities are also produced.     

## Point-like harness corrections
This correction has been mainly implemented for studies for the Run 3. NOTE: This requires to use the same (run, lumisection, time) binning for all the harnesses.      
A command as below should be used:     
```
python python/harness_corrections.py --GetPointCorrections -i /harness/monitoring/output/folder/ --t_min 1522540800 --t_max 1537056000  --outdir /path/to/output/folder/
```
The output consists in: 
* Text files (one for each run-lumisection-time bin) containing the IC for the ECAL channels. The ICs correspond to the inverse of the E/p scale in the harness region to which the channel belongs.
* A IC dictionary file that associates to each (run, lumisection, time) bin the path to the corresponding IC text file. This can be provided as "inputIC" to the LaserMonitorin.exe program, as described [here](ECAL-scale-monitoring#time-dependent-input-ic), for closure tests.         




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
* [Basic input settings](#basic-input-settings)
* [Define variable to be monitored](#define-variable-to-be-monitored)
* [Build the template](#build-the-template)
* [Divide the events in (run, lumisection, time) bins](#divide-the-events-in-run-lumisection-time-bins)
* [Compute the ECAL scale](#compute-the-ecal-scale)       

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
```
Special keywords has to be used to compute the E/p ratio and the Mee mass recomputing the supercluster energy with custom input IC. Those keywords are 'ICenergy_over_p' and 'ICMee'.

# Build the template
The template distribution will be used to derive the ECAL scale through a template fit. If you don't want to extract the energy scale through the template fit, you can skip this step. The template is derived for the [variable monitored](#Define-variable-to-be-monitored). For now the template can not be built using the custom input IC (with the special keywords variables). --> to be fixed in the future.      
       
In order to build the template, a set of options regarding the binning, the range and the output have to be provided in the configuration file within the `<LaserMonitoring>` block. The output file consists in a rootfile with the distribution stored in a TH1 object.
```
<LaserMonitoring>
  [...]
  <BuildTemplate>
    Nbin 100
    xmin 0.5
    xmax 2.
    output '/home/fabio/work/Eop_framework/test/monitoring_template_test1.root'
  </BuildTemplate>
  [...]
</LaserMonitoring>
```      
NOTE: the template production is merely a wrapping of the TTree::Draw() function. In principle it can be done easily also without this machinery. 

# Divide the events in (run, lumisection, time) bins 
The bins are required to have a number of electrons approximately equal to a give value, and to a time duration smaller than a given threshold. The number of events can exceed the number provided because the events of a lumisection are forced to stay in the same bin. A block of options should be defined in the configuration file within the `<LaserMonitoring>` block:
```
<LaserMonitoring>
  [...]
  <RunDivide>
    Nevmax_bin 10000
    maxduration 60 #in hours
    lumifilename '/afs/cern.ch/user/f/fmonti/work/Eop_framework/data/intlumi_vs_time2018.root'
    output '/home/fabio/work/Eop_framework/test/monitoring_runranges_test1.root'
  </RunDivide>
  [...]
</LaserMonitoring>
```      
It is also possible to provide an input rootfile containing the integrated luminosity as a function of time with the option "lumifilename". This allows the inclusion in the output of the integrated luminosity information for each bin. The lumifilename can be produced with the simple macro [macros/BuildLumiGraph.C](https://github.com/fabio-mon/Eop_framework/blob/master/macros/BuildLumiGraph.C).      
      
The runDivide output consists in a rootfile containing a TTree. Each tree entry corresponds to a bin, and store the basic information of the bin, e.g., runmin, runmax, timemin, timemax, number of events, etc...       
Alternatively, a [simple standalone macro](https://github.com/fabio-mon/Eop_framework/blob/master/macros/SplitEventsByLumi.C) can be used to derive the (run, lumisection, time) bins based only on the integrated luminosity, i.e. bins corresponding to the same integrated luminosity.
 
# Compute the ECAL scale       
The ECAL scale is computed in each of the defined (run, lumisection, time) bins. For each bin the distribution of the [monitored variable] (#Define-variable-to-be-monitored) is built. Afterwards, different estimators can be used to measure the central value of the distribution which are mean, median, and template fit.  The binning and the range of the distributions, as well as the estimators are defined through a specific block+sub-blocks in the configuration file within the `<LaserMonitoring>` block:
```
<LaserMonitoring>
  [...]
  <scaleMonitor>
    runranges 'thettreename' 'path/to/timebin/definition/file.root' #the ttree derived with the runDivide
    Nbin_histos 500
    xmin_histos 0.8
    xmax_histos 1.4
    MonitoredScales Eop_templatefit Eop_mean Eop_median #all the estimator names should be written here and then defined later in sub-blocks
    output /path/to/output/file.root
    outputmethod 'RECREATE'
    <Eop_mean>
      method mean
    </Eop_mean>
    <Eop_median>
      method median
    </Eop_median>
    <Eop_templatefit>
      method templatefit
      template 'thetemplatename' 'path/to/template/file.root'
      xmin_fit 0.81
      xmax_fit 1.39
      fitoptions 'QRL+'
      Ntrialfit 10 #number of attempts for the fit in case it does not converge    
      fitplots_folder 'path/to/output/folder/for/fits/' #if not specified no plots of fits will be produced 
    </Eop_templatefit>
  </scaleMonitor>
  [...]
</LaserMonitoring>
```
The output consist in a rootfile containing a TTree. Each tree entry correspond to a (run, lumisection, time) bin and has a branch pair for each defined estimator: 'scale_<estimatorname>' and 'scaleunc_<estimatorname>' corresponding to the scale value and its uncertainty, respectively. 
 
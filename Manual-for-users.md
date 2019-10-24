## Setup and compilation
The compilation with cmake should be fine with much more compiler/o.s./rootversion 
   ```
   git clone git@github.com:fabio-mon/Eop_framework.git
   cd Eop_framework
   mkdir build lib bin    
   chmod +x scripts/*.sh
   source scripts/setup.sh
   cmake_reset #ignore the possible errors due to the fact that the build/ directory is empty 
   cmake_build
   ```
The `cmake_build` command configure cmake, go in the `build` directory, and compile following the following rules:
1. It makes the static library `lib/Eoplib.a` using everything matching `interface/*.h` and `src/*.cc` folders
2. It compiles any program in `main/<program_name>.cpp` and put the corresponding executable in `bin/<program_name>.exe` 
    
**NOTE:** if you add a new class/header/source, or if you change the ROOTversion/o.s./compiler, you have to reset the cmake configuration:    
   ```
   cmake_reset
   ```
   or
   ```
   cmake_clean
   cmake_build
   ```

## Run ECAL intercalibration
Running on ~10^{8} events, the code is designed to be run in parallel on multiple jobs on HTcondor queues. The python program `python/calibration.py` manages the jobs production and submission.   
In order to run the intercalibration you need:     
1. [to set the ECALELF ntuples to be used in `python/calibration.py`](#set-the-ecalelf-ntuples-to-be-used-in-calibrationpy)
2. [to have a template config file](#make-the-template-config-file)
3. [to have the momentum correction file](#run-the-momentum-calibration)

Once you have these things, you can run the calibration program. As in the following example:
   ```
   python python/calibration.py -o /afs/cern.ch/user/f/fmonti/work/Eop_framework/output/ulrereco2018_EB/ -l ulrereco2018_EB -e /afs/cern.ch/user/f/fmonti/work/Eop_framework/bin/ -c /afs/cern.ch/user/f/fmonti/work/Eop_framework/cfg/templateEB.cfg -N 15 
   ```    
**NOTE** that all the provided path **must be absolute**      

If you want a full overview of the available options, run:
   ```
   python python/calibration.py -h
   ```



###  Set the ECALELF ntuples to be used in calibration.py
Since the calibration should run once a year on a unique set of ntuples, **this setting is hard-coded** in `python/calibration.py`.    
To run the calibration **you need pairs of** two different ntuples:
* _selected_ ntuples: contains the basic info of the reconstructed electrons
* _extraCalibTree_ ntuples: contains the rechit quantities of the reconstructed electrons    
    
The event number, time, lumisection, and run number of each (_selected_,_extraCalibTree_) pair should match exactly.      

**You can choose to run using one of** the two following versions of the ntuples:
* _unmerged_: it's basically the output of the different ECALELF jobs. There are about 10<sup>2</sup> - 10<sup>3</sup> unmerged ntuples per year. They can be found in:     
`<path_to_ntuples>/unmerged/ntuple-<ntupleID>.root` (_selected_ ntuple)    
`<path_to_ntuples>/unmerged/extraCalibTree-<ntuplesID>.root` (_extraCalibTree_ ntuple)     
* _merged_: it's the result of the merging of the _unmerged_ ntuples. There are about 10 - 20 merged ntuples per year. Their prefix changed since 2018:     
Before 2018:     
`<path_to_ntuples>/SingleElectron<ntupleID>.root` (_selected_ ntuple)    
`<path_to_ntuples>/extraCalibTree-SingleElectron<ntuplesID>.root` (_extraCalibTree_ ntuple)     
`<path_to_ntuples>/DoubleEG<ntupleID>.root` (_selected_ ntuple)    
`<path_to_ntuples>/extraCalibTree-DoubleEG<ntuplesID>.root` (_extraCalibTree_ ntuple)     
Since 2018:     
`<path_to_ntuples>/EGamma<ntupleID>.root` (_selected_ ntuple)    
`<path_to_ntuples>/extraCalibTree-EGamma<ntuplesID>.root` (_extraCalibTree_ ntuple)     

I **suggest to run on the _unmerged_ ntuples** because the calibration is much faster (the splitting of the jobs is per file) and because they are safer (the merging often fails and produces corrupted ntuples)     

**EXAMPLE**      
Assume that you need to run on all the ntuples     
`/eos/cms/store/group/dpg_ecal/alca_ecalcalib/ecalelf/ntuples/13TeV/ALCARERECO/102X_dataRun2_Sep2018Rereco_harnessCorr_newReg/EGamma-*/*/*/pedNoise/unmerged/ntuple-*.root`     
and the corresponding _extracalibTree_ :     
`/eos/cms/store/group/dpg_ecal/alca_ecalcalib/ecalelf/ntuples/13TeV/ALCARERECO/102X_dataRun2_Sep2018Rereco_harnessCorr_newReg/EGamma-*/*/*/pedNoise/unmerged/extraCalibTree-*.root`    
Then you have to set:      
[`ntuple_dir = "/eos/cms/store/group/dpg_ecal/alca_ecalcalib/ecalelf/ntuples/13TeV/ALCARERECO/102X_dataRun2_Sep2018Rereco_harnessCorr_newReg/"`](https://github.com/fabio-mon/Eop_framework/blob/b86973ef6ab2b11c5f6a06790a8d79e09d665014/python/calibration.py#L20)     
[`tag_list = ["Run2018A","Run2018B","Run2018C","Run2018D"]`](https://github.com/fabio-mon/Eop_framework/blob/b86973ef6ab2b11c5f6a06790a8d79e09d665014/python/calibration.py#L22)` #any string that you can find in the paths/name of your ntuples, eg., `tag_list = ["EGamma"]` could be another possibility`      
[`ntuples_type = "unmerged"`](missing link)       
Furthermore, if you want to ignore some ntuples matching the provided tags, e.g., you have some ntuples in the subfolder `osolete/`, you can set:      
[`ignored_ntuples_label_list = ["obsolete"]`](https://github.com/fabio-mon/Eop_framework/blob/b86973ef6ab2b11c5f6a06790a8d79e09d665014/python/calibration.py#L24)

###  Make the template config file     
[Here](https://github.com/fabio-mon/Eop_framework/blob/master/cfg/template.cfg) is an example of the template config file. The config file format is xml-like, i.e., you can open and close blocks and write options or sub-blocks inside:     
```    
<block-name>      
   option-name option-value       
   vector-of-options-name option-value1 option-value2 ...     
   <sub-block-name>       
      other-option-name other-option-value     
   </sub-block-name>     
</block-name>      
```      
**NOTE:** the CfgManager class, which reads the config file, gives crazy behaviors when you insert tabs in the config file (to be fixed). So be very careful.    

Important settings to be provided in the configuration file are:    
1. **The tree names and the corresponding file names**.
```
<Input>
  treelist selected extraCalibTree  #here are the treenames
  [...]
  <selected> #here you provide the list of filenames containing the "selected" trees  
    filelist selected_filename1 selected_filename2 [...]     
  </selected> 
  <extraCalibTree> #here you provide the list of filenames containing the "extraCalibTree" trees  
    filelist extraCalibTree_filename1 extraCalibTree_filename2 [...]    
  </extraCalibTree> 
</Input>
```
This is indeed a template configuration file because **you have to replace the filenames list with the keywords   `SELECTED_INPUTFILE`, and `EXTRACALIBTREE_INPUTFILE`**, then `calibration.py` will take care of replacing them with the proper filenames list.    

2. **The event selection as a string**, in the same format that you would provide to the method `TTree::Draw("variable(s)","event_selection")`, for example for barrel calibration:    
```
<Input>
[...]
  selection 'abs(chargeEle)==1 && fabs(etaSCEle) > 0. && fabs(etaSCEle) < 1.477' #for bad reconstructed electrons, or empty entries in the arrays, the chargeEle is set to a default value far from +-1 (maybe -999)    
[...] 
</Input>    
```
You can apply any selection on the variables stored in the "selected" or "extraCalibTree" trees.     

4. In case of EE calibration, switch on/off the preshower correction providing the option `EScorrection`. Usually it is ON for the intercalibration, and OFF for the momentum calibration    
```
<Input>
[...]
  EScorrection 1
[...] 
</Input>    
```
3. **Calorimeter geometry**: you have to provide the **file mapping the eta-rings** of the endcaps (even if you are running only the barrel calibration). In addition you have to specify the **boundaries of the crystal indexing**. However, if you provide input ICs to the programs, e.g. after the first iteration of the algorithm, the boundaries are automatically retrieved by the input ICs and what you provide as input is ignored. Here are for example the geometry settings for the barrel:
```
<Input>
[...]
  ietamin -85
  ietamax +85
  iphimin 1
  iphimax 360 
  eeringsFileName /your/path/to/Eop_framework/data/eerings.dat   
[...] 
</Input>    
```     

4. The momentum correction file. Once the momentum calibration is computed, you have to provide the rootfile containing the momentum corrections in the cfg:
```
<Input>
[...]
MomentumCorrection /afs/cern.ch/user/f/fmonti/work/Eop_framework/data/EBmomentumcorrection_ulrereco2018.root
[...] 
</Input>    
```     
In the `data/` folder you should find some examples of rootfiles.

###  Run the momentum calibration       
The momentum calibration is performed using Z-->ee events. The dieletron invariant mass is computed using the tracker-momentum of the electron/positron and the ECAL-energy of the positron/electron to extract a phi-dependent correction factor. One correction is extracted for the barrel, and one correction for the endcaps.        
In order to retrieve the momentum correction factors, you have to run the program `bin/CalibrationMomentum.exe` with the following commands:      
```
#to run the momentum calibration for barrel      
bin/CalibrationMomentum.exe --cfg your/path/to/the/EB_cfgfilename.cfg      
#to run the momentum calibration for the endcaps
bin/CalibrationMomentum.exe --cfg your/path/to/the/EE_cfgfilename.cfg    
```
Many options provided in that configuration file are the same that you can find in the [template configuration file](#make-the-template-config-file) with basically the following differences:      
1. In the event selection you don't have to apply the eta selection for barrel/endcap, because this is automatically done as you provide the doEB option in the configuration file.    
NOTE: if you specify the eta selection, that is simultaneously applied on both e+ and e-, e.g., eta<1.5 corresponds to select both e+ and e- in the barrel.     
2. It's not a template configuration file, therefore you have to explicitly provide the path/to/filename.root that you want to use for the momentum calibration. Note that you need only ZSkim files (Z-->ee events).      
3. Of course you don't have to provide an input momentum correction (unless you want to perform very fancy studies).
4. By default no inputIC are provided to calibrate the momentum. However, I think this is worth a detailed study in the future, i.e., what if I extract the momentum correction on top of my ICs, and then rerun the ICs with this new momentum correction...
5. You have to provide the following blocks of options:    
```
<CalibrationMomentum>
  nPhiBins 360          # phi-granularity of the correction
  rebin 10              # rebin template function and histograms before the fit. If many fits fail, this could be a solution      
  doEB 1                # run momentum calibration for barrel. If you want to run the momentum calibration for the endcaps set it to 0
</CalibrationMomentum>
<Output>
  CalibrationMomentum_output testCalibrationMomentum.root #output file name of the momentum correction
#  CalibrationMomentum_TemplatePlotsFolder  path/to/folder/ # provide this option if you want to save the template fits
</Output>
```

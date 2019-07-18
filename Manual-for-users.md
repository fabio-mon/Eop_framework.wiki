## Setup and compilation
The compilation with cmake should be fine with much more compiler/o.s./rootversion 
   ```
   git clone git@github.com:fabio-mon/Eop_framework.git
   cd Eop_framework
   mkdir build lib bin    
   chmod +x scripts/*.sh
   source scripts/setup.sh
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
If you want a full overview of the available options, run:
   ```
   python python/calibration.py -h
   ```

**NOTE** that all the provided path **must be absolute**

###  Set the ECALELF ntuples to be used in calibration.py
Since the calibration should run once a year on a unique set of ntuples, this setting is hard-coded in `python/calibration.py`.    
Assume that you need to run on all the ntuples `/eos/cms/store/group/dpg_ecal/alca_ecalcalib/ecalelf/ntuples/13TeV/ALCARERECO/102X_dataRun2_Sep2018Rereco_harnessCorr_newReg/EGamma-*/*/*/pedNoise/unmerged/ntuple-*.root`

###  Make the template config file
###  Run the momentum calibration
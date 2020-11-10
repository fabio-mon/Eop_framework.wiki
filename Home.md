# Eop_framework

## What is it?
Code for the monitoring and calibration of the ECAL with E/p. The algorithm and functions are basically a reorganization of ECALELF/EOverPCalibration codes displaced in different branches:
* more updated version of calibration code: https://github.com/lbrianza/ECALELF
* more updated version of monitoring code: https://gitlab.cern.ch/vciriolo/ECALELF/tree/eop
* master of ECALELF: https://gitlab.cern.ch/shervin/ECALELF       

Furthermore, this code uses the very useful CfgManager class cloned from https://github.com/simonepigazzini/CfgManager to parse options from file

## Download and setup the code       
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
    
## Manual
The manual contains the instructions to:
* Run [[ECAL intercalibration]]
* Run [[ECAL scale monitoring]]
* Compute [[Harness corrections]]



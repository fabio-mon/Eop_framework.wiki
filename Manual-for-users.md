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
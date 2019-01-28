## Prerequisites

### Modern C++ Compiler Supporting C++11 Standard

#### Linux
Use of GNU Compiler Collection 4.8.5 or higher is required for C++11 
standard support.  Using the GCC compiler supplied by the package 
management system of all modern Linux distributions should satisfy the 
requirement and is strongly recommended.

### CMake

CMake version 3.0 or higher is required.  The latest version is available 
for [download](https://cmake.org/download/) from the CMake website along
with [installation](https://cmake.org/install/) instructions.

## External Dependencies

### ROOT

hpstr is standardizing on ROOT 6. ROOT has many installation options and
optional dependencies all of which are covered in detail on the 
[Building ROOT](https://root.cern.ch/building-root) webpage. 

For example, the latest version of ROOT can be installed by issuing the
following commands:
```bash

 git clone http://github.com/root-project/root.git
 cd root
 git tag checkout -b v6-12-06 v6-12-06
 mkdir rbuild_v6_12_06
 cd rbuild_v6_12_06
 cmake -DCMAKE_INSTALL_PREFIX=../install_v6_12_06 ..
 make -j4 install

```

Once installed, the ROOT environmental variables can be setup by issuing
the following command: 

```bash
 source ../install_v6_12_06/bin/thisroot.sh
```

where install_v6_12_06 is the location of the install directory passed 
to CMake via the command `CMAKE_INSTALL_PREFIX`.

## Building bump-hunter

Once all dependencies have been installed, the following commands will 
install the software locally:
```bash
 
 git clone https://github.com/omar-moreno/bump-hunter.git
 cd bump-hunter
 mkdir build; cd build
 cmake -DCMAKE_INSTALL_PREFIX=../install -DCMAKE_BUILD_TYPE=Release .. 
 make -j4 install

```
Once the installation is complete, the bump-hunter run environment can be setup
by issuing the following commands: 
```bash
 export PATH=../install/bin:$PATH
 export LD_LIBRARY_PATH=../install/lib:$LD_LIBRARY_PATH
```
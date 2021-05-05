# Installing the Whole MINERvA 101 2021 Tutorial

All lines begin with `<path>$ ` to illustrate what directory I'm in in case you run into problems.  Remove this part of the line to run the commands yourself.

```#Prerequisites: install ROOT
~/app$ echo $ROOTSYS #Should be set by thisroot.sh.  See ROOT instructions.
/home/aolivier/app/root/opt
~/app$ echo $CVSROOT #Set this one yourself.  This is how you check out code from MINERvA CVS repositories
minervacvs@cdcvs.fnal.gov:/cvs/mnvsoft
aolivier@aolivier-Precision-7530:~$ kinit #To check out from CVS, you need a Fermilab kerberos ticket right now.  Our goal is to replace the CVS steps with github soon so this requirement goes away.

~/app$ mkdir installExampleMINERvA101 && cd installExampleMINERvA101/ #Make a directory for installing and working on this tutorial

#Check out MINERvA packages from CVS.  This will take a while.
#TODO: Copy MParamFiles and PlotUtils/data from the tutorial USB stick
~/app/installExampleMINERvA101$ cvs co Ana/PlotUtils
~/app/installExampleMINERvA101$ cvs co Ana/UnfoldUtils
~/app/installExampleMINERvA101$ git clone https://github.com/MinervaExpt/MINERvA-101-Cross-Section.git

~/app/installExampleMINERvA101$ mkdir opt && cd opt #Create an install "prefix"
~/app/installExampleMINERvA101/opt$ mkdir build && cd build #Create a build area to dump extra files CMake will generate

#Build and install PlotUtils
~/app/installExampleMINERvA101/opt/build$ mkdir PlotUtils && cd PlotUtils
~/app/installExampleMINERvA101/opt/build/PlotUtils$ CC=`which gcc` CXX=`which g++` cmake ../../../Ana/PlotUtils -DCMAKE_INSTALL_PREFIX=`pwd`/../.. -DCMAKE_BUILD_TYPE=Release #Environment variables CC and CXX only needed on the MINERvA GPVMs
#This message is normal after installing each package:
#CMake Warning at /home/aolivier/app/root/opt/cmake/ROOTConfig.cmake:155 (message):
#   ROOT component Reflex not found
#Call Stack (most recent call first):
#  CMakeLists.txt:21 (find_package)
#
#
#CMake Warning at /home/aolivier/app/root/opt/cmake/ROOTConfig.cmake:155 (message):
#   ROOT component Cintex not found
#Call Stack (most recent call first):
#  CMakeLists.txt:21 (find_package)
#
#
#Hmm, ROOT failed to set up genreflex for some weird reason.  I'll go off and try to find it myself...
#I don't need Cintex on this platform, so skipping it...

~/app/installExampleMINERvA101/opt/build/PlotUtils$ make install #Prints lots of warnings, but there should be no "error"s

#Build and install UnfoldUtils
~/app/installExampleMINERvA101/opt/build/PlotUtils$ cd .. && mkdir UnfoldUtils && cd UnfoldUtils/
~/app/installExampleMINERvA101/opt/build/UnfoldUtils$ CC=`which gcc` CXX=`which g++` cmake ../../../Ana/UnfoldUtils -DCMAKE_INSTALL_PREFIX=`pwd`/../.. -DCMAKE_BUILD_TYPE=Release #Environment variables CC and CXX only needed on the MINERvA GPVMs
~/app/installExampleMINERvA101/opt/build/UnfoldUtils$ make install

#Build and install tutorial
~/app/installExampleMINERvA101/opt/build/UnfoldUtils$ cd .. && mkdir MINERvA-101-Cross-Section && cd MINERvA-101-Cross-Section/
~/app/installExampleMINERvA101/opt/build/MINERvA-101-Cross-Section$ CC=`which gcc` CXX=`which g++` cmake ../../../MINERvA-101-Cross-Section/ -DCMAKE_INSTALL_PREFIX=`pwd`/../.. -DCMAKE_BUILD_TYPE=Release #Environment variables CC and CXX only needed on the MINERvA GPVMs
~/app/installExampleMINERvA101/opt/build/MINERvA-101-Cross-Section$ make install

#Run an example job over xrootd
#TODO: Use the USB stick
~/app/installExampleMINERvA101/opt/build/MINERvA-101-Cross-Section$ cd ../../..
~/app/installExampleMINERvA101$ mkdir test && cd test
~/app/installExampleMINERvA101/test$ cigetcert --noreuseonly --institution 'Fermi National Accelerator Laboratory' --minhours=180 #You'll probably need to be on a GPVM for this.  I have instructions on my Redmine page if you really want to use xrootd from a laptop.  Not for the faint of heart.
~/app/installExampleMINERvA101/test$ voms-proxy-init --rfc --voms=fermilab:/fermilab/minerva/Role=Analysis --noregen
~/app/installExampleMINERvA101/test$ source ../opt/bin/setup_PlotUtils.sh
~/app/installExampleMINERvA101/test$ source ../opt/bin/setup_UnfoldUtils.sh
~/app/installExampleMINERvA101/test$ source ../opt/bin/setup_MAT_IncPions.sh
~/app/installExampleMINERvA101/test$ export MPARAMFILESROOT=`pwd`/../MParamFiles
~/app/installExampleMINERvA101/test$ export MPARAMFILES=$MPARAMFILESROOT/data

~/app/installExampleMINERvA101/test$ runEventLoop
```

# Installing Just this Package
1. Install [dependencies](#Dependencies)
2. Make a working directory.  Mine is called `MINERvA101_2021/`
3. Download the complete source from [MinervaExpt](https://github.com/MinervaExpt/MINERvA-101-Cross-Section): `git clone https://github.com/MinervaExpt/MINERvA-101-Cross-Section.git src #Makes a src subdirectory for you`
4. Make a build directory: `mkdir opt && cd opt && mkdir build && cd build && mkdir MINERvA-101-Cross-Section && cd MINERvA-101-Cross-Section #opt for optimized build as opposed to debug build`
5. Run cmake to generate a build system: ``cmake ../../../src -DCMAKE_INSTALL_PREFIX=`pwd`/.. -DCMAKE_BUILD_TYPE=Release``
6. Compile and install: `make install`

For debugging, produce a `debug` build by creating a second build directory and replacing step 5 with: ``cmake ../../src -DCMAKE_INSTALL_PREFIX=`pwd`/.. -DCMAKE_BUILD_TYPE=Debug``.  This will turn on `assert()`s and include debug symbols that `gdb` and `valgrind` use to tell you line numbers of memory errors.  You probably want to rebuild each dependency in debug mode too to maximize helpfulness of the debugger.

# Usage
source /path/to/install/dir/opt/bin/setup.sh
runEventLoop #May try to read files via xrootd for now which requires voms-proxy-init and other authentication steps

# Dependencies
0. [git](https://git-scm.com/downloads): version control system.  **You probably already have this**
1. [CMake 2.8](https://cmake.org/install/): build system generator for lots of operating systems.  **You probably already have this**
2. [ROOT 6](https://root.cern/install/): object-oriented toolkit for high energy physics analysis.  Make sure to enable at least xrootd, kerberos, and Minuit for this tutorial.  **Already installed on MINERvA GPVMs**
3. [PlotUtils](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/Ana/PlotUtils): the MINERvA Analysis Toolkit and associated systematics tools (TODO: via github)
4. [UnfoldUtils](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/Ana/UnfoldUtils): MINERvA's fork of [RooUnfold](https://gitlab.cern.ch/RooUnfold/RooUnfold) with a compatibility layer for embedding systematics in histograms and MINERvA-specific systematics tweaks (TODO: via github)
5. [MParamFiles](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/MParamFiles): additional reweighting and calibration parameters for MINERvA systematics.  **Included on MINERvA 101 USB drives**

TODO: Write an `ExternalProject_add()`-based installer

# FAQs
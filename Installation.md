# Installing the Whole MINERvA 101 2021 Tutorial

All lines begin with `<path>$ ` to illustrate what directory I'm in in case you run into problems.  Remove this part of the line to run the commands yourself.

```#Prerequisites: install ROOT
~/app$ echo $ROOTSYS #Should be set by thisroot.sh.  See ROOT instructions.
/home/aolivier/app/root/opt
~/app$ export CVSROOT=minervacvs@cdcvs.fnal.gov:/cvs/mnvsoft #This is how you check out code from MINERvA CVS repositories
~/app$ kinit #To check out from CVS, you need a Fermilab kerberos ticket right now.  Our goal is to replace the CVS steps with github soon so this requirement goes away.

~/app$ mkdir installExampleMINERvA101 && cd installExampleMINERvA101/ #Make a directory for installing and working on this tutorial

#Check out MINERvA packages from CVS.  This will take a while.
#TODO: Copy MParamFiles and PlotUtils/data from the tutorial USB stick
~/app/installExampleMINERvA101$ cvs co Ana/PlotUtils
~/app/installExampleMINERvA101$ cvs co Ana/UnfoldUtils
~/app/installExampleMINERvA101$ git clone https://github.com/MinervaExpt/MINERvA-101-Cross-Section.git
~/app/installExampleMINERvA101$ cvs co MParamFiles
~/app/installExampleMINERvA101$ cvs co GENIEXSecExtract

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

#Build and install GENIEXSecExtract
~/app/installExampleMINERvA101/opt/build/UnfoldUtils$ cd .. && mkdir GENIEXSecExtract && cd GENIEXSecExtract
~/app/installExampleMINERvA101/opt/build/GENIEXSecExtract$ CC=`which gcc` CXX=`which g++` cmake ../../../GENIEXSecExtract -DCMAKE_INSTALL_PREFIX=`pwd`/../.. -DCMAKE_BUILD_TYPE=Release #Environment variables CC and CXX only needed on the MINERvA GPVMs
~/app/installExampleMINERvA101/opt/build/GENIEXSecExtract$ make install

#Build and install tutorial
~/app/installExampleMINERvA101/opt/build/GENIEXSecExtract$ cd .. && mkdir MINERvA-101-Cross-Section && cd MINERvA-101-Cross-Section/
~/app/installExampleMINERvA101/opt/build/MINERvA-101-Cross-Section$ CC=`which gcc` CXX=`which g++` cmake ../../../MINERvA-101-Cross-Section/ -DCMAKE_INSTALL_PREFIX=`pwd`/../.. -DCMAKE_BUILD_TYPE=Release #Environment variables CC and CXX only needed on the MINERvA GPVMs
~/app/installExampleMINERvA101/opt/build/MINERvA-101-Cross-Section$ make install
```

# Usage
```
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

~/app/installExampleMINERvA101/test$ runEventLoop ~/app/installExampleMINERvA101/opt/etc/playlists/CCQENu_minervame1A_DATA_Inextinguishable_merged.txt ~/app/installExampleMINERvA101/opt/etc/playlists/CCQENu_minervame1A_MC_Inextinguishable_merged.txt
```

# Special GPVM Instructions

If you've logged into a computer at Fermilab for this exercise, run this code each time you log in to work on the MINERvA 101 exercises.  That includes before [installing the tutorial](#installing-the-whole-minerva-101-2021-tutorial) for the first time.  We're setting up some of the [dependencies](#dependencies) from a standard location that the Open Science Grid and the FermiGrid can also access.

```
#Don't do any other setup before or after this.  The normal Gaudi framework setup probably interferes with ROOT 6.
#If you have problems with conflicting ROOT versions or anything mentions ROOT 5.34 after setup,
#check your ~/.bash_profile for "source" and comment out any lines like that.
source /cvmfs/minerva.opensciencegrid.org/minerva/hep_hpc_products/setups
setup root v6_10_04d -q e14:prof
setup cmake v3_7_1
```

# Dependencies
0. [git](https://git-scm.com/downloads): version control system.  **You probably already have this**
1. [CMake 2.8](https://cmake.org/install/): build system generator for lots of operating systems.  **You probably already have this**
2. [ROOT 6](https://root.cern/install/): object-oriented toolkit for high energy physics analysis.  Make sure to enable at least xrootd, kerberos, and Minuit for this tutorial.  **Already installed on MINERvA GPVMs**
3. [PlotUtils](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/Ana/PlotUtils): the MINERvA Analysis Toolkit and associated systematics tools (TODO: via github)
4. [UnfoldUtils](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/Ana/UnfoldUtils): MINERvA's fork of [RooUnfold](https://gitlab.cern.ch/RooUnfold/RooUnfold) with a compatibility layer for embedding systematics in histograms and MINERvA-specific systematics tweaks (TODO: via github)
5. [MParamFiles](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/MParamFiles): additional reweighting and calibration parameters for MINERvA systematics.  **Included on MINERvA 101 USB drives**
6. GENIEXSecExtract: "Secret" package in the MINERvA CVS repository used for the closure test.

TODO: Write an `ExternalProject_add()`-based installer

# FAQs
1. How do I set up ROOT on the Fermilab-hosted MINERvA GPVMs?  Is the ROOT version that comes with the Gaudi framework new enough?
We're going to use a newer ROOT version than what the Gaudi framework uses.  Set up ROOT (and CMake) on the GPVMs like this:
```source /cvmfs/minerva.opensciencegrid.org/minerva/hep_hpc_products/setups
setup root v6_10_04d -q e14:prof
setup cmake v3_7_1
```

2. What directory should I put the tutorial code in?  Should I run the tutorial code from the same directory?
I recommend you put the tutorial code in a different directory from the one where you run it.  This way, git won't try to commit your tutorial results if you catch a bug in the tutorial, and you'll be much less likely to erase your code changes by mistake if you start an exercise from scratch.
- On my personal computer, I put *code* in `~/app/installExampleMINERvA101` and *run the tutorial* in `~/Documents/MINERvA101_2021`
- On the GPVMs, I put *code* in `/minerva/app/users/$USER/installExampleMINERvA101` and *run the tutorial* in `/minerva/data/users/$USER/MINERvA101_2021`

### Next: [[Exercise A: The Event Loop]]
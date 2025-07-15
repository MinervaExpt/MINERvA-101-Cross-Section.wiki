# Installing the MINERvA 101 2021 Tutorial on a MINERvA GPVM

Start by connecting to a MINERvA GPVM through ssh, and try to ensure you have a clean environment. If you've previously done work on MINERvA or a different FNAL experiment, you may have to look at the .profile or .bashrc in your home are to ensure you don't have any lingering set up scripts from a different experiment. 

1. Prerequisites: setup ROOT and other dependencies with spack
```
source /cvmfs/larsoft.opensciencegrid.org/spack-v0.22.0-fermi/setup-env.sh
spack load root@6.28.12 arch=linux-almalinux9-x86_64_v3
spack load gcc
spack load cmake@3.27.9%gcc@11.4.1 arch=linux-almalinux9-x86_64_v3

export LD_LIBRARY_PATH=${ROOTSYS}/lib/root:${LD_LIBRARY_PATH} #Necessary as spack doesn't automatically set this
```
2. Create a directory for the MAT & MINERvA101 tutorial and check out required packages
```
cd /exp/minerva/app/users/$USER/
mkdir MINERvA101_2025 && cd MINERvA101_2025

git clone https://github.com/MinervaExpt/MAT.git
git clone https://github.com/MinervaExpt/MAT-MINERvA.git
git clone https://github.com/MinervaExpt/MINERvA-101-Cross-Section.git
git clone https://github.com/MinervaExpt/UnfoldUtils.git
git clone https://github.com/MinervaExpt/GENIEXSecExtract.git
```

3. Create build directories and separately build the tutorial dependencies, and finally the tutorial itself
```
mkdir opt && cd opt 

mkdir build_MAT-MINERvA && cd build_MAT-MINERvA
cmake ../../MAT-MINERvA/bootstrap -DCMAKE_INSTALL_PREFIX=`pwd`/.. -DCMAKE_BUILD_TYPE=Release 
make install

cd ..
mkdir build_GENIEXSecExtract && cd build_GENIEXSecExtract
cmake ../../GENIEXSecExtract -DCMAKE_INSTALL_PREFIX=`pwd`/.. -DCMAKE_BUILD_TYPE=Release
make install

cd ..
mkdir build_MINERvA101 && cd build_MINERvA101
cmake ../../MINERvA-101-Cross-Section -DCMAKE_INSTALL_PREFIX=`pwd`/.. -DCMAKE_BUILD_TYPE=Release
make install
```

4. Finally, set up the newly built tutorial
```
source /exp/minerva/app/users/$USER/MINERvA101_2025/opt/bin/setup.sh
```
If everything built successfully and you were able to source the setup script, you should be able to just run:
```
runEventLoop
```
Without any arguments, you will get a help message about the different data and MC playlists you can use as input, confirming that the tutorial was set up correctly. 

# Installing the MINERvA 101 2021 Tutorial on a general system

TODO

# Usage
```
#Run an example job over xrootd on a GPVM.
#If you have the MINERvA 101 USB drive, move on to Exercise A to learn how to find the files to test.
~/app/MINERvA101/opt/build$ cd ~/Documents/MINERvA101
~/Documents/MINERvA101$ source ~/app/MINERvA101/opt/bin/setupROOT6OnGPVMs.sh
~/Documents/MINERvA101$ source ~/app/MINERvA101/opt/bin/setup.sh

~/app/installExampleMINERvA101/test$ runEventLoop ~/app/installExampleMINERvA101/opt/etc/playlists/CCQENu_minervame1A_DATA_Inextinguishable_merged.txt ~/app/installExampleMINERvA101/opt/etc/playlists/CCQENu_minervame1A_MC_Inextinguishable_merged.txt
```

# Special GPVM Instructions

If you've logged into a computer at Fermilab for this exercise, run this code each time you log in to work on the MINERvA 101 exercises.  That includes before [installing the tutorial](#installing-the-whole-minerva-101-2021-tutorial) for the first time.  We're setting up some of the [dependencies](#dependencies) from a standard location that the Open Science Grid and the FermiGrid can also access.

```
#Don't do any other setup before or after this.  The normal Gaudi framework setup probably interferes with ROOT 6.
#If you have problems with conflicting ROOT versions or anything mentions ROOT 5.34 after setup,
#check your ~/.bash_profile for "source" and comment out any lines like that.
source /path/to/MINERvA101Tutorial/opt/bin/setupROOT6OnGPVMs.sh
```

# If You Have a MINERvA101 USB Drive and No Fermilab Computing Account
Older versions of our CVS dependencies are on your USB drive at `MAD_MINERvA101_2021/Ana` and `MAD_MINERvA101_2021/MParamFiles`.  You still need GENIEXSecExtract which can be downloaded [here](GENIEXSecExtract.tar.gz).  `cp -r` each directory to `$DOCS/`.  You'll also have to disable automatic code updates by passing this flag to `cmake`: `-DDISABLE_AUTO_UPDATE=ON`.

# Dependencies
0. [git](https://git-scm.com/downloads): version control system.  **You probably already have this**
1. [CMake 2.8](https://cmake.org/install/): build system generator for lots of operating systems.  **You probably already have this**
2. [ROOT 6](https://root.cern/install/): object-oriented toolkit for high energy physics analysis.  Make sure to enable at least xrootd, kerberos, and Minuit for this tutorial.  **Already installed on MINERvA GPVMs**
3. [PlotUtils](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/Ana/PlotUtils): the MINERvA Analysis Toolkit and associated systematics tools (TODO: via github)
4. [UnfoldUtils](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/Ana/UnfoldUtils): MINERvA's fork of [RooUnfold](https://gitlab.cern.ch/RooUnfold/RooUnfold) with a compatibility layer for embedding systematics in histograms and MINERvA-specific systematics tweaks (TODO: via github)
5. [MParamFiles](https://cdcvs.fnal.gov/redmine/projects/minerva-sw/repository/show/AnalysisFramework/MParamFiles): additional reweighting and calibration parameters for MINERvA systematics.  **Included on MINERvA 101 USB drives**
6. GENIEXSecExtract: "Secret" package in the MINERvA CVS repository used for the closure test.

# FAQs
1. How do I set up ROOT on the Fermilab-hosted MINERvA GPVMs?  Is the ROOT version that comes with the Gaudi framework new enough?
We're going to use a newer ROOT version than what the Gaudi framework uses.  Set up ROOT (and CMake) on the GPVMs like this:
```
source /cvmfs/minerva.opensciencegrid.org/minerva/hep_hpc_products/setups
setup root v6_10_04d -q e14:prof
setup cmake v3_7_1
```

2. What directory should I put the tutorial code in?  Should I run the tutorial code from the same directory?
I recommend you put the tutorial code in a different directory from the one where you run it.  This way, git won't try to commit your tutorial results if you catch a bug in the tutorial, and you'll be much less likely to erase your code changes by mistake if you start an exercise from scratch.
- On my personal computer, I put *code* in `~/app/installExampleMINERvA101` and *run the tutorial* in `~/Documents/MINERvA101_2021`
- On the GPVMs, I put *code* in `/minerva/app/users/$USER/installExampleMINERvA101` and *run the tutorial* in `/minerva/data/users/$USER/MINERvA101_2021`

3. I got a message about Reflex missing from ROOT.  Is my build OK?
The following message is normal after installing each package.  Reflex is a part of ROOT 5 that has been replaced in ROOT 6.  This tutorial uses ROOT 6, so it doesn't need Reflex anymore.
```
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
```

### Next: [[Exercise A: The Event Loop]]

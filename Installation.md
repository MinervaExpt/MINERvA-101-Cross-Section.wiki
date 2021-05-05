# Installing the MINERvA 101 2021 Tutorial
TODO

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
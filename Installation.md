# Installing the MINERvA 101 Tutorial on a MINERvA GPVM

You are either on a GPVM at Fermilab, or on an independent installation somewhere.   You have installed your own version of root, or you are using one that someone prepared for you on your system.  And you prepared your working areas and downloaded between three and eleven MINERvA files from the [[prerequisites]] page.

## On your own system
Assuming gcc and cmake are default as on AlmaLinux9, and you installed your choice of root yourself, you only need this
```
source /PATH/TO/MY/ROOTINSTALLATION/bin/thisroot.sh
```

## On another institution system
Like at Fermilab, another institution (university computing cluster, CERN) someone may have an adequate setup for you already, including other software and an overall setup script.  Source it.
## On a GPVM

Start by connecting to a GPVM through ssh, and try to ensure you have a clean environment. If you've previously done work on MINERvA or a different FNAL experiment, you may have to look at the .profile or .bashrc in your home area to ensure you don't have any lingering set up scripts from a different experiment.  We suppose this works for most neutrino experiment GPVMs.

1. Prerequisites: setup ROOT and other dependencies with spack
```
source /cvmfs/larsoft.opensciencegrid.org/spack-v0.22.0-fermi/setup-env.sh
spack load root@6.28.12 arch=linux-almalinux9-x86_64_v3
spack load gcc
spack load cmake@3.27.9%gcc@11.4.1 arch=linux-almalinux9-x86_64_v3

export LD_LIBRARY_PATH=${ROOTSYS}/lib/root:${LD_LIBRARY_PATH} #Necessary as spack doesn't automatically set this
```



# Now build the tutorial

2. We asked you to build a working area in the prerequisites, and suggested ~/app/MINERvA101 and ~/Documents/MINERvA101 (or ~/app/MINERvA101/doc) If you didn't do that, go back to [[prerequisites]] and do it and download the files.  The MAT and other MINERvA packages which are dependencies for the tutorial will be cloned via the bootstrap build automatically, with more discussion below.
```
cd ~/app/MINERvA101

git clone https://github.com/MinervaExpt/MINERvA-101-Cross-Section.git
```

3. Create opt, opt/build, and etc directories and move the parameter files to here.
```
mkdir opt && cd opt 

mkdir build

mkdir etc && cd etc
tar -zxvf <Path to parameter file tarball, probably in ~/Documents/ or ~/MINERvA101/doc/>
```



4. Run the CMake command for the bootstrap build to get the MINERvA code packages through git, and configure the build. Then build everything with one command!
```
cd ../build

cmake ../../MINERvA-101-Cross-Section/bootstrap -DCMAKE_INSTALL_PREFIX=`pwd`/.. -DCMAKE_BUILD_TYPE=Release

make install
```

WARNING for Developers of MINERvA code (MAT/MAT-MINERvA/etc.): The bootstrap build includes these as external projects on a specific branch. To develop on a different branch, as is recommended, the change needs to be in the `MINERvA-101-Cross-Section/bootstrap/CMakeLists.txt`. The CMake and make commands need to be run to ensure that the builder knows that the local version is on the new branch. The branch may need to exist in the remote repository before the new CMake and make commands are run, as I believe it grabs the remote branch if the local has changed branches. This is untested.

5. Finally, set up the newly built tutorial
```
source /exp/minerva/app/users/$USER/MINERvA101_2025/opt/bin/setup.sh
```
If everything built successfully and you were able to source the setup script, you should be able to just run:
```
runEventLoop
```
Without any arguments, you will get a help message about the different data and MC playlists you can use as input, confirming that the tutorial was set up correctly. 

## Download the input files to the right location

The command above won't do anything without input files in the right location.

## Let's download the input files you need for the tutorial in advance.

This version downloads five data and five MC files and a tarball with input files for flux and other weights.  There is a facility to stream the data and MC files live via xrootd, but typically that will be slow, only use it if you don't have enough disk storage for the data set.  These are big files, so lets respect the code/build vs. big file on disk or scratch split that is often used.  Wherever your Documents directory is `~/Documents/MINERvA101` or `~/app/MINERvA101/doc` cd into it and `mkdir data` and `mkdir mc` then run the following commands to get a total of eleven files.   This normally takes less than an hour, but you could get just one file of each type if 
```
mkdir data

mkdir mc

xrdcp root://fndca1.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/FluxAndReweightFiles/FluxAndReweightFiles_Tarred_Feb_20_2026_1145_FNALTime.tgz ./ ;

tar -zxvf FluxAndReweightFiles_Tarred_Feb_20_2026_1145_FNALTime.tgz ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010062_Playlist.root ./data/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010063_Playlist.root ./data/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010064_Playlist.root ./data/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010065_Playlist.root ./data/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010066_Playlist.root ./data/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110036_Playlist.root ./mc/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110037_Playlist.root ./mc/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110038_Playlist.root ./mc/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110039_Playlist.root ./mc/ ;

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110040_Playlist.root ./mc/ ;

```

To make these files available for use, you need two more steps.  The MINERvA software is expecting the flux and reweight files to be in the etc directory.  Change directory there and make some symbolic links to MATFluxAndReweightFiles and MParamFiles.  An alternative is to change the path in the 

```
cd [whereverapp]/MINERvA101/opt/etc
ln -s [whereverdoc]/MATFluxAndReweightFiles ./
ln -s [whereverdoc]/MParamFiles ./
```

Doing multiple versions of an analysis against the same input files?  If you wanted to build multiple versions of the code against a fixed location for the parameter files, that can be done by changing the symlink made in `MINERvA-101-Cross-Section/bootstrap/CMakeLists.txt` before any compiling.  For the tutorial, we're simply putting a symlink in your etc working directory by hand, or you could even literally copy the file directories there.

Secondly, those input data and MC files need to be formed into playlists.   The runEventLoop script will start with the first event of the first file in the playlist and continue to the last event of the last file of the playlist.  You can make this work with full path or relative path using commands like this:

```
ls -1 [fullPathToDocs]/data/* > playlist_DATA.txt
ls -1 [fullPathToDocs]/mc/* > playlist_MC.txt
```

Doing multiple versions of an analysis against the same input files ? Need to put them on a different (shared?) disk for some practical reason ?  So of course do that instead.

By the way, the tutorial comes with the streaming version of these inputs, even though we don't recommend it for the tutorial for performance reasons.  They are in MINERvA101/opt/etc/playlists and you can inspect how they might work.



## Next: [[Exercise A: The Event Loop]]

Below are some explainers, hints, and debris from old versions of this tutorial
 
# Access to Flux, Reweight, and Parameter Files in The Open Data Product

Delete this, its in the prerequisites

These files were tracked internally in MINERvA by CVS and have remain largely stable for quite some time. The instructions in various places reference an ability to access these files through CVS or CVMFS. As part of the open data product, we provide them similarly to the data as described at minerva.fnal.gov/getdata with an ability to get them in the directory OpenData. To download the latest with XRootD, run the following command:
```
xrdcp root://fndca1.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/FluxAndReweightFiles/FluxAndReweightFiles_Tarred_Feb_20_2026_1145_FNALTime.tgz <copyDestination>
```

Check back occasionally for the latest version. The files are unlikely to change often, but we will do our best to track changes to the product on minerva.fnal.gov/opendata.

# Usage
```
#Run an example job over XRootD on a MINERvA GPVM. All that changes are the paths, and the setup script for ROOT should be a `thisroot.sh` as discussed previously.
#These list of files are large and take awhile to run over XRootD. Exercise-A will utilize the shortened the input lists for testing, as well as discuss utilizing a local version of the input data which runs much faster and is strongly recommended where possible. 
~/app/MINERvA101/opt/build$ cd ~/Documents/MINERvA101
~/Documents/MINERvA101$ source ~/app/MINERvA101/opt/bin/setupROOT6OnGPVMs.sh
~/Documents/MINERvA101$ source ~/app/MINERvA101/opt/bin/setup.sh

~/app/installExampleMINERvA101/test$ runEventLoop ~/app/installExampleMINERvA101/opt/etc/playlists/MAD_minervame1A_DATA_xrd.txt ~/app/installExampleMINERvA101/opt/etc/playlists/MAD_minervame1A_MC_xrd.txt
```

# Dependencies (3-7 are described/built above)
0. [git](https://git-scm.com/downloads): version control system.  **You probably already have this**
1. [CMake 3.10](https://cmake.org/download/): build system generator for lots of operating systems.  **You probably already have this**
2. [ROOT 6](https://root.cern/install/): object-oriented toolkit for high energy physics analysis.  Make sure to enable at least xrootd, kerberos, and Minuit for this tutorial.  **Already installed on MINERvA GPVMs**
3. [MINERvA Analysis Toolkit (MAT)](https://github.com/MinervaExpt/MAT): the MINERvA Analysis Toolkit and associated systematics tools
4. [MINERvA-specific tools (MAT-MINERvA)](https://github.com/MinervaExpt/MAT-MINERvA): MINERvA-specific tools using the MAT
5. [UnfoldUtils](https://github.com/MinervaExpt/UnfoldUtils): MINERvA's fork of [RooUnfold](https://gitlab.cern.ch/RooUnfold/RooUnfold) with a compatibility layer for embedding systematics in histograms and MINERvA-specific systematics tweaks
6. MParamFiles and MATFluxAndReweightFiles: additional reweighting, flux, and calibration parameters for MINERvA systematics.
7. [GENIEXSecExtract](https://github.com/MinervaExpt/GENIEXSecExtract): "Secret" package in the MINERvA CVS repository used for the closure test.

# FAQs
1. How do I set up ROOT on the Fermilab-hosted MINERvA GPVMs?  Is the ROOT version that comes with the Gaudi framework new enough?
We're going to use a newer ROOT version than what the Gaudi framework uses.  Set up ROOT (and CMake) on the GPVMs like this:
```
source /cvmfs/larsoft.opensciencegrid.org/spack-v0.22.0-fermi/setup-env.sh
spack load root@6.28.12 arch=linux-almalinux9-x86_64_v3
spack load cmake@3.27.9%gcc@11.4.1 arch=linux-almalinux9-x86_64_v3
```

2. What directory should I put the tutorial code in?  Should I run the tutorial code from the same directory?
I recommend you put the tutorial code in a different directory from the one where you run it.  This way, git won't try to commit your tutorial results if you catch a bug in the tutorial, and you'll be much less likely to erase your code changes by mistake if you start an exercise from scratch.
- On my personal computer, I put *code* in `~/app/installExampleMINERvA101` and *run the tutorial* in `~/Documents/MINERvA101_2021`
- On the GPVMs, I put *code* in `/exp/minerva/app/users/$USER/installExampleMINERvA101` and *run the tutorial* in `/exp/minerva/data/users/$USER/MINERvA101_2021`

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

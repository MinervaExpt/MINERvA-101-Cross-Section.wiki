In addition to the MAT and tutorial software (which we'll discuss how to download and build in the next step), you need some other basic software and files in order to do the tutorial.  The main prerequisites are a working area in a normal style, the [ROOT](https://root.cern/) Object-Oriented Toolkit and a separate utility xrdcp to download MINERvA data files, and then some data files themselves.  This page steps you through all three.

But the first thing you should do is to setup a working area and some directories that will help keep your files organized.  It is possible to execute this tutorial either on your own laptop, a workstation at a University, or on a MINERvA or other computer at Fermilab, such as a minervagpvm.  Note that the instructions below are different for each of these cases, so be sure to follow the instructions relevant to your situation.

**In any case, we have found significant speed improvements by way of having a local copy of the data. If you are participating in a hands-on tutorial, it is greatly recommended to have some files copied locally to whichever machine you are running the tutorial on. How to do this is covered at the end of this prerequisites page.**  

# Create a Working Area
The files that you'll download and create when working through the tutorial can be divided into three categories:
1. source code (usually `.h`, `.cxx`, `.sh`, and `.py`)
2. binaries and libraries (`.so` and compiled programs)
3. documents (`.root` and most `.txt` and the input data files)

You are of course free to organize these files however you want, but we strongly recommend that you create separate directories for each of the above categories, as described below.  We also recommend that you **run** your programs in your documents directory so that their output files end up in the right place automatically.  You may find it convenient to have **two terminals** set up when you are working: one working in documents and another working on source code.

It is a good idea to keep these directories separate because:
- Documents and binaries are specific to you and the computer you are working on.  They shouldn't be in a version control system like git.  If someone else wants them, they should usually make their own.
- Fermilab has dedicated disk hardware for each of these categories.  For example, `/exp/minerva/app` runs code faster than `/pnfs` but is more expensive, and needs to be protected from the disk accidentally filling up with huge data files, so you are limited in the amount of data you can store there.  `/pnfs` is dedicated to storing large files permanently or temporarily similar to a `/scratch` area on the grid or a dedicated workstation.

Here's the directory structure you should create and use for this tutorial:
### On a Laptop where ~ in Linux and MacOS means your home directory path 
- `CODE=~/app/MINERvA101` for source code and binaries
  - `~/app/MINERvA101/opt` for **binaries** in the typical cmake style
  - Directories like `~/app/MINERvA101/MINERvA-101-Cross-Section` will be created and populated with **source code** using `git` in the next step
- `DOCS=~/Documents/MINERvA101` for **documents** such as the input and output files. Or if you have a single disk laptop or workstation, this could be `~/app/MINERvA101/docs` if you want it behind MINERvA101 and still be true to the format.

### On a MINERvA GPVM (Instructions untested on other GPVMs)
You might have to create `/exp/minerva/app/users/$USER` and/or `/exp/minerva/data/users/$USER` if you're new to MINERvA.  Just use e.g. `mkdir /exp/minerva/app/users/$USER` if so and welcome to the team :). You should also create:
- `CODE=/exp/minerva/app/users/$USER/MINERvA101` for source code and binaries
  - `/exp/minerva/app/users/$USER/MINERvA101/opt` for **binaries**
  - Directories like `/exp/minerva/app/users/$USER/MINERvA101/MINERvA-101-Cross-Section` will be created populated with **source code** using `git` in the next step
- `DOCS=/exp/minerva/data/users/$USER/MINERvA101` for **documents**

# Your First ROOT Installation

Did someone install ROOT for you already ?   Then you just need to know where it is and the setup script (sometimes just /PATH/TO/ROOT/bin/thisroot.sh) to put it in your path.   At some institutions (Fermilab, on the GVPMs, a university computing cluster, CERN, etc.) this software package is so prevalent, it's already available for you.  As long as it includes enough standard features, and also includes the external xrootd software that includes xrdcp, you can just use it.  If you are working on a minervagpvm, ROOT is already installed, so you will not need to download or build it.  Note, the versions of root through AlmaLinux9 extra repositories and yum that put things in /usr/bin/root do NOT include enough standard features, but one installed from the binary tarball from the CERN ROOT download page does.

The ROOT Object-Oriented Toolkit was written by physicists to speed up and simplify analysis of large data sets.  It comes with its own libraries, a custom (binary) file format, and an interpreter that treats c++ like a scripting language.  It even has "python bindings" that let us use its libraries from the python scripting language.  It does some things really well, which makes us happy to use it, and other things not so well, which we just have to live with.

If you are working on your own laptop, we recommend a tarball-based binary installation as your first approach (more instructions below).  You might have already done it and are ready to go.  Building ROOT "from source" requires some knowledge of CMake and can get nasty quickly, but it allows you to enable optional features like reading detector geometry files that aren't available in some tarballs.  Generally speaking, you should choose the newest version of root.  The only reason not to get the newest ROOT version is that *it might require a newer CMake or python version* than what you have on your laptop.  If that happens, especially on a Mac, just get a slightly older ROOT 6 tarball. The current version of this tutorial has been tested primarily with 6.28.12, but the newest versions 6.38.0x work without issue.

**It is crucial that your ROOT installation has XRootD enabled as this is the bare minimum for accessing the data.** Due to the running speed over XRootD streaming, it is highly recommended to copy the files locally to run as it can speed things up by factors approaching 10, so in addition you want the standalone xrootd-client package and its executable xrdcp installed on your system, which can be done by package manager or build from source. Instructions should have been sent as part of any in-person tutorial. The [Get Data page](https://minerva.fnal.gov/getdata) from the Open Data Product website has instructions if you have not been sent any, with the caveat that the files you copy should match one of the volumes of the 3 provided sizes in the playlist directory. 

We know for certain that Ubuntu versions older than 22 do not have XRootD available through `apt`, so please be warned that this may be the case as well for your operating system. We have noticed in testing that some package managers where you may get ROOT from (e.g. homebrew) will give you XRootD as well without any specific intervention. If you are building ROOT from source, you can pass the build option `builtin_xrootd`, to build XRootD also from source (requires network) during the ROOT build.


### Specifically on a Linux Laptop
We're going to get (mostly) **binaries** for ROOT, so put it in `~/app/`.  I keep it separate because ROOT stays the same for any number of experiments and applications.
1. Follow the instructions for a **tarball installation** at https://root.cern/install/ for AlmaLinux, Debian, Fedora, Ubuntu, MacOS.  When installing dependencies on Ubuntu 20.04, I had to leave out libssl-devel and a few others for which `apt install` gave me 404 errors.  They seem to already be installed as part of a fresh OS install.
2. Please get a ROOT version compiled with c++14 or c++17 support if you can.  I had to change one line in the tutorial CMakeLists.txt on Ubuntu 20 when I got a fairly recent ROOT tarball that was compiled with only c++11 support.
3. Set up ROOT in a new shell.  You have to `source /path/to/root/bin/thisroot.sh`.  Since I only ever work with one ROOT version on my laptop, I make this automatic whenever I open a terminal.  To do that, put it as a new line in your `~/.bashrc`.   Some MINERvA people use more than one ROOT version (to support old versions of GENIE for example), so they source the appropriate one each time.

### On AlmaLinux9 laptop or workstation
This enterprise-adjacent distribution is the standard at Fermilab and CERN.  Unluckily, there is a "standard" installation using yum that you can make to be default for all users, but it does not automatically install all the optional packages, and it takes a while to determine which ones are needed.  We recommend you not bother trying this because anyway almost nobody does it this way, so it doesn't matter they have a user-facing design flaw.  As long as I'm mentioning it, if you build your own for some reason, you also need to know which features to turn on, so it's only a design error in the packaging sense, its sort of true to the ROOT build philosophy.  Anyway, use the installation instructions above for your version of AlmaLinux.  

### On a MacBook
The binary tarball like above might just work.  Some MINERvA colleagues do their work on MacOS and keep build scripts and things up to date.
With `homebrew`:
1. `brew install root`
2. Install xcode to see the c++ standard libraries for things like `std::vector`.
3. You might have to `brew update root` too.

### On one of Fermilab's GPVMs
Already done for you.  I'll show you how to set up ROOT 6 on the GPVMs on the next page.  If you ever need to do this on your own, research a website by Fermilab called [SciSoft](https://scisoft.fnal.gov/).

## Every Time you Start Work
There are some commands that you will need to run every time you open a new terminal on your laptop or log in to a Fermilab GPVM.  There's a script for this under the `bash` command line, `~/.bashrc` on most laptops and `~/.bash_profile` on the GPVMs, that you can put these commands into.  Just remember that you might have to edit it one day if/when you work on another Fermilab experiment.
```
source $CODE/root/opt/bin/thisroot.sh #Set up ROOT.  On MacOS installed via Homebrew, might be /usr/local/bin/root/thisroot.sh instead/. Don't do this on the gpvm's. 
```

Note that if you are working on a minervagpvm, you have not yet setup root, so the third line above is not going to work.

# Get xrdcp from the xrootd-client standalone package

Due to the running speed over XRootD streaming, it is highly recommended to copy the files locally to run as it can speed things up by factors approaching ten. Unlike streaming, copying the data currently requires the XRootD copy command `xrdcp` available via full external XRootD build, not from within ROOT. ROOT's pre-compiled binaries do not include these runtime commands. More work is needed. For installation information for XRootD, visit [their website](https://xrootd.org/dload.html). Their documentation strongly prefers you use a package manager putting the executables in /usr/bin (for example, `yum install xrootd-client` on AlmaLinux, assuming you have sudo access). If you have experience, you can get the RPM manager to install in alternate location like your home directory (if you don't have sudo access) or even build from source using familiar cmake commands and put it wherever you want.  There are signs that an installation of xrdcp in /usr/bin and simultaneously having the version of root you installed separately in your LD_LIBRARY_PATH may accidentally have xrdcp try to use an incompatible ROOT build of the xrootd library.

AlmaLinux just run (as sudo) yum install xrootd-client

Ubuntu versions 22.04 and newer can install the xrootd-client easily with `apt`, which should give you the `xrdcp` command:
```sudo apt install xrootd-client```

For older versions of Ubuntu (and MacOS), we found a workaround using miniconda to get the xrootd-client and then symlinking from miniconda to your base environment:
```
Download miniconda and install it, if you don't already have it
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh 
bash Miniconda3-latest-Linux-x86_64.sh 

Create a conda environment with xrootd and symlink it to the default user area, allowing you to use it from outside the conda environment
conda create -n xrootd-env -c conda-forge xrootd
ln -s ~/miniconda3/envs/xrootd-env/bin/xrdcp ~/.local/bin/xrdcp 
```

The same instructions work on macOS, just replace the wget line with:
```curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh```

OR with `homebrew` simply run: 
```brew install xrootd```

Rik also suspects the xrootd streaming interface built into ROOT could be scripted to stream and simple write with the same bottom line of having a local copy.  Then one could skip the xrdcp install.  A search engine did not quickly reveal this functionality.   Let us know if you learn this is a thing.

# Let's download the input files you need for the tutorial in advance.

This version downloads five data and five MC files and a tarball with input files for flux and other weights.  You will see more about this when the MINERvA software is installed.  The data data is 2 GB, the MC is 102 GB, and two directories of Flux and Parameters are about 2 GB each when unpacked.  For the tutorial, the speedup compared to streaming the files is really helpful.  One could go back to slower streaming for production work after the tutorial, or make a local copy of all the data, whichever is preferred.

There is a facility to stream the data and MC files live, but typically that will be slow.  In this case wherever your Documents directory is `~/Documents/MINERvA101` or `~/app/MINERvA101/doc` cd into it and `mkdir data` and `mkdir mc` then run the following commands to get a total of eleven files.   This normally takes less than an hour, but you could get just two of the five MC files if its too much for your system.
```
mkdir data

mkdir mc

xrdcp root://fndca1.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/FluxAndReweightFiles/FluxAndReweightFiles_Tarred_Feb_20_2026_1145_FNALTime.tgz ./

tar -zxvf FluxAndReweightFiles_Tarred_Feb_20_2026_1145_FNALTime.tgz

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010062_Playlist.root ./data/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010063_Playlist.root ./data/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010064_Playlist.root ./data/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010065_Playlist.root ./data/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/Data/Playlist1A/MasterAnaDev_data_AnaTuple_run00010066_Playlist.root ./data/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110036_Playlist.root ./mc/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110037_Playlist.root ./mc/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110038_Playlist.root ./mc/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110039_Playlist.root ./mc/

xrdcp root://fndcadoor.fnal.gov:1095/pnfs/fnal.gov/usr/minerva/persistent/OpenData/MediumEnergy_FHC/MC/StandardMC/Playlist1A/MasterAnaDev_mc_AnaTuple_run00110040_Playlist.root ./mc/

```


### Next: [[Installation]]
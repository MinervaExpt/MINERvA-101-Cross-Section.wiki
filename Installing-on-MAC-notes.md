my Current OS: MacOS Big Sur version 11.3.1

The easiest method (for me) to install/upgrade root was ->  `brew install root` And to upgrade root  `brew upgrade root`

When trying to compile PlotUtils, the code couldn't find the Headers. error output something like ->

fatal error:‘stdlib.h’ when running make install for Mac

my solution was to

`xcode —-install`

`pushd /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/ sudo ln -s MacOSX.sdk MacOSX10.14.sdk popd`

set up paths for root for my local machine when opening a new terminal:
`source /usr/local/bin/thisroot.sh`

Update gethub: `git pull origin main`

For USB stick: to Access the files on Mac they are located in the directory of  `/Volumes`





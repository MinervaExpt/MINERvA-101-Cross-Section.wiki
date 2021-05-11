my Current OS: MacOS Big Sur version 11.3.1

When trying to compile PlotUtils, the code couldn't find the Headers. error output something like ->

fatal error:‘stdlib.h’ when running make install for Mac

my solution was to

xcode —-install

pushd /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/ sudo ln -s MacOSX.sdk MacOSX10.14.sdk popd
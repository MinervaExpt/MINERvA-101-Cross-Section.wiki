# Installing Prerequisites
The main prerequisite for this tutorial is the [ROOT](https://root.cern/) analysis toolkit.  I recommend a tarball-based installation as your first approach.  Building ROOT "from source" requires some knowledge of CMake and can get nasty quickly, but it allows you to enable optional features like reading detector geometry files that aren't available in some tarballs.  The only reason not to get the newest ROOT version is that *it might require a newer CMake or python version* than what you have on your laptop.  If that happens, especially on a Mac, just get a slightly older ROOT 6 tarball.

## On a Linux Laptop
1. Follow the instructions for a **tarball installation** at https://root.cern/install/.  When installing dependencies on Ubuntu 20.04, I had to leave out libssl-devel and a few others for which `apt install` gave me 404 errors.  They seem to already be installed as part of a fresh OS install.
2. Please get a ROOT version compiled with c++14 or c++17 support if you can.  I had to change one line in the tutorial CMakeLists.txt on Ubuntu 20 when I got a fairly recent ROOT tarball that was compiled with only c++11 support.
3. Set up ROOT in a new shell.  You have to `source /path/to/root/bin/thisroot.sh`.  Since I only ever work with 1 ROOT version on my laptop, I make this automatic whenever I open a terminal.  To do that, put it as a new line in your `~/.bashrc`.

## On a MacBook
It's as easy as `brew install root`

## On one of Fermilab's GPVMs
Already done for you.  I'll show you how to set up ROOT 6 on the GPVMs on the next page.

### Next: [[Installation]]
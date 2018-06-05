# Linux Installation

It is highly recommended that for Ubuntu Linux, you use the [GAMS Linux build scripts](https://github.com/jredmondson/gams/wiki/GAMS-Installation#linux-build-scripts). They have been designed to make MADARA installation on Linux as easy as possible. For instance, if you download and use the GAMS scripts, you can essentially build all of MADARA with the following:

`$GAMS_ROOT/scripts/linux/base_build.sh prereqs madara`

We can potentially update this Wiki to advise how to do this by hand, but right now, we advise building MADARA using the GAMS build scripts.

***

# Mac Installation

It is highly recommended that for Mac, you use the [GAMS Mac build scripts](https://github.com/jredmondson/gams/wiki/GAMS-Installation#linux-build-scripts). They have been designed to make MADARA installation on Mac as easy as possible. For instance, if you download and use the GAMS scripts, you can essentially build all of MADARA with the following (after installing Homebrew on Mac):

`$GAMS_ROOT/scripts/mac/base_build.sh prereqs madara`

***

# Windows Installation

To install on Windows in the current aceless branch (should be rolled into master soon), you should understand that the old build instructions at Sourceforge are slightly wrong. We are moving away from ACE (from the CORBA/ACE+TAO world) and are instead using STL and Boost where possible for threading, OS functionality, etc. The new requirements for installing base MADARA on Windows are the following:

***

## Windows Prerequisites

* Install Perl ([ActiveState](https://www.perl.org/get.html#win32))
* Install Git ([TortoiseGit](http://download.tortoisegit.org/tgit/)), which requires [Git for Windows](https://git-scm.com/download/win). It is highly recommended that when prompted to install command line tools, do so. The Windows Builds instructions below expect you to have command line git available. If you don't, download the MADARA repo as you would do normally with how you are comfortable on Windows.
* Download Boost ([Boost](https://www.boost.org/users/download/))
* Install Oracle JDK (if you want Java) ([preferably 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))
* Install Visual Studio (recommend 2017 but 2015 also works)

***

## Windows Build

```bash
:: Open up the Visual Studio Command Line for building. For VS 2017, it can be invoked with the following:
"C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\VsDevCmd.bat"

:: Build the system module for Boost. The following will build debug and release versions of 32 bit and 64 bit Boost
cd %BOOST_ROOT%
.\bootstrap.bat
.\b2 --with-system

:: set environment variables for BOOST locally but these should really be set in your computer's user or system
:: environment variables
set BOOST_ROOT=c:\code\boost\boost_1_67_0
set BOOST_STATIC_LIB_PREFIX=lib
set PROJECTS_ROOT=C:\code

:: Download MPC (the build system we're currently using for MADARA)
git clone https://github.com/DOCGroup/MPC.git %PROJECTS_ROOT%\MPC

:: Do a git clone of MADARA into a directory you want MADARA installed into
git clone https://github.com/jredmondson/madara %PROJECTS_ROOT%\madara


```



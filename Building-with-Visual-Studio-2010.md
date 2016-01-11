# Introduction
Building with Visual Studio 2010 isn't too painful! However, the environment must be set up correctly in order for SPASM-ng to successfully build.

This guide is basically a summary of [this guide](http://ta.speot.is/2012/04/09/visual-studio-2010-sp1-windows-sdk-7-1-install-order/), which is extremely helpful with setting up VS2010! (Seriously, this is a life-saver! Thanks to the author over there!)

# Goals
* Visual Studio 2010 SP1
* Windows SDK 7.1 (if using Express and attempting to build x64 binaries)

## Steps
1. Install your favorite edition Visual Studio 2010. Reboot if necessary.
2. Uninstall any Visual C++ 2010 runtime newer than 10.0.30319.
3. If you are using VS2010 Express, and want to build x64 binaries, install [Windows SDK v7.1](https://www.microsoft.com/en-us/download/details.aspx?id=8279)! Otherwise, skip!
   * Note that you don't have to have a x64 OS/CPU to build - the SDK has cross-compilers to let you build from any platform.
   * You might as well install this anyways - **if you don't install it at this step, you won't be able to install in the future - without uninstalling VS2010 at least!**
4. Install VS2010 SP1:
   * DO NOT RUN ANY WINDOWS UPDATE. You do not want to get SP1 from there.
   * Instead, download and mount Microsoft's official VS2010 SP1 ISO from [here](http://go.microsoft.com/fwlink/?LinkId=210710). Install SP1 from the ISO.
5. If you installed Windows SDK v7.1:
   * Download and install the [here](http://www.microsoft.com/download/en/details.aspx?id=4422) to get your x64 compiler back!
   * Microsoft's SP1 upgrade tool happily deletes your Windows v7.1 SDK compilers (especially x64!) for some reason, so you MUST install the hotfix above to get them back!

# Steps to enable COM support for VS2010 Express
(NOTE: This is a work in progress!)

1. Download [Windows Driver Kit v7.1.0](https://www.microsoft.com/en-us/download/details.aspx?id=11800).
2. Add the following paths to the project:
   * Includes: `C:\WinDDK\7600.16385.1\inc\atl71`
   * Libraries: `C:\WinDDK\7600.16385.1\lib\ATL\i386`
3. Add the following library dependencies to the project:
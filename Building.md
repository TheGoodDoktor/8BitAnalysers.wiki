# Building

The analysers can be built for the following platforms:
* Windows
* Linux
* MacOS

Projects are build using cmake

## Prerequisites
You need to have:
* git installed and configured to run from the command line
* cmake version 3.10 or newer 

## Cloning the project
Enter the following into the command line at the location you want the project:
git clone --recursive https://github.com/TheGoodDoktor/8BitAnalysers

Please note that '--recursive' is very important, if you miss it out then the sub modules won't be fetched.
To fix this you'll need enter the following into the command line:
git submodule update --init

## Building Spectrum Analyser
cd Source/ZXSpectrum\
mkdir build\
cd build\
cmake ..

You will then either have a project to open (Visual Studio/XCode) or a makefile to run (Linux)
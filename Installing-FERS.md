# Local Installation

***

NOTE: You can also use windows 10's new Windows Subsystem for Linux (WSL) and run FERS on Windows. Please see [HERE](https://docs.microsoft.com/en-us/windows/wsl/install-win10) on setting up WSL. Once setup, follow the instructions below.

***

Before following the steps below, please make sure you have run the standard apt updates:

    sudo apt update  
    sudo apt upgrade

***

## Ubuntu 14.04

FERS depends on a number of external libraries, which you need to install before attempting to build FERS. The libraries you need to have installed are:

* Boost (at least boost::threads, boost::system and boost::random header) which is available freely from http://www.boost.org
* FFTW3 which is available freely from http://www.fftw3.org
* libhdf5
* TinyXML which is available freely from http://sourceforge.net/projects/tinyxml/

On a Debian or Ubuntu system (or pretty much any other decent GNU/Linux distribution) these libraries should be available pre-packaged for your installing pleasure.

FERS also depends on the cmake system. This system can generate makefiles, VC++ projects, KDevelop projects and more from the FERS sources. Please install cmake before attempting to build FERS.

To make sure you have the correct libraries, use the line below:

    sudo apt-get install libboost-all-dev libfftw3-dev libhdf5-dev libhdf5-serial-dev build-essential cmake cmake-qt-gui python-all-dev libtinyxml-dev

Download and extract the zip.

cd into the extacted directory (by befault: cd fers/)  
    mkdir build  
    cd build  
    cmake ../  
    make  

A "fers" binary will be then be placed in the "src" directory which can be copied to a location of your choice.

FERS can be build in debug mode by replacing the "cmake ../" with cmake -DCMAKE_BUILD_TYPE=Debug ../
Note it is advisable use separate build folders for release and debug builds.

## Ubuntu 15+
Ubuntu 15+ has a few issues with the hdf5 libraries. As a result, we need to manually link to these files. The same files that are required for ubuntu 14 are required for ubuntu 15+.

Install the following prerequisites using ​sudo apt-get install
* libboost-all-dev
* libfftw3-dev
* libhdf5-dev
* libhdf5-serial-dev
* cmake
* cmake-qt-gui
* python-all-dev
* libtinyxml-dev

These can be installed using:  

    sudo apt-get install libboost-all-dev libfftw3-dev libhdf5-dev libhdf5-serial-dev build-essential cmake cmake-qt-gui python-all-dev libtinyxml-dev

Download and extract the latest FERS code from the main branch. Go into the extracted directory and run the following commands:
  
    mkdir build  
    cd build

We can try make FERS using ``$ cmake ../`` but it will run into an error. To correct this error, we need to pass the correct lib locations to cmake. If things are all default, we can use the locations mentioned below, however, to quickly locate the files, use ``$ locate filename`` in terminal to find the location of specific .so files if they are missing. To use the ``$ locate`` command, you first need to index things using ``$ sudo updatedb``.

### Without a GUI
The easiest is to simply pass the build commands directly through to cmake:

    cmake -D FERS_LIB_HDF5="/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.so" -D FERS_LIB_HDF5_HL="/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_hl.so" -D CMAKE_CXX_FLAGS="-I/usr/include/hdf5/serial/" ../

When "making" the project one has to explicitly link the hdf5 libs to the build. As such one has to pass in building flags. Denote a flag using "-D" flag. The text appearing after the flag represents the variale name (e.g. 'FERS_LIB_HDF5') followed by an "=" and the path enclosed in quotation marks.

### With a GUI
Open the GUI for cmake using ``​$ cmake-gui`` in the terminal. If you ran ``$ cmake ../`` before, you wont need to configure the GUI as it would already be configured, if not then set the location of the source code to the ‘fers’ folder and the location to build libraries as the ‘build’ folder we created. Then click ‘configure’ and select ‘Unix Makefiles’.

The most common problem is with the HDF5 files which can be found in their default location below:

FERS_LIB_HDF5:  
``/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.so``  
FERS_LIB_HDF5_HL:  
``/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_hl.so``

Check ‘Advanced’ and navigate to ‘CMAKE_CXX_FLAGS’. Enter:
``-I/usr/include/hdf5/serial/``

This is the location of the hdf5.h header file. Now click ‘Configure’ and then ‘Generate’.

Navigate to the ‘build’ folder we created earlier in terminal and use the ​make command.

    make  
    sudo make install  
    sudo ldconfig

FERS can now be called by simply typing ‘fers’ into the terminal

# Virtual Machine Installation
As an alternative to a local installation, a virtual machine can be set up with a headless instance of Ubuntu Server 14.04.6 and SSH access, to act as a virtual FERS server.

## VirtualBox Config
1. Create a new VirtualBox instance with a 50 GB fixed-size VDI hard drive. Allocate cores.
2. Install Ubuntu Server 14.04.6, without LVM. Install OpenSSH server.
3. Once logged in, update system packages then shutdown.
```
sudo apt-get update
sudo apt-get upgrade
```
4. Open Network Settings -> Adapter 1 -> Advanced -> Port Forwarding -> Add Rule
	- Name: SSH
	- Protocol: TCP
	- Host IP: 127.0.0.1
	- Host Port: 5678
	- Guest IP: 10.0.2.15
	- Guest Port: 22
5. Test SSH connection:
```
ssh -p 5678 username@127.0.0.1
```
6. Copy public SSH key to server, to avoid password prompt:
```
ssh-copy-id -p 5678 -i /public/key/path.pub username@127.0.0.1
```

## Installing FERS
- Install prerequisites:
```
sudo apt-get install -y git libboost-all-dev libfftw3-dev libhdf5-dev libhdf5-serial-dev build-essential cmake libtinyxml-dev
```
- Clone and build FERS:
```
cd
git clone https://github.com/stpaine/FERS.git
cd FERS
mkdir build
cd build
cmake ..
make -j
sudo make install
sudo ldconfig
```
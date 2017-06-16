# Ubuntu 14.04

FERS depends on a number of external libraries, which you need to install before attempting to build FERS. The libraries you need to have installed are:

* Boost (at least boost::threads, boost::system and boost::random header) which is available freely from http://www.boost.org
* FFTW3 which is available freely from http://www.fftw3.org
* libhdf5
* TinyXML which is available freely from http://sourceforge.net/projects/tinyxml/

On a Debian or Ubuntu system (or pretty much any other decent GNU/Linux distribution) these libraries should be available pre-packaged for your installing pleasure.

FERS also depends on the cmake system. This system can generate makefiles, VC++ projects, KDevelop projects and more from the FERS sources. Please install cmake before attempting to build FERS.

To make sure you have the correct libraries, use the line below:

    $ sudo apt-get install libboost-all-dev libfftw3-dev libhdf5-dev libhdf5-serial-dev build-essential cmake cmake-qt-gui python-all-dev libtinyxml-dev

Download and extract the zip.

cd into the extacted directory (by befault: cd fers/)  
``$ mkdir build``  
``$ cd build``  
``$ cmake ../``  
``$ make``  

A "fers" binary will be then be placed in the "src" directory which can be copied to a location of your choice.

FERS can be build in debug mode by replacing the "cmake ../" with cmake -DCMAKE_BUILD_TYPE=Debug ../
Note it is advisable use separate build folders for release and debug builds.

# Ubuntu 15+
Ubuntu 15+ has a few issues with the hdf5 libraries. As a result, we need to manually link to these files.

Install the following prerequisites using ​sudo apt-get install
* libboost-all-dev
* libfftw3-dev
* libhdf5-dev
* libhdf5-serial-dev
* cmake
* cmake-qt-gui
* python-all-dev
* libtinyxml-dev

    ``$ sudo apt-get install libboost-all-dev libfftw3-dev libhdf5-dev libhdf5-serial-dev build-essential cmake cmake-qt-gui python-all-dev libtinyxml-dev``

Download and extract the FERS zip.

cd into the extacted directory (by befault: cd fers/)  
``$ mkdir build``  
``$ cd build``

Open the GUI for cmake using ​cmake-gui in terminal. Set the location of the source
code to the ‘fers’ folder and the location to build libraries as the ‘build’ folder we
created. Then click ‘configure’ and select ‘Unix Makefiles’.

Ensure that all of the values in the table contain valid paths as shown below. Use
locate (filename) in terminal to find the location of specific .so files if they are missing

FERS_LIB_HDF5:  
``/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.so``  
FERS_LIB_HDF5_HL:  
``/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_hl.so``

Check ‘Advanced’ and navigate to ‘CMAKE_CXX_FLAGS’. Enter:
-I/usr/include/hdf5/serial/

This is the location of the hdf5.h header file. Now click ‘Configure’
and then ‘Generate’.

Navigate to the ‘build’ folder we created earlier in terminal and use the ​make command.

$ make

$ sudo make install

$ sudo ldconfig

Fers can now be called by simply typing ‘fers’ into the terminal
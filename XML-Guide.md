# Getting Started
This is a starting point for those wanting to make use of FERS for radar projects. The goal is to be as simple and brief as possible, and to eliminate any tedious trial-and-error in getting a simulation up and running quickly.

## What is FERS?
FERS is a simulator for radar systems.

## Installing FERS
Please see the install guide [HERE](https://github.com/WizeGye/FERS/wiki/Install-FERS)

## Using FERS
FERS works from the the command line, and was designed to be used in a Linux environment. Some work has been started towards a GUI, but currently the command-line is still used mostly.

To run a FERS simulation, one simply types:  
``$ fers [input_file.fersxml]``  
Into the command line.

## How FERS works
### FERS takes as input:  

1.  An xml file (with the extension ".fersxml") which describes the entire simulation.
2.  One or more files containing pulse waveform data. The fersxml file associates these with specific transmitters in the simulation.

### It returns as output:
1.  One or more files representing the raw radar return at the terminals of each receiver in the simulation.
2.  An optional xml file containing additional information about the simulation.

### The input and output data can be in one of two forms:
1.  CSV (comma-separated values), a text file2. HDF5 (Hierarchical data format), a more efficient binary format, in which the data must be organised in a specific way for FERS to make use of it. See [HERE](https://github.com/WizeGye/FERS/wiki/Generating-Data) for help on generating and reading HDF5 files using octave and matlab.

### Some notes on I/O:
* The values in the files represent voltages across a 1 ohm resistor. Thus to calculate the power, one takes the square of the values in the data.
* Note the returned data is normalised, and comes with a scaling factor. To obtain the actual values one must thus multiply the data by this scaling value.
* All input and output signals are in base-band i.e. the carrier component is implicit. The Nyquist sampling rate (also specified in the fersxml input file) is thus lowered: you do not need to sample at twice the carrier frequency.
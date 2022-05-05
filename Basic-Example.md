# Getting Started
This is a starting point for those wanting to make use of FERS for radar projects. The goal is to be as simple and brief as possible, and to eliminate any tedious trial-and-error in getting a simulation up and running quickly.

## What is FERS?
FERS is a simulator for radar systems.

## Using FERS
FERS works from the the command line, and was designed to be used in a Linux environment. Some work has been started towards a GUI, but currently the command-line is still used mostly.

To run a FERS simulation, one simply types:  
``$ fers [input_file.fersxml]``  
Into the command line.

## How FERS works
**FERS takes as input:**  

1.  An xml file (with the extension ".fersxml") which describes the entire simulation.
2.  One or more files containing pulse waveform data. The fersxml file associates these with specific transmitters in the simulation.

**It returns as output:**
1.  One or more files representing the raw radar return at the terminals of each receiver in the simulation.
2.  An optional xml file containing additional information about the simulation.

**The input and output data can be in one of two forms:**
1.  CSV (comma-separated values), a text file2. HDF5 (Hierarchical data format), a more efficient binary format, in which the data must be organised in a specific way for FERS to make use of it.

**Some notes on I/O:**
* The values in the files represent voltages across a 1 ohm resistor. Thus to calculate the power, one takes the square of the values in the data.
* Note the returned data is normalised, and comes with a scaling factor. To obtain the actual values one must thus multiply the data by this scaling value.
* All input and output signals are in base-band i.e. the carrier component is implicit. The Nyquist sampling rate (also specified in the fersxml input file) is thus lowered: you do not need to sample at twice the carrier frequency.

# Creating FERS Input Data
The first step is creating the pulse signal to be used by the transmitter. The matlab/octave script below generates a chirp signal.  

    function xx = chirp(start_freq, end_freq, time, samp_freq, amp)  
    %% generates a chirp signal that increases linearly from <start_freq> to <end_freq> over <time> seconds.  
    % <samp_freq> is the sampling frequency  
    % <amp> is the signal amplitude  

     end_freq_comp = (end_freq - start_freq)/(2*time);  
     fsamp = samp_freq; % set sampling frequency  
     dt =1/fsamp; % set sampling interval  
     dur = time; % set signal duration in seconds  
     tt=0:dt:dur; % create vector of time samples  
     psi =2*pi*(100+start_freq*tt+end_freq_comp*tt.*tt); % set argument for chirp function  
     xx=amp*cos(psi); % modulate signal
    end

The output of waveform needs to be saved to an HDF5 file as follows:  

**Matlab**  

    sig = chirp(1000, 10000, 0.01, 20000, 1);  
    I = real(sig);  
    Q = imag(sig);  
    hdf5write('chirp.h5', '/I/value', I, '/Q/value', Q);  

**Octave**  

    sig = chirp(1000, 10000, 0.01, 20000, 1);  
    I = real(sig);  
    Q = imag(sig);  
    save -hdf5 chirp.h5 I Q  

This is now put in the same directory as a .fersxml script, and called from within it.

# Creating Basic FERS XML File

    <!--Simulation input file. Monostatic, flying target-->
    <?xml version="1.0" ?>
    <!DOCTYPE simulation SYSTEM "../../fers-xml.dtd">
    <simulation name="sim1">

    <parameters>
     <starttime>0</starttime>
     <endtime>0.004</endtime>
     <rate>20000</rate>
     <export binary="true" csvbinary="false" xml="false"/>
    </parameters>

    <pulse name="pulse1" type="file" filename="chirp.h5">
     <power>10e3</power>
     <carrier>89e6</carrier>
    </pulse>

    <timing name="clock">
     <frequency>89e6</frequency>
    </timing>

    <antenna name="isotropic" pattern="isotropic">
    </antenna>

    <platform name="Test radar">
     <motionpath>
      <positionwaypoint>
       <x>0</x>
       <y>0</y>
       <altitude>1600</altitude>
       <time>0</time>
      </positionwaypoint>
     </motionpath>
     <fixedrotation>
      <startazimuth>0.0</startazimuth>
      <azimuthrate>0</azimuthrate>
      <startelevation>0</startelevation>
      <elevationrate>0</elevationrate>
     </fixedrotation>
     <monostatic name="Monostat" type="pulsed" antenna="isotropic" pulse="pulse1" timing="clock">
      <window_skip>0</window_skip>
      <window_length>0.001</window_length>
      <prf>1000</prf>
      <noise_temp>100</noise_temp>
     </monostatic>
    </platform>
 
    <platform name="target">
     <motionpath interpolation="linear">
      <positionwaypoint>
       <x>30000</x>
       <y>0</y>
       <altitude>1600.0</altitude>
       <time>0</time>
      </positionwaypoint>
     </motionpath>
     <fixedrotation>
      <startazimuth>0.0</startazimuth>
      <startelevation>0.0</startelevation>
      <azimuthrate>0</azimuthrate>
      <elevationrate>0</elevationrate>
     </fixedrotation>
     <target name="wings">
      <rcs type="isotropic">
       <value>50</value>
      </rcs>
     </target>
    </platform>
    </simulation>

* **Note "pulse name"** - this is where the h5 file is called, in the creation of the pulse.
* **Note "monostatic"** - this "pulse" object is used in the creation of a "monostatic" object, along with other things such as the antenna.
* **Note "target"** defines the only target of the simulation - it is a stationary target 30km away from our antenna.

# Running a FERS Simulation

Go to the folder where you have saved the sim1.fersxml file and call FERS:  
``$ fers sim1.fersxml``  
This will produce an HDF5 file containing the return received by our antenna is produced as output. It will be called
"Monostat.h5".

# Post-Processing
The data contained in the HDF5 file can be read in using the Matlab script below:  

    function [I Q scale] = loadfersHDF5(name)  
     hinfo = hdf5info(name);  
     count = round(size(hinfo.GroupHierarchy.Datasets,2)/2);  
     numelements = hinfo.GroupHierarchy.Datasets(1).Dims;  
     I = zeros(numelements*count,1);  
     Q = zeros(numelements*count,1);  
     scale = hinfo.GroupHierarchy.Datasets(1).Attributes(3).Value;  
     for k = 1:count  
      Itemp = hdf5read(hinfo.GroupHierarchy.Datasets(2*k-1));  
      Qtemp = hdf5read(hinfo.GroupHierarchy.Datasets(2*k));  
      I(1+(k-1)*numelements:k*numelements,1) = Itemp;  
      Q(1+(k-1)*numelements:k*numelements,1) = Qtemp;  
     end  
    end  

To visualize the results, a simple matched filter could be implemented as follows:  
**Matlab:**  

    [Iin Qin scale] = loadfersHDF5('Monostat.h5');  
    I_Q_scaled = (Iin + j*Qin)*scale  
    matched = conv(I_Q_scaled,sig); % perform "matched filtering"  
    figure(1) %plot output of matched filter  
    magnitude = sqrt( imag(matched).^2 + real(matched.^2) ); % get magnitude of complex signal  
    plot(magnitude(length(sig):length(magnitude))) % ignore last bit (overlap of convolution)  
    hold on  

**Octave:**  

    load -hdf5 Monostat.h5  
    Iin = [chunk_000000_I chunk_000001_I chunk_000002_I chunk_000003_I]';  
    Qin= [chunk_000000_Q chunk_000001_Q chunk_000002_Q chunk_000003_Q]';  
    I_Q_scaled = (Iin + j*Qin);  
    matched = conv(I_Q_scaled,sig); % perform "matched filtering"  
    figure(1) % plot output of matched filter  
    magnitude = sqrt( imag(matched).^2 + real(matched.^2) ); % get magnitude of complexsignal  
    plot(magnitude(length(sig):length(magnitude))) % ignore last bit (overlap of convolution)  
    hold on  

Note: the variable 'sig' is from the signal that was generated previously.

This should display what is observed at the monostatic antenna: a large spike representing the transmitted pulse, followed by the smaller echo of the target.

Remembering that we sampled this at 20khz (see line 9 of sim1.fersxml), the time delay between transmittion and return echo should make sense: It should be the time taken for the pulse to travel 30km to the target and 30km back, at the speed of light

# Next Steps: FERS Tutorial
See the `tutorial_notebook.ipynb` in `FERS/tutorials`.

# The easy way using Docker 
By Simon Lewis

The following has been tested using Debian (Ubuntu 20)	

**Install docker (if you don’t already have it).**
https://docs.docker.com/get-docker/

**Pull fers-docker** image from my dockerhub. Note that this image is built using the Ubuntu14 (trusty) base image and all the needed FERS libraries, so it is fairly bloated at the moment (~772 Mb), but will allow you to use it as an Ubuntu machine. Add any other packages you feel the need to have, once the container is running.

`sudo docker pull usernameusurper/fers-docker`

**Run the container** interactively, give it an alias (‘fers’) and mount a local folder for input/output to home directory, which will be the container’s working directory. Here I am mounting a folder called FersIO (mkdir FersIO), where I will place my fersxml simulation and pulse hdf5 files. If you want to separate the input and output directories, you can mount another directory with the -v flag (/path/to/local/dir:/path/in/container), but make note of this for your simulation paths.

`sudo docker run -it --name fers -w /home -v $HOME/Documents/FersIO:/home fers-docker `

**Exit** Container if happy

cntrl-d

**Start container** when fers is required (alternatively start with interactive (-i flag) mode and run fers from within container).

`sudo docker start fers`

**Run a fers experiment using exec** (runs without having to enter container from any path on your local system - assuming correct files are in FersIO). Make sure to first place your simulation.fersxml and pulse.h5 file inside the mounted directory. Any paths in your ‘my_sim.fersxml’ should point to the working directory ‘./’. Note, the first fers below is the name of the container (if you named it differently), and the second invokes fers. The output will be available in your local mounted directory (FersIO in the example case).

`sudo docker exec fers fers ‘my_sim.fersxml’`

You should see the FERS output printed to your stdio. 





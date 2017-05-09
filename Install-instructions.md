## Cloning the repository
We use CAROS as a submodule, so remember to clone with --recursive

`git clone --recursive https://github.com/ROVI2-SDU-GROUP1/ROVI2.git`

or

`git clone --recursive git@github.com:ROVI2-SDU-GROUP1/ROVI2.git`

If you have already cloned the repo without submodules, fetch them with

`git submodule update --init --recursive`

# ROS
## Stereo camera(Primesense)
### Install
#### Ubuntu/Debian
```sh
sudo apt-get install ros-kinetic-openni2-launch ros-kinetic-cv-bridge
```
#### Arch
Ros-Kinetic is not available in the default repositories, but can instead be installed from AUR. Example using pacaur:
```sh
pacaur -S --noconfirm  ros-kinetic-ros-core ros-kinetic-robot ros-kinetic-openni2-launch
```
### Usage:
On Arch, you need to source /opt/ros/kinetic/setup.sh before using ros commands.
```h
roslaunch openni2_launch openni2.launch	
```

## Start bumblebee node on PC
### Install
```sh
sudo apt-get install ros-kinetic-pointgrey-camera-driver
```

### Usage:
```sh
roslaunch pointgrey_camera_driver bumblebee.launch
```

### Connect to remote ROS core
```
export ROS_MASTER_URI=http://192.168.100.53:11311
```
### Listen on some interface
```
export ROS_IP=192.168.100.10
```
In the case above, the IP address of my laptop is 192.168.100.10.


# Networking
The ip address of the PC in Cell3 is:
192.168.10.53

# Dependencies for UR sim
```sh
sudo apt-get install libjava3d-java libbiojava3-java 
sudo apt-get install libxmlrpc-c++8v5:i386 
```

Then run:
```sh
./ursim-3.X/start-ursim.sh
```

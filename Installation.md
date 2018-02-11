## External dependencies
These are necessary dependencies if you want to perform loop closure with icpslam.


### g2o

To build g2o, you'll first need to install some dependencies via apt-get:

```
sudo apt-get install cmake \
                     libeigen3-dev \
                     libqglviewer-dev-qt4 \
                     libqt4-dev \
                     libsuitesparse-dev \
                     qt4-qmake
```


To build g2o out-of-source, run the following commands:
```
cd <workspace>
git clone https://github.com/RainerKuemmerle/g2o.git
cd g2o
mkdir build
cd build
cmake ..
make -j4
sudo make install
```

### GTSAM

To build GTSAM out-of-source, run the following commands:
```
cd <workspace>
git clone https://bitbucket.org/gtborg/gtsam.git
cd gtsam
mkdir build
cd build
cmake ..
make -j4
sudo make install
```

---
## ROS workspace setup

### Install dependencies
```
sudo apt-get install ros-kinetic-pcl-conversions \
                     ros-kinetic-pcl-ros                     
```

### Clone ROS packages

```
cd <workspace>/src
git clone https://github.com/YoshuaNava/spinning_lidar.git
```

### Build
```
cd <workspace>
catkin_make -DCMAKE_BUILD_TYPE=Release
```


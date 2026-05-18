### Installing AriaCoda and ROS Interface
```
sudo apt install -y doxygen ros-jazzy-rmw-zenoh-cpp libboost-dev ros-dev-tools ros-jazzy-tf2 ros-jazzy-tf2-ros ros-jazzy-tf2-geometry-msgs
source /opt/ros/jazzy/setup.bash
mkdir -p ~/construction_ws/lib
mkdir -p ~/construction_ws/src
cd ~/construction_ws/lib
touch COLCON_IGNORE
git clone https://github.com/reedhedges/AriaCoda.git
cd AriaCoda
make EXTRA_CXXFLAGS="-march=native -mtune=native" -j6
sudo make install
cd ~/construction_ws/src
git clone https://github.com/joaocandre/rosaria2.git
cd ~/construction_ws
colcon build
```

### Running ROS Interface
```
ros2 run rosaria2 rosaria2_debug
```
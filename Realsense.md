## Install
**Note: this assumes you have completed the Jetson TX2 bringup**
```
cd ~/construction_ws/lib
git clone https://github.com/realsenseai/librealsense.git
./librealsense/scripts/libuvc_installation.sh
```

## udev Rules
Run the following in the host shell, accessible with `spawn-host`
```
cd ~/construction_ws/lib/librealsense
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```

## ROS2
```
sudo apt install -y ros-jazzy-realsense2-*
ros2 run realsense2_camera realsense2_camera_node
```
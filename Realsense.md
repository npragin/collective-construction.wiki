## Install
**Note: this assumes you have completed the Jetson TX2 bringup**
```
cd ~/construction_ws/lib
git clone https://github.com/realsenseai/librealsense.git
./librealsense/scripts/libuvc_installation.sh
```

## udev Rules
```
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```
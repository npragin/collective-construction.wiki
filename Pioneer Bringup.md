### AriaCoda
```
sudo apt install -y doxygen ros-humble-rmw-zenoh-cpp libboost-dev
make EXTRA_CXXFLAGS="-march=native -mtune=native" -j6
sudo make install
```
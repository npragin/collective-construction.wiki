## Flashing Ubuntu
1. Install Ubuntu 18.04.  Use a native install, virtual machines are not recommended.
2. Install [[Nvidia SDK Manager](https://developer.nvidia.com/sdk-manager)](https://developer.nvidia.com/sdk-manager)
3. Launch SDK Manager with `sdkmanager --archived-versions` and follow [[ConnectTech Instructions](https://connecttech.com/ftp/Drivers/CTI-L4T-TX2-32.7.5-V001.tgz)](https://connecttech.com/ftp/Drivers/CTI-L4T-TX2-32.7.5-V001.tgz) to install Linux4Tegra.  Use the [[latest Board Support Package (BSP)](https://connecttech.com/ftp/Drivers/CTI-L4T-TX2-32.7.5-V001.tgz)](https://connecttech.com/ftp/Drivers/CTI-L4T-TX2-32.7.5-V001.tgz).  Note that we use the Orbitty carrier board with a regular TX2.
## Cleanup
The default Jetson is fairly maximalist, this is the script I used to remove extras and set up docker.
```
#!/bin/bash
sudo apt update
sudo apt upgrade -y
sudo apt remove -y \
    thunderbird \
    totem \
    gedit \
    aisleriot \
    gnome-calculator \
    cheese \
    gnome-calendar \
    clipit \
    leafpad \
    libreoffice* \
    lxterminal \
    gnome-mahjongg \
    gnome-mines \
    shotwell \
    gnome-sudoku \
    transmission* \
    pavucontrol \
    xarchiver \
    gnome-todo \
    gnome-software \
    unity \
    lxde* \
    openbox \
    ubuntu-advantage-tools \
    ubuntu-pro-client \
    evince \
    pcmanfm \
    onboard \
    eog \
    gpicview \
    compton
sudo apt install -y python3-pip nano git
sudo pip3 install -U jetson-stats
sudo apt autoremove -y
sudo systemctl set-default multi-user.target
sudo groupadd docker
sudo usermod -aG docker $USER
sudo reboot
```
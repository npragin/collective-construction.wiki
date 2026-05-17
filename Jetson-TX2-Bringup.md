## Flashing Ubuntu
1. Install Ubuntu 18.04.  Use a native install, virtual machines are not recommended.
2. Install [Nvidia SDK Manager](https://developer.nvidia.com/sdk-manager)
3. Launch SDK Manager with `sdkmanager --archived-versions` and follow [ConnectTech Instructions](https://connecttech.com/resource-center/kdb373/) to install Linux4Tegra.  Use the [latest Board Support Package (BSP)](https://connecttech.com/ftp/Drivers/CTI-L4T-TX2-32.7.5-V001.tgz).  Note that we use the Orbitty carrier board with a regular TX2.
## De-bloating
The default Jetson image is fairly maximalist, this is the script I used to remove extras and set up docker.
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
rm -rf Desktop/ Downloads/ Music/ Public/ Templates/ Documents/ Pictures/ Videos/ examples.desktop setup.sh
```
Note that disables graphical login.  To get back to a desktop after reboot, login then run `startx`.
## Docker Setup
```
sudo apt install -y nvidia-container-toolkit nvidia-container-runtime nvidia-docker2
sudo reboot
```
## Performance
Upon reboot, run
```
sudo nvpmodel -m 0 && sudo jetson_clocks
```
## Distrobox
To use modern version of ROS2 we use Distrobox as a compatibility layer, auto forwarding devices, networking, and user home directories while providing a Ubuntu 22.04 userspace.  First, we install Distrobox and required dependencies using:
```
sudo apt-get install -y flatpak curl neofetch
curl -s https://raw.githubusercontent.com/89luca89/distrobox/main/install | sudo sh
```
Then run the following to create our default humble image:
```
distrobox create -i nvcr.io/nvidia/l4t-cuda:12.2.2-devel-arm64-ubuntu22.04 humble --name humble --additional-flags "--runtime=nvidia"
distrobox enter humble
```
Finally, we set up bash to automatically activate the Ubuntu 22.04 environment upon login.  This is entirely for convenience, so that the Jetson will act as if natively running Ubuntu 22.04.

**Note:** This will mean that when you login you are actually inside a docker container with lots of fancy forwarding, not the host.  If you want to open a host shell, run the command `spawn-host`, which will open a terminal session on the base OS.

```
if [[ -n $CONTAINER_ID ]]; then
    if [[ "$CONTAINER_ID" == "host" ]]; then
        export PS1='\[\e[0m\]\u@\h \W\\$ \[\e[0m\]'
    else
	    export PS1="📦 $PS1"
        source /opt/ros/humble/setup.bash
        alias jtop="distrobox-host-exec jtop"
        alias spawn-host="distrobox-host-exec env CONTAINER_ID=host /bin/bash --login -i"
    fi
else
    if distrobox list | grep -q -w "humble"; then  
        export PS1='\[\e[0m\]\u@\h \W\\$ \[\e[0m\]'
        exec distrobox-enter humble
    fi
fi
```

Now Ubuntu 22.04 is installed, so go [install ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

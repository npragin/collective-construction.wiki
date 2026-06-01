## Robot Setup
Make sure the following is in the bashrc:
```
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export ROS_DISCOVERY_SERVER="192.168.0.93:11811;"
export ROS_SUPER_CLIENT=TRUE
```
On the pioneers within the automatic distrobox entry, that will look like:
```
if [[ -n $CONTAINER_ID ]]; then
    if [[ "$CONTAINER_ID" != "host" ]]; then
        export PS1="📦 $PS1"
        source /opt/ros/jazzy/setup.bash
        source /home/jetson/construction_ws/install/setup.bash
        source /home/jetson/retriever_ws/install/setup.bash
        alias jtop="distrobox-host-exec jtop"
        alias spawn-host="distrobox-host-exec ssh -t jetson@localhost 'export CONTAINER_ID="host"; exec /bin/>
        export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
        export ROS_DISCOVERY_SERVER="192.168.0.93:11811;"
        export ROS_SUPER_CLIENT=TRUE
    fi
else
    if distrobox list | grep -q -w "jazzy"; then
        exec distrobox-enter jazzy
    else
        alias db="distrobox"
    fi
fi
```

## Central Planner Setup
ssh into wallace (192.168.0.93) and run `roscore`.  This is aliased to start a fastdds discovery server by running `fastdds discovery --server-id 0`

## Local Machine Setup
If you want to see topics being published by the robots on your own machine, add the same to your .bashrc:
```
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export ROS_DISCOVERY_SERVER="192.168.0.93:11811;"
export ROS_SUPER_CLIENT=TRUE
```
then restart your ros daemon:
```
ros2 daemon stop
ros2 topic list
```

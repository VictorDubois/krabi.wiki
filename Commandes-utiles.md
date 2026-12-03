# ROS2

à mettre dans .bash_aliases :

- `alias krabi="source /opt/ros/jazzy/setup.bash && cd <path_to_workspace> && source install/local_setup.bash && export GZ_PARTITION=krabigz && export ROS_DOMAIN_ID=0 && GZ_IP=127.0.0.1`
- `alias krabiSimu="krabi && gz sim table2025.world"`
- `alias krabiRun="krabi && ros2 launch krabi_bringup krabi_launch.py xRobotPos:=0.275  yRobotPos:=0.775 zRobotOrientation:=-1.570796327"  isBlue:=false`
- `alias krabuild="colcon build --merge-install --symlink-install --cmake-args '-DCMAKE_BUILD_TYPE=RelWithDebInfo' '-DCMAKE_EXPORT_COMPILE_COMMANDS=On' -Wall -Wextra -Wpedantic"`
- `alias krabiStart="krabi && ros2 launch krabi_bringup krabi_start_simu.py"`
- `alias krabiTest="krabuild && colcon test --packages-skip ros2_aruco ros2_aruco_interfaces"`


<details>
<summary>ROS1 (obsolete)</summary>

# ROS1 (obsolete)

.bash_aliases:

```
alias krabi="cd ~/Documents/Code/catkin_ws && source devel/setup.bash"

alias compile_robot="krabi && catkin build"

alias generate_stm32="compile_robot && cd ~/Documents/Code/stm32/TestEncoder && ls -d Inc/*/ |xargs rm -r || true rm Inc/ros.h && rosrun rosserial_stm32 make_libraries.py . && git checkout -- Inc/STM32Hardware.h && git checkout -- Inc/ros/node_handle.h"

alias generate_arduino="compile_robot && cd ~/Documents/Code/Arduino/libraries/ && rm -fr ros_lib && rosrun rosserial_arduino make_libraries.py ."

alias simulate_robot="krabi && roslaunch krabi_bringup kraboss.launch"
```
</details>
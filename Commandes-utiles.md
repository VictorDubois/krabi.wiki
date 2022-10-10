.bash_aliases:

```
alias krabi="cd ~/Documents/Code/catkin_ws && source devel/setup.bash"

alias compile_robot="krabi && catkin build"

alias generate_stm32="compile_robot && cd ~/Documents/Code/stm32/TestEncoder && ls -d Inc/*/ |xargs rm -r || true rm Inc/ros.h && rosrun rosserial_stm32 make_libraries.py . && git checkout -- Inc/STM32Hardware.h && git checkout -- Inc/ros/node_handle.h"

alias generate_arduino="compile_robot && cd ~/Documents/Code/Arduino/libraries/ && rm -fr ros_lib && rosrun rosserial_arduino make_libraries.py ."

alias simulate_robot="krabi && roslaunch krabi_bringup kraboss.launch"
```
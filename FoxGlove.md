# Connect to Foxglove

You can take any PC, on which you install [Foxglove](https://foxglove.dev/).

Connect to the Raspi, ideally on ethernet (192.168.21.21) to have a good bandwidth. Otherwise it is also possible on wifi (check the IP on the GUI):
- `ssh ubuntu@192.168.21.21`

"Open connection":

<img width="500" height="450" alt="Capture d’écran du 2026-05-31 17-15-45" src="https://github.com/user-attachments/assets/5e691bb6-c0f4-49c3-a172-1abed38d03b2" />

`ws://192.168.21.21:8765` (adapt to wifi ip if relevant)

<img width="450" height="250" alt="Capture d’écran du 2026-05-31 17-16-11" src="https://github.com/user-attachments/assets/5f22457b-71a0-4d94-9c30-61145252a1cc" />

# Import a layout
A layout contains all the panels pre-configured. It is persistent, no need to do that everytime.

Here is mine for Krabi (as of 02/06/2026): [AnalyseKrabi_2.json](https://github.com/user-attachments/files/28506965/AnalyseKrabi_2.json)

To import, click on the top-left icon, then on "Layout"

<img width="150" height="230" alt="Capture d’écran du 2026-06-02 13-57-30" src="https://github.com/user-attachments/assets/7fda26a9-e118-4fdf-9ca6-cea5bbcff9e4" />

Then on "+ Add", "Import personnal layout", and select your file

<img width="300" height="200" alt="Capture d’écran du 2026-06-02 13-57-44" src="https://github.com/user-attachments/assets/ef52a393-b31e-4acf-84fa-b72915b2ba4e" />

If needed, reconnect using the previous session and select the layout using the menu at the top right.
<img width="348" height="459" alt="layout_foxglove" src="https://github.com/user-attachments/assets/4cceb68e-67bf-40c5-9dc8-4e55f731b245" />

You should then have all of these tabs

<img width="1485" height="193" alt="image" src="https://github.com/user-attachments/assets/028ec072-ce10-46d4-9c83-b931f4794f33" />

- MainView: 3D + video + some graphs + some states
- Diag: the diagnostic messages (same as on the GUI)

# PID tuning

## Set krabi in hardware-only mode 
So that the robot does not take decisions, just forwards messages to and from the hardware: lidar, motors, actuators

- ssh to the robot
- sudo systemctl stop krabi_color.service
- ~/startScripts/start_ros_hardware_only.sh
<img width="300" height="250" alt="Capture d’écran du 2026-05-31 17-15-30" src="https://github.com/user-attachments/assets/a1968bff-a8d0-485c-9fe6-1ace58f6b43e" />

## FoxGlove
- Open FoxGlove on the "Motors" tab ("MotorsAngular for the angular PID)

<img width="1529" height="975" alt="Capture d’écran du 2026-05-31 17-16-29" src="https://github.com/user-attachments/assets/429ed05a-b35b-4496-b879-91dd93ecb51d" />

- Push the Bouton d'Arrêt d'Urgence (B.A.U.)
- Click on "param" to set the current limit (unit: Ampères)
- Click on "CMD" to sent the correct mode
- Click on the left "STOP" (white button) to send a 0m/s command
- Click on "disable" to disable the motors
- Click on "Publish" (bottom right) to set the default PID values
- Remove the Bouton d'Arrêt d'Urgence (B.A.U.)
- (leave your hand near the BAU!) Click on "enable" => the robot should not move, and even refuse to move if you push it a bit

Then, if the environnement is free, and still ready to stop the robot
- set an appropriate value in the "GO" window: linear/x is in m/s (angular/z is in rad/s)
- (leave your hand near the BAU!) click on "GO" to send the command (then either click on the top-left "STOP", or press the emergency sotp button)
- The reaction of the robot will be plotted in the bottom-left window

<img width="600" height="450" alt="Capture d’écran du 2026-05-31 16-43-50" src="https://github.com/user-attachments/assets/dfa62f74-5971-4ed0-bced-7ea64b54dbba" />

You can modify the PID values in the motors_pid_set window, and restart

You can use either [this tutorial](https://tlk-energy.de/blog-en/practical-pid-tuning-guide), or (more advanced) [this tutorial](https://github.com/VictorDubois/krabi/wiki/Tuto-r%C3%A9glage-d'asservissement)

## Teleop
To then test, or just to replace the robot near the center of the table, you can use the "Teleop" table in FoxGlove

<img width="400" height="300" alt="Capture d’écran du 2026-05-31 17-16-44" src="https://github.com/user-attachments/assets/becd58f3-8107-49de-83af-fc1c8cd55c4e" />

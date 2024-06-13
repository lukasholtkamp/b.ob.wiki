 
This article lists the most necessary software that need to be met.  
Status: 09.04.2024  

# RQT graph
![Screenshot from 2024-06-05 08-54-47](https://github.com/lukasholtkamp/b.ob/assets/138714463/f5a53510-31aa-4fcb-bdd7-a99b880f8d7d)
* Joy Node:
  * This publishes what buttons and axes are being pressed/moved.
* Drive Selection Node
  * This takes the buttons pressed and changes the driving mode accordingly.
* Teleop Node:
  * This takes the button presses and axes movements and converts them into command velocities.
* Diffbot controller Node:
  * This takes in the command velocities and does the calculations to find out what speed signals need to be sent to each motor.
* Joint state broadcaster Node
  * This reads all state interfaces (position and velocity) of each wheel.
* Robot State Publisher Node:
  * This takes in the state interfaces and sends this information along with a robot description to the control manager.
* Control manager Node:
  * This takes in the description of the robot and is able to output the position and velocity information.
* Transform listener Node:
  * This transforms the axis according to ros2 control to be reflected in rviz
* Rplidar Composition Node:
  * This Node gets the lidar information and publishes it on the /scan topic

# Doxygen
## Generating website
´´´
cd b.ob/docs
doxygen dconfig
´´´

# Raspberry Pi (Rpi)
## Enable ssh on Rpi
with Rpi connected to a display, type in a terminal
```
sudo apt update
sudo apt install openssh-server -y
sudo ufw allow ssh
sudo systemctl status ssh
```
if succesful, the status should be active

## Connecting to Rpi

### Finding IP Address
Make sure you have arp-scan installed
```
sudo apt install arp-scan
```

To connect to Rpi via ssh, you need the IP address. You can run the following code in a terminal <br />
```
sudo arp-scan -l
```

and look for the name "TP-LINK TECHNOLOGIES CO.,LTD.".

You can filter the results by using this name with grep <br />
```
sudo arp-scan -l | grep "TP-LINK TECHNOLOGIES CO.,LTD."
```

However other devices may be using this TP-Link also. Hence we used the MAC address instead.<br />
```
sudo arp-scan -l | grep "<YOUR-MAC-ADDRESS>" | awk '{print $1}'
```

Note: The MAC address be in the second column of the `sudo arp-scan -l` output.

### Connecting to Rpi via SSH
Once the IP is found you can type in <br />
```
ssh ubuntu@<YOUR-IP-ADDRESS>
```

or <br />
```
ssh ubuntu@$(sudo arp-scan -l | grep "<YOUR-MAC-ADDRESS>" | awk '{print $1}')
```
## Remove password for sudo commands
To have a script that runs automatically with no input, we need to remove the password for sudo commands.
First, open visudo.
```
sudo visudo
```
at the end of the script, add line
```
<username> ALL=(ALL) NOPASSWD: ALL
```
save and close.

## Autorun the script
Create a bash script called start_up.sh
```
nano start_up.sh
```
copy and paste the following
```
#!/bin/bash

sudo killall pigpiod
sudo pigpiod

source /opt/ros/humble/setup.bash

cd b.ob

colcon build --merge-install --allow-overriding teleop_twist_joy

source install/setup.bash

ros2 launch bob_bringup diffbot.launch.py
```
Once creating the bash script, make it executable,
```
chmod -R 777 start_up.sh
```
Go to the startup application preferences on the Rpi.
Add a new start up program called start_up with the command
```
gnome-terminal -- .start_up.sh
```


# Emergency Button
- The emergency stop switch must be quickly accessible.
- The emergency stop switch must switch off all actuators on the hardware side.
- The emergency stop circuit must be implemented as normally closed.

# Gamepad

- The Xbox gamepad is to be used as a manual input device.
- The assignment of the buttons must be documented to exclude duplicate use.
- The gamepad must be able to connect to b.ob automatically.
- Various driving modes can be started and stopped via the gamepad.
- A software emergency stop is to be triggered via the Xbox gamepad, which switches off the actuators on the software side.
- It must be possible to shut down the connected controller via the gamepad.


## Buttons

| Button | Number |
|-------------|------------|
| A         | 0          |
| B         | 1          |
| X         | 3          |
| Y         | 4          |
| LB         | 6          |
| RB         | 7          |
| View         | 10          |
| Menu         | 11          |
| LSB         | 13          |
| RSB         | 14          |

## Axes

| Axes | Number |
|-------------|------------|
| LSB-X         | 0          |
| LSB-Y         | 1          |
| RSB-X         | 2          |
| RSB-Y         | 3          |
| RT         | 4          |
| LT         | 5          |
| D-Pad-X         | 6          |
| D-Pad-Y         | 7          |


## Connecting the Gamepad to the Pi
When the Gamepad not connect automatically to the Robot, follow the following steps:
* Open a Terminal on the Pi
* Open the bluetooth settings
```
bluetoothctl
```
* Press the connecting button on the Gamepad (on the Back between LT and RT)
* Start the Device scan on the Pi
```
scan on
```
* When the XBox Controller as a new Device appears 
```
[NEW] Device A5:B2:D3:A4:59:A8 Xbox Wireless Controller
```
  stop the scan
```
scan off
```
* Connect the Gamepad with the given MAC-Adress
```
connect YOUR_MAC_ADRESS
```
* Add the Gamepad now to the secure list of trusted devices
```
trust YOUR_MAC_ADRESS
```
* Now the Gamepad is fully connected and connects automatically at the next start
* Leave the Bluetooth-Tool with Ctrl-D

## Running the Joy Node:

# Battery
- The battery must not be short-circuited under any circumstances.
- The battery voltage per cell must be greater than 3.3V and smaller than 4.2V.
- The Battery should not be stored on 4.2V (100%) over a longer period, for better battery health.


# Wheel

## Wheel Driver

### Running the Motor Driver test


## Wheel Encoder & Alarm
### Running the Motor Driver test


Good examples:
* [lidarbot](https://github.com/TheNoobInventor/lidarbot/tree/main)
* [articulatedrobotics](https://articulatedrobotics.xyz/)
* [automaticaddison](https://automaticaddison.com/)
* [diffbot](https://github.com/ros-mobile-robots/diffbot)
* [linorobot](https://github.com/linorobot/linorobot2)



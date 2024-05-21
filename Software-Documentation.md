# Developer Documentation
* Software Design Description (SDD)
  * Contains the software design and architecture

* Source Code Documentation
  * Comments in code which should be readable and comprehensible

* Feature guides
  * Description on how to run a given feature on the robot
  * Test script which shows feature working
  * For complex feature, flow diagrams and other diagrams should be used to break the problem down

  
This article lists the most necessary software that need to be met.  
Status: 09.04.2024  
# Software
### Release
- The "base" branch must always be executable.
- When milestones are reached, a release must be created.
- An up-to-date user guide must be available for each release.
- An updated rough software architecture must be available for each release.
### Feature development
- New features to be developed can be created via issues and are tracked via the Projects->KanBan board.
- Features are developed in separate branches.
- Newly developed features are merged into the "base" branch via a pull request. At least one Reviewer is required.
### Documention
- The functionality of each code function must be documented with at least one short sentence directly in the code.
- Tool: Doxygen
### Coding Guidelines
- [Guidelines](https://github.com/lukasholtkamp/b.ob/wiki/Coding-Guidelines)
### Folder structure
- [Folder structure](https://automaticaddison.com/naming-and-organizing-packages-in-large-ros-2-projects/)


  
# Hardware
## Raspberry Pi
### Connecting to Raspberry Pi (Rpi)

#### Finding IP Address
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

#### Connecting to Rpi via SSH
Once the IP is found you can type in <br />
```
ssh ubuntu@<YOUR-IP-ADDRESS>
```

or <br />
```
ssh ubuntu@$(sudo arp-scan -l | grep "<YOUR-MAC-ADDRESS>" | awk '{print $1}')
```
### Remove password for sudo commands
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

### Autorun the script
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


## Emergency Button
- The emergency stop switch must be quickly accessible.
- The emergency stop switch must switch off all actuators on the hardware side.
- The emergency stop circuit must be implemented as normally closed.

## Gamepad
- The Xbox gamepad is to be used as a manual input device.
- The assignment of the buttons must be documented to exclude duplicate use.
- The gamepad must be able to connect to b.ob automatically.
- Various driving modes can be started and stopped via the gamepad.
- A software emergency stop is to be triggered via the Xbox gamepad, which switches off the actuators on the software side.
- It must be possible to shut down the connected controller via the gamepad.

### Compiling script
Go to the encoder library folder </br>
```
cd ~/b.ob/src/joy_linux
```
Then run </br>
```
bash run.sh
```
### Running the Joy Node:
Stay in the library folder </br>

Then run: </br> 
```
ros2 run joy_linux joy_linux_node
```
Then run: </br>
```
ros2 run joy_linux sub_node
```

## Battery
- The battery must not be short-circuited under any circumstances.
- The battery voltage per cell must be greater than 3.3V and smaller than 4.2V.
- The Battery should not be stored on 4.2V (100%) over a longer period, for better battery health.


## Wheel

### Wheel Driver
#### Compiling script
Go to the driver library folder </br>
```
cd ~/b.ob/src/motor_driver_library
```
Then run </br>
```
bash compile.sh
```
#### Running the Motor Driver test
Go to the build driver library folder </br>
```
cd ~/b.ob/src/motor_driver_library/build
```
Then run: 
```
sudo ./motor_driver_test
```

### Wheel Encoder & Alarm

#### Compiling script
Go to the encoder library folder </br>
```
cd ~/b.ob/src/motor_encoder_library
```
Then run </br>
```
bash compile.sh
```
#### Running the Motor Driver test
Go to the build encoder library folder </br>
```
cd ~/b.ob/src/motor_encoder_library/build
```
Then run: 
```
sudo ./motor_encoder_test
```

Good examples:
* [lidarbot](https://github.com/TheNoobInventor/lidarbot/tree/main)
* [articulatedrobotics](https://articulatedrobotics.xyz/)
* [automaticaddison](https://automaticaddison.com/)
* [diffbot](https://github.com/ros-mobile-robots/diffbot)
* [linorobot](https://github.com/linorobot/linorobot2)



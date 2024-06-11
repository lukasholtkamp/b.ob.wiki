This article lists the most necessary hardware and software requirements that need to be met.  
Status: 09.04.2024 

# Hardware

The following components were used to build B.ob.

| Component               | Documentation Link                                                                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Raspberry Pi 4 (4GB)    | [Raspberry-Pi-4-datasheet.pdf](https://github.com/lukasholtkamp/b.ob/files/15346855/Raspberry-Pi-4-datasheet.pdf)                                          |
| 2x Brushless DC Motors  | [Brushless_DC Motor_57BLF_datasheet.pdf](https://github.com/lukasholtkamp/b.ob/files/15346705/Brushless_DC.Motor_57BLF.PDF)                                  |
| 2x Motor Drivers        | [8015 BLDC_Driver_datasheet.pdf](https://github.com/lukasholtkamp/b.ob/files/15343492/8015BLDC_Driver_datasheet.pdf)<br>[ACT_BLDC-8015A-5_datasheet.pdf](https://github.com/lukasholtkamp/b.ob/files/15346725/ACT_BLDC-8015A-5_datasheet.pdf) |
| Battery (LiPo) 18.5 V    | [Productdescription_and_Manual_Hacker_Motor_LiPo_Batteries.pdf](https://github.com/lukasholtkamp/b.ob/files/15347457/Productdescription_and_Manual_Hacker_Motor_LiPo_Batteries.pdf)|
| Bluetooth 5.0 Nano USB Adapter    | [UB500_1.0_datasheet.pdf](https://github.com/lukasholtkamp/b.ob/files/15347963/UB500_1.0_datasheet.pdf)|
| Xbox One Wireless Controller    |-|
| TP-LINK 150Mbps High Gain Wireless USB Adapter     | [TP-LINK-TL-WN722N-WLAN-Stick-USB-2.0-150MBit-s_datasheet.pdf](https://github.com/lukasholtkamp/b.ob/files/15348115/TP-LINK-TL-WN722N-WLAN-Stick-USB-2.0-150MBit-s_datasheet.pdf)<br>[TP-LINK-TL-WN722N-WLAN-Stick-USB-2.0-150MBit-s_User_Guide.pdf](https://github.com/lukasholtkamp/b.ob/files/15348116/TP-LINK-TL-WN722N-WLAN-Stick-USB-2.0-150MBit-s_User_Guide.pdf) |
| Emergency Stop Switch Push Button 660V 10A    |-|
| Buck converter LM2596S     | [LM2596_datasheet.pdf](https://github.com/user-attachments/files/15509898/LM2596_datasheet.pdf) |
| 2x MOSFET, N-Kanal     | [IRFD210_IR_datasheer.pdf](https://github.com/user-attachments/files/15509974/IRFD210_IR_datasheer.pdf) |
| Metal film resistors     | [MFLR_datasheet.pdf](https://github.com/user-attachments/files/15510099/MFLR_datasheet.pdf) |
| RPLIDAR A1 360°     | [RPLIDAR A1_datasheet.pdf](https://github.com/user-attachments/files/15544210/RPLIDAR.A1_datasheet.pdf) <br> [RPLIDAR A1_usermanual.pdf](https://github.com/user-attachments/files/15544214/RPLIDAR.A1_usermanual.pdf)|

# Software
## Operating System 
Linux Ubuuntu 22.04

## ROS version
* Humble

## Software
* Git

## Packages
* ros-humble-ros-gz
* ros-humble-ros2-control
* ros-humble-ros2-controllers
* libi2c-dev
* i2c-tools
* libi2c0
* ros-humble-gazebo-ros-pkgs
* ros-humble-xacro
* ros-humble-slam-toolbox
* ros-humble-navigation2
* ros-humble-nav2-bringup
* ros-humble-robot-localization
* ros-humble-twist-mux

## GPIO
To use gpio pins, you need to install pigpio

## Installing packages
You can install most of the packages over the following command:
```
sudo apt-get install <package-name>
```

You can run the following bash script to install all dependencies and packages needed:


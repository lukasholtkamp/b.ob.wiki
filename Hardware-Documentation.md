# Hardware Documentation
  * Diagrams/Pictures of circuits
  * Explanation of which hardware is being used and links to documentation

This article lists the most necessary hardware requirements that need to be met.  
Status: 09.04.2024  
# Hardware requirements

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

# Wiring Diagram

![B ob_Breadboard_WiringDiagram_V1](https://github.com/lukasholtkamp/b.ob/assets/94400561/1992ef49-7069-4cba-a9d4-47a28d43fee5)

For the detailed circuit diagram, click the link below:<br>
[B.ob_CircuitDiagram_V1.pdf](https://github.com/lukasholtkamp/b.ob/files/15348348/B.ob_CircuitDiagram_V1.pdf)

### Circuit Signals

| Signal | GPIO-Board | GPIO-BCM | Wire Color |
|-------------|------------|----------|------------|
| 3.3V        | 01          | 3.3V        | Green        |
| 5V         | 02          | 5V        | Red       |
| GND         | 39          |  GND        | Black      |
| Left-ALM         | 15          |  GPIO 22        | Blue      |
| Right-ALM         | 22          |  GPIO 25        | Blue      |
| Left-Encoder         | 16          |  GPIO 23        | Brown      |
| Right-Encoder         | 18          |  GPIO 24        | Brown      |
| Left-F/R         | 31          |  GPIO 06        | White      |
| Right-F/R         | 35          |  GPIO 19        | White      |
| Left-PWM         | 33          |  GPIO 13        | Orange      |
| Right-PWM         | 32          |  GPIO 12        | Orange      |

| ![Rasberry-Pi-4_Pinout](https://github.com/lukasholtkamp/b.ob/assets/94400561/42cf8ead-288b-4bab-b721-64130baa1901) |
|:--:|
| *Raspberry Pi 4 Pinout* |


# Motor Driver


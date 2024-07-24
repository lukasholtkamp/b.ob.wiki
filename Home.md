# Welcome to B.OB's Wiki
B.OB is a differential drive robot which is controlled using ROS2 Humble running on a Raspberry Pi 4. 

## Current status
B.OB currently has 2 driving modes, Basic and Assisted. 
* Basic Driving is teleoperation via a controller using no extra sensors.
* Assisted Driving uses sensors to enhance the capabilities of bob such as:
  * Mapping with SLAM using Lidar

    ![Bob_SLAM](https://github.com/user-attachments/assets/b936f409-9442-4920-a44e-085fce1e72bc)

  * Lateral controller using the IMU

    ![Bob_PID](https://github.com/user-attachments/assets/b326bcfc-d341-4084-8f6a-dea6a1f88bd6)

  * Localization by fusing the IMU sensor and wheel encoders via an Extended Kalman Filter(EKF).

    ![Bob_IMU](https://github.com/user-attachments/assets/c920546d-8ee9-42b5-9404-a9bc3db44e03)

## Next Goal
Autonomous driving is the next goal for B.ob.

![Autonomous_navigation](https://github.com/user-attachments/assets/7756cd2e-c514-40a8-bd17-661a63059be5)

Note: This video is done purely in simulation

## [Configuration Files](https://github.com/lukasholtkamp/b.ob/wiki/Configuration-Files)
Here you will find links and explanations to the different parameter files we use and how to tune them.

## [Documentation Guidelines](https://github.com/lukasholtkamp/b.ob/wiki/Documentation-Guidelines)
Here you will find our guidelines for maintaining good quality code, our folder structure and other details pertaining to documentation.

## [Getting Started](https://github.com/lukasholtkamp/b.ob/wiki/Getting-Started)
Here is a section to help new members onboard in terms of recommended software and tutorials to watch.

## [Hardware Documentation](https://github.com/lukasholtkamp/b.ob/wiki/Hardware-Documentation)
Here we have all the different wiring diagrams as well technical specifications.

## [Requirements](https://github.com/lukasholtkamp/b.ob/wiki/Requirements)
Here are where the links and pdfs to the various datasheets can be found. Also the software packages which needed to be downloaded on the raspberry pi.

## [Simulation](https://github.com/lukasholtkamp/b.ob/wiki/Simulation)
Here are the guides for how to use the gazebo simulation.

## [Software Documentation](https://github.com/lukasholtkamp/b.ob/wiki/Software-Documentation)
Here we document all processes of the Software from explaining the ROS node graphs and setting up certain functions on the Rpi4 to calibrating and connecting other hardware.

## [User Guide](https://github.com/lukasholtkamp/b.ob/wiki/User-Guide)
Here you find quick start guides and explanations for running various algorithms on B.OB


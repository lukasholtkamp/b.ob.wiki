# Running simulation
On your laptop terminal run:
```
cd b.ob/src/bob
```
Then run:
```
bash run_sim.sh
```
```
source install/setup.bash
```
```
ros2 launch bob_simulation launch_sim.launch.py
```

***

# Creating URDF Files

The Unified Robotics Description Format (URDF) is an XML specification widely used in both academia and industry to model multibody systems such as robotic arms for assembly lines and animatronic robots for theme parks. URDF is particularly popular among users of the Robotics Operating System (ROS).

## How to Create a URDF File for B.Ob

To learn how to create a URDF file for B.Ob, watch the following tutorial video:
[Creating a rough 3D model of our robot with URDF](https://www.youtube.com/watch?v=BcjHyhV0kIs&list=PLunhqkrRNRhYAffV8JDiFOatQXuU-NnxT&index=3)

***

# Rviz
If you want to view sensor data on Rviz, in a separate terminal run:
```
rviz2 -d $(colcon_cd bob && pwd)/config/view_bot.rviz
``` 

***

# Gazebo
## Build a world

# Controlling robot
Make sure you have teleop-twist- keyboard installed
```
sudo apt-get install ros-humble-teleop-twist-keyboard
```
to move the robot, run:
```
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```
This terminal has to be selected for the commands to be transferred through to the robot


***

# Ped Sim
TBD
***

# Building a scenario
TBD
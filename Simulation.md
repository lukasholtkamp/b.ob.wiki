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

# Creating urdf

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
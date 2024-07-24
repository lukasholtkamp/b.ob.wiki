## Running the Simulation

To run the simulation on your laptop, follow these steps:

1. Open your terminal and navigate to the `b.ob` folder:
    ```sh
    cd b.ob/
    ```

2.  Change `/path/to/your` to your own path. For example:`/home/bertrandt/b.ob/src/map2gazebo/models/`<br>Then, execute the following commands:
    ```sh
    git checkout Simulation-base
    colcon build

    export GAZEBO_MODEL_PATH=/home/path/to/your/b.ob/src/map2gazebo/models/
    export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/home/path/to/your/b.ob/src/pedsim/pedsim_gazebo_plugin/models
    export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:/home/path/to/your/b.ob/src/pedsim/pedsim_gazebo_plugin/worlds
    export GAZEBO_PLUGIN_PATH=$GAZEBO_PLUGIN_PATH:/home/path/to/your/b.ob/src/pedsim/pedsim_gazebo_plugin/src

    source /usr/share/gazebo/setup.sh

    source install/setup.bash
    ```

You can run the simulation in two modes:

### With Static Obstacles
```
ros2 launch bob_simulation launch_sim.launch.py
```

### With Dynamic Obstacles
```
ros2 launch bob_simulation launch_sim_people.launch.py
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

***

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
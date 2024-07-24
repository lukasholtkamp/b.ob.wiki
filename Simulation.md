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

## Building a World

To build a new world in Gazebo, follow these steps:

#### 1. Open your terminal and type:
    ```sh
    gazebo
    ```
   This will open the Gazebo environment.
   ![1](https://github.com/user-attachments/assets/599f5b72-e6cb-4014-9abc-f8e6aad37f97)


#### 2. To add objects and create your own world, go to the "Insert" tab.

   ![2](https://github.com/user-attachments/assets/b0646780-dd2e-42c4-a509-eacb980a7f4d)


#### 3. You can add objects using the symbols where the green circle is located. To change the position, orientation, etc., use the symbols in the red circle.
   ![3](https://github.com/user-attachments/assets/0e3875ed-7a8a-423c-a8f4-df9f4ce44281)


#### 4. After creating your world, press `Ctrl + Shift + S` and save your world with a `.world` file extension (e.g., `my_world.world`).
   ![4](https://github.com/user-attachments/assets/d8bfc356-fabf-4207-8d17-4de83c17eb5f)

#### 5. If you want to respawn B.Ob in your world, move your saved world file to the `bob_simulation/worlds/` directory.

#### 6. Edit the `launch_sim.launch.py` file in this directory and update the `world_filename` variable with the name of your world. For example:
    ```python
    world_filename = "my_world.world"
    ```
   ![5](https://github.com/user-attachments/assets/09dea488-ff22-4420-9e22-2b0faa0a3a76)

#### 7. Then run
    ```sh
    colcon build
    source install/setup.bash
    ros2 launch bob_simulation launch_sim.launch.py
    ```
to respawn B.ob in your world
- *Note: If you want to edit your world make sure you remove bob from gazebo.*

   ![6](https://github.com/user-attachments/assets/e2dcb7a6-3c87-4b26-a95f-2a14c6fe4f4c)



 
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
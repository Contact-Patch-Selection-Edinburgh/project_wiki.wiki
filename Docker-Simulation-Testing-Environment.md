# Login info
username: steve 
password: slmc123

# Preparation (Docker)
* Install docker engine
* Clone https://github.com/pal-robotics/pal_docker_utils/ package and configure nvidia support according to the guideline

# Preparation (Host Code)
* Create ~/Desktop/catkin_ws (will be shared with Docker)
* Clone package https://github.com/Contact-Patch-Selection-Edinburgh/sl1m_fixed_combinatorials and https://github.com/Contact-Patch-Selection-Edinburgh/memmo_talos_quasi_static_execution and https://github.com/jjiayu/pal_gazebo_worlds_slmc inside catkin_ws/src
* Instal talos_rbprm

# Run simulation
* (Terminal 1) Go to "pal_docker_utils/scripts/" Start docker with the command:
```
./pal_docker.sh
```
The command runs the docker. The catkin_ws of the host is mapped to the folder "/catkin_ws" in the docker.

* (Terminal 2) Check current Docker image ID
```
docker ps
```
We denote the docker ID as "DockerID"

* (Terminal 3) Run simulation in Docker

source bash files
```
source /catkin_ws/src/load.bash
```

run gazebo simulation with flat env
```
roslaunch memmo_talos gazebo_simulator.launch
```

or run gazebo simulation with pre-designed env (stored in pal_gazebo_worlds_slmc package)
```
roslaunch memmo_talos gazebo_simulator.launch world:=sl1m_stairs
```

* (Terminal 4) Run Torque Controller in Docker
```
source /catkin_ws/src/load.bash
roslaunch talos_pal_locomotion talos_dcm_walking_controller.launch
```

* (Terminal 5) Generate Contact Surface Sequence with Steve/Saeid's code in the HOST PC (This is just a piece of code reacts like a place holder, now it is a mannually generated sequence of contact surfaces)

```
python3 ~/Desktop/catkin_ws/sl1m_fixed_combinatorials/planning_code/contact_surface_sequence_gen.py
```

* (Terminal 6) Generate Footstep plan in the HOST PC 
```
python3 ~/Desktop/catkin_ws/sl1m_fixed_combinatorials/planning_code/footstep_compute.py
```

* (Terminal 7) Send the planned footstep to rosparams in Docker (Note: Use python2)
```
source /catkin_ws/src/load.bash
python /catkin_ws/src/sl1m_fixed_combinatorials/planning_code/send_footsteps.py
```

* (Terminal 8) Execute the Footsteps in Docker
```
source /catkin_ws/src/load.bash
rosrun memmo_talos static_steps_debris -d 1. -u 1
```
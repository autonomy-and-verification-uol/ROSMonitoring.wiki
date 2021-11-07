The first part of this tutorial includes describes the requirements and instructions on how to obtain Docker and set up our ROSMonitoring image. The second part shows how to run our Docker image as well as applying ROSMonitoring to a case study with the Jackal robot in ROS/Gazebo.

# First Part: Installing Docker

## Requirements
- Linux (tested on Ubuntu, any version)
- NVIDIA graphics card (tested on dedicated graphics card)

## Instructions
- Install Docker, stop at ``Setting up NVIDIA Container Toolkit'' (https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html\#docker)
- Install proprietary graphics card driver only if you don't already have one, you can check in the Software & Updates under the Additional Drivers tab (https://www.nvidia.com/Download/index.aspx?lang=en-us)
- Install Docker NVIDIA, make sure the test at the end works (https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html\#setting-up-nvidia-container-toolkit)
- Open a terminal and run: `docker run angeloferrando/rosmonitoring-tutorial`
- Download the script run.sh (https://drive.google.com/file/d/1i96qTUfn2bpV330ItALNyhmqwbyAJc6R/view?usp=sharing)
- Change permission: `chmod +x run.sh`
- Run the script with `./run.sh`, if it works you should be inside the container's terminal, otherwise if it is taking too long, cancel (ctrl+c) and try the command again

# Second Part: Trying ROSMonitoring

## Step by step to run the Jackal simulation with ROSMonitoring:
1) Open a terminal and navigate to this repository
2) Build the docker image: `sudo ./build.sh` (if scripts are not runnable: `chmod +x script.sh`)
3) Run the docker image: `sudo ./run.sh`
4) Launch the simulation: `roslaunch jackal_gazebo jackal_world.launch config:=front_laser` (n.b., the first time Gazebo will take a lot of time to prepare the world)
5) On RViz click Set 2D Nav Goal and click somewhere not close to walls on the RViz map for the Jackal to start moving there
6) Move inside ROSMonitoring folder: `cd /catkin_ws/ROSMonitoring/`
7) Test the instrumentation process works:
   * `cd generator/`
   * `./generator --config_file tutorial.yaml`
8) If the previous command works, no error message should be printed on the terminal and the `safety_distance.py` monitor should be present in `/catkin_ws/ROSMonitoring/src/`
9) Copy the entire monitor folder into the catkin workspace: `cp -r /catkin_ws/ROSMonitoring/monitor/ /catkin_ws/src/`
10) Compile the catkin workspace:
   * `cd /catkin_ws/`
   * `catkin_make`
11) Now both beginners_tutorial and monitor repositories are compiled and ready to be run
12) Type `docker ps` and copy the id (will be a bunch of random numbers/characters)
13) Open another terminal, and type: `docker exec -it <container> bash` (with `<container>` the image id of the container running rosmon-tutorial)
14) In the new terminal, type:
   * `cd ROSMonitoring/oracle/TLOracle/`
   * `geany safety_distance_property.py`
15) Inside gedit, paste the following code and save the file:
```
import oracle
PROPERTY = "once[0:3]{front_distance}"
predicates = dict(
    time = 0,
    front_distance = False
)
def abstract_message(message):
    if message['ranges'][360] >= 1:
        predicates['front_distance'] = True
    else:
        predicates['front_distance'] = False
    return predicates
```
16) Run the oracle with the property just created: `python3 oracle.py --online --discrete --port 8080 --property safety_distance_property`
17) Open another terminal, and type: `docker exec -it <container> bash` (with `<container>` the image id of the container running rosmon-tutorial)
18) Inside the new terminal, type:
   * `source devel/setup.bash`
   * `chmod +x /catkin_ws/src/monitor/src/*.py`
   * `roslaunch monitor run.launch`
19) Open another terminal, and type: `docker exec -it <container> bash` (with `<container>` the image id of the container running rosmon-tutorial)
20) On the new terminal, type:
   * `source devel/setup.bash`
   * `rostopic echo /safety_distance/monitor_verdict`

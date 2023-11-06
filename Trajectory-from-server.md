# Purpose

To make the simulated vehicles behave as close to the real vehicles as possible, some functionalities have been created that allow a simulation to connect to a server to collect the trajectories of the vehicles. The trajectories of real vehicles are planned by a trajectory planner script that sends the information to a server which sends it on to the vehicles. The TrajectoryDistributor class connects to the server and on a separate thread, it receives trajectory data whenever available and distributes them among the vehicles that take part in the simulation. For this to work, the simulated vehicles are expected to have a RemoteTrajectory type of trajectory object.

## TrajectoryDistributor class

The class can be found in aiml_virtual/trajectory/remote_trajectory.py.

The class can work in two different modes:
* ```skyc_play_mode = False```: the default mode where the server sends all the trajectory information (bezier curves) and commands (take off, start, land, etc.). At the end of the scenario, the server also sends the entire thing as a SKYC file that the class saves to hard disk.
* ```skyc_play_mode = True```: where the class loads the trajectories from a SKYC file, initializes the vehicles' trajectories and waits for a "show" command from the server.

The constructor of the class needs the list of simulated vehicles, a file path of where to save or from where to load the SKYC file, and a boolean to determine which mode the class is supposed to run in. Then, the instance of the class can be connected to the server with the *connect()* method by specifying the IP address and the port of the server. After that, the background thread can be started. It runs on a different thread simultaneously with the simulator so as not to cause jams during simulation.

The list of simulated vehicles can be acquired from the simulator object. Currently, the TrajectoryDistributor class only handles crazyflies. Whenever a new drone ID is received from the server (e.g. ```09_CMDSTART_upload```), it is paired with one of the crazyflies in the simulation. The information about which ID belongs to which crazyflie is stored in a dictionary (```id_to_vehicle```). Later, this dictionary is used when a new command is received for an already existing ID. The vehicle is grabbed from the dictionary and its trajectory is manipulated according to the received command.

## RemoteDroneTrajectory class

The class can be found in aiml_virtual/trajectory/remote_trajectory.py.

The TrajectoryDistributor class assumes that the simulated vehicles it handles have this type of trajectory object. As of now, the cars' trajectory cannot be obtained from the server, therefore, only drones have been made a remote trajectory class. This is also a subclass of TrajectoryBase.

The class has a threading.Lock object to make it thread safe. Whenever the trajectory is being evaluated or updated, the lock is activated so that only one thread can have access to the trajectory data at a time. The trajectory data should be a dictionary in the following format (the point values are not necessarily valid, but it has to be a list of lists like below, for exact explanation, ask Botond Gaál):

```
{
"version": 1,
"points": [[0, [1.0, 0.5000000000000001, 0], []], [4.001184600005217, [1.0, 0.5000000000000001, 0.3], []]],
"takeoffTime": 0.0,
"landingTime": 5.0,
"type": COMPRESSED
"has_yaw": False
}
```

# How to use the classes

```
1. initialize the scenario with the required buildings and vehicles
2. create controllers for the vehicles
3. create a RemoteTrajectory object for each required vehicle
4. initialize the TrajectoryDistributor object with the list of vehicles acquired from the simulator object
5. run the simulator
```

In the following example, the TrajectoryDistributor class is operated in skyc_play_mode = True. It is assumed that in the skyc_save_directory, there is a latest_skyc_filename.txt file which contains the path and filename of the SKYC file that needs to be loaded. For example:

![Screenshot 2023-10-19 144253](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/41c20e5f-a224-4c54-92b0-447ee85e2db8)


```python
from aiml_virtual.trajectory import TrajectoryDistributor, RemoteDroneTrajectory
from aiml_virtual.controller import GeomControl
from aiml_virtual.simulator import ActiveSimulator
from aiml_virtual.xml_generator import SceneXmlGenerator
from aiml_virtual.object.drone import DRONE_TYPES
from aiml_virtual.object import parseMovingObjects, parseMocapObjects
import os

RED = "0.85 0.2 0.2 1.0"
BLUE = "0.2 0.2 0.85 1.0"

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xmlBaseFileName = "scene_base.xml"
save_filename = "built_scene.xml"

scene = SceneXmlGenerator(xmlBaseFileName)

drone0_name = scene.add_drone("0 0 0", "1 0 0 0", RED, DRONE_TYPES.CRAZYFLIE)
scene.save_xml(os.path.join(xml_path, save_filename))

virt_parsers = [parseMovingObjects]
mocap_parsers = [parseMocapObjects]

control_step, graphics_step = 0.01, 0.02
xml_filename = os.path.join(xml_path, save_filename)

simulator = ActiveSimulator(xml_filename, None, control_step, graphics_step, virt_parsers, mocap_parsers, connect_to_optitrack=False)

drone0 = simulator.get_MovingObject_by_name_in_xml(drone0_name)

trajectory0 = RemoteDroneTrajectory(can_execute=False, init_pos="0 0 0")
controller0 = GeomControl(drone0.mass, drone0.inertia, simulator.gravity)

drone0.set_trajectory(trajectory0)
drone0.set_controllers([controller0])

td = TrajectoryDistributor(simulator.get_all_MovingObjects(), os.path.join(abs_path, ".."), True)
if td.connect("192.168.2.77", 6002):
    td.start_background_thread()

while not simulator.glfw_window_should_close():

    simulator.update()
    
simulator.close()
```

In the following example, the TrajectoryDistributor class is operated in skyc_play_mode = False.

```python
from aiml_virtual.trajectory import TrajectoryDistributor, RemoteDroneTrajectory
from aiml_virtual.controller import GeomControl
from aiml_virtual.simulator import ActiveSimulator
from aiml_virtual.xml_generator import SceneXmlGenerator
from aiml_virtual.object.drone import DRONE_TYPES
from aiml_virtual.object import parseMovingObjects
import os

RED = "0.85 0.2 0.2 1.0"
BLUE = "0.2 0.2 0.85 1.0"


abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xmlBaseFileName = "scene_base.xml"
save_filename = "built_scene.xml"

scene = SceneXmlGenerator(xmlBaseFileName)

drone0_name = scene.add_drone("0 0 0", "1 0 0 0", BLUE, DRONE_TYPES.CRAZYFLIE)
scene.save_xml(os.path.join(xml_path, save_filename))
scene.save_xml(os.path.join(xml_path, save_filename))

virt_parsers = [parseMovingObjects]
mocap_parsers = None

control_step, graphics_step = 0.01, 0.02
xml_filename = os.path.join(xml_path, save_filename)

simulator = ActiveSimulator(xml_filename, None, control_step, graphics_step, virt_parsers, mocap_parsers,
                            connect_to_optitrack=False)

drone0 = simulator.get_MovingObject_by_name_in_xml(drone0_name)

trajectory0 = RemoteDroneTrajectory(can_execute=False, init_pos="0 0 0")
controller0 = GeomControl(drone0.mass, drone0.inertia, simulator.gravity)

drone0.set_trajectory(trajectory0)
drone0.set_controllers([controller0])

td = TrajectoryDistributor(simulator.get_all_MovingObjects(), os.path.join(abs_path, ".."), False)
if td.connect("192.168.2.77", 7002):
    td.start_background_thread()

while not simulator.glfw_window_should_close():

    simulator.update()
    
simulator.close()
```
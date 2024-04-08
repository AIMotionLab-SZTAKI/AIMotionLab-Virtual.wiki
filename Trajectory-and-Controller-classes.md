In this page, the concept of trajectory and controller of the vehicles will be discussed.

As mentioned earlier, the simulator only knows that the simulated vehicles have an ```update()``` method which has to be called at every control step. In this method, the developer can put basically anything, but it is recommended to use two separate classes for the vehicle's trajectory and controller. It is assumed that the trajectory class has a method called ```evaluate``` and the controller class has one called ```compute_control``` but they can be constructed in any other way that makes sense.

Conceptually, the update method of the vehicles is the following:

```python
    def update(self, i, control_step):

        setpoint = self.trajectory.evaluate(self.state, i, control_step)

        time = i * control_step
        control = self.controller.compute_control(self.state, setpoint, time)

        self.set_ctrl(control)
```

The method receives the loop iteration and the control timestep from the ActiveSimulator.

This method is fine, as long as the vehicle has only one controller, and the trajectory can be planned in advance. In practice, a vehicle can have multiple controllers and its trajectory can be planned dynamically based on other dynamic objects its environment. The next sections will describe the implementation of these two features.

# Multiple controllers

Before the start of the simulation, the developer can assign to a vehicle a list of controllers of different types. To switch among these controllers, the developer also has to write a function that determines which controller needs to be used at any given time. For example, in one of the experiments where the drone picks up and transports a payload using a hook, a different controller needs to be used after the payload has been picked up to stabilize the wobbles of the hanging payload. In this case, the developer writes a function that returns with the index of the first controller as long as the payload is on the ground; and returns with the index of the second controller once the payload has been hitched. This function also has to be assigned to the vehicle and will be called in every update call to determine the current controller.

Suppose that a ```geom_controller``` and ```lqr_controller``` are two drone controllers and there is a drone instance called ```drone```. Before picking up the payload, ```geom_controller``` has to be used and during transportation ```lqr_controller``` needs to be used. If the payload is being picked up at 6 seconds, the function that determines which controller to be used would be such:

```python
controllers = [geom_controller, lqr_controller]

drone.set_controllers(controllers)

def get_controller_index(state, setpoint, time, i):

    if time < 6.0:
        return 0
    else:
        return 1

drone.set_update_controller_type_method(get_controller_index)
```

The function can be more complex, and also take into account the state and the setpoint of the vehicle. This is just a simple example to demonstrate the concept of how to use multiple controllers.

The drone stores a reference to the function ```get_controller_index()``` in the ```Drone.update_controller_type_function``` variable. This function can be called in the update of the drone like this:

```python
    def update(self, i, control_step):

        setpoint = self.trajectory.evaluate(self.state, i, control_step)

        controller_index = self.update_controller_type_function(self.state, setpoint, time, i)
        self.controller = self.controllers[controller_index]

        time = i * control_step
        control = self.controller.compute_control(self.state, setpoint, time)

        self.set_ctrl(control)
```

Now, the update method of the vehicle is extended so that it can handle multiple controllers.

# Dynamic Trajectory

In real life, the trajectories are calculated on a separate computer and are sent to the vehicles from the Skybrush server. To copy this behavior, the simulation has to be able to connect to the server to receive trajectories for certain vehicles. The communication must happen on a different thread from the simulation so that they would not block each other.

The architecture is the following: a class is needed for the vehicles' trajectory that stores, decodes and evaluates the current trajectory data (which will later be called ```RemoteTrajectory```); and a class is needed that starts a separate thread, handles the communication with the server, and updates the data in the individual vehicles' trajectory object (which will later be called ```TrajectoryDistributor```).

The steps of a simulation with dynamic trajectories:

```
1. Generate the XML file with the required vehicles.
2. Initialize the simulator with the generated model.
3. Grab the vehicles from the simulator and assign them
   a RemoteTrajectory object and a controller.
4. Create a TrajectoryDistributor instance with the list
   of vehicles acquired from the simulator,
   use it to connect to the server and start the background thread
   if the connection was successful. Meanwhile, the server should already be running.
5. Carry out the simulation by updating the simulator repeatedly in an infinite loop.
```


# [Tutorial] How to receive trajectory from server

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
2. create a simulator instance with the scenario
3. create controllers for the vehicles
4. create a RemoteTrajectory object for each required vehicle
5. initialize the TrajectoryDistributor object with the list of vehicles acquired from the simulator object
6. run the simulator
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

# -------------------------------- 1. ---------------------------------
scene = SceneXmlGenerator(xmlBaseFileName)

drone0_name = scene.add_drone("0 0 0", "1 0 0 0", RED, DRONE_TYPES.CRAZYFLIE)
scene.save_xml(os.path.join(xml_path, save_filename))

# -------------------------------- 2. ---------------------------------
virt_parsers = [parseMovingObjects]
mocap_parsers = [parseMocapObjects]

control_step, graphics_step = 0.01, 0.02
xml_filename = os.path.join(xml_path, save_filename)

simulator = ActiveSimulator(xml_filename, None, control_step, graphics_step, virt_parsers, mocap_parsers, connect_to_optitrack=False)

drone0 = simulator.get_MovingObject_by_name_in_xml(drone0_name)

# -------------------------------- 3-4. ---------------------------------
trajectory0 = RemoteDroneTrajectory(can_execute=False, init_pos="0 0 0")
controller0 = GeomControl(drone0.mass, drone0.inertia, simulator.gravity)

drone0.set_trajectory(trajectory0)
drone0.set_controllers([controller0])

# -------------------------------- 5. ---------------------------------
td = TrajectoryDistributor(simulator.get_all_MovingObjects(), os.path.join(abs_path, ".."), True)
if td.connect("192.168.2.77", 6002):
    td.start_background_thread()


# -------------------------------- 6. ---------------------------------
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

# -------------------------------- 1. ---------------------------------
scene = SceneXmlGenerator(xmlBaseFileName)

drone0_name = scene.add_drone("0 0 0", "1 0 0 0", BLUE, DRONE_TYPES.CRAZYFLIE)
scene.save_xml(os.path.join(xml_path, save_filename))
scene.save_xml(os.path.join(xml_path, save_filename))

virt_parsers = [parseMovingObjects]
mocap_parsers = None

control_step, graphics_step = 0.01, 0.02
xml_filename = os.path.join(xml_path, save_filename)

# -------------------------------- 2. ---------------------------------
simulator = ActiveSimulator(xml_filename, None, control_step, graphics_step, virt_parsers, mocap_parsers,
                            connect_to_optitrack=False)

drone0 = simulator.get_MovingObject_by_name_in_xml(drone0_name)


# -------------------------------- 3-4. ---------------------------------
trajectory0 = RemoteDroneTrajectory(can_execute=False, init_pos="0 0 0")
controller0 = GeomControl(drone0.mass, drone0.inertia, simulator.gravity)

drone0.set_trajectory(trajectory0)
drone0.set_controllers([controller0])


# -------------------------------- 5. ---------------------------------
td = TrajectoryDistributor(simulator.get_all_MovingObjects(), os.path.join(abs_path, ".."), False)
if td.connect("192.168.2.77", 7002):
    td.start_background_thread()

# -------------------------------- 6. ---------------------------------
while not simulator.glfw_window_should_close():

    simulator.update()
    
simulator.close()
```
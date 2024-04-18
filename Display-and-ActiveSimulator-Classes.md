In the first part of this page, the concept of the simulator is discussed ([Display and ActiveSimulator classes](#display-and-activesimulator-classes)), then the usage of the concrete ActiveSimulator class is demonstrated through examples in the second part ([ActiveSimulator Tutorial](#activesimulator-tutorial)).



# Display and ActiveSimulator classes

Tasks of the simulator:

* Manage the MuJoCo and GLFW libraries
* Ability to handle simulated objects (MovingObject) and motion capture objects (MocapObject)
* Ability to connect to the Optitrack motion capture system and display the digital twin model of a given scenario in real time
* Ability to record video of simulations
* Ability to carry out a simulation without graphics, so that it can run as fast as possible
* Ability to pause the simulation


The *Display* class is the base class for *ActiveSimulator*.

*Display* is responsible for
* managing the window
* setting up the cameras
* loading the MJCF model
* handling callbacks
* implementing the render method
* implementing methods for video capture
* connecting to Optitrack
* implementing methods for acquiring MovingObject and MocapObject instances using the received parser functions

*ActiveSimulator* is responsible for
* parsing the MJCF model for MovingObject and MocapObject instances
* stepping the physics engine
* updating MovingObject and MocapObject instances at every control timestep
* rendering the graphics
* calculating actual control- and graphics frequency
* synchronizing the simulation to the wall clock
* implementing simulation without graphics
* managing the video capture
* pausing and unpausing the simulation


# Managing the MuJoCo and GLFW libraries

When a simulator instance is created, it initializes a **GLFW** window with the specified size and sets up the keyboard- and mouse callbacks. The simulation will be displayed in this window. The mouse events are used to navigate in the scenario. Some keyboard events can be accessed from outside the simulator to provide the ability to control a vehicle by keyboard for example. Other events are used by the simulator to provide the user with abilities such as navigation within the scene, setting the name of mocap objects to their corresponding name in Motive, pausing and unpausing the simulation.

The **MuJoCo** library is basically initialized by loading the specified MJCF model; creating it's corresponding *MjData* object; acquiring parameters of the simulation (like gravity value, and simulation timestep); creating an *MjvScene*-, an *MjrContext*- and an *MjvOption* object; creating a viewport for the window; and initializing two *MjvCamera* objects (one as a main camera, and one as an on-board camera for the vehicles).

Once everything has been initialized, the physics engine can be stepped by the ActiveSimulator class by calling one of its *update* methods. In the *update* method, the cameras, the mocap- and simulated vehicles and the physics get updated in the correct order.

## The MuJoCo data structures

The MjModel is the data structure holding the MuJoCo model while the MjData holds the current state of the simulation. They are both big C structs that contain arrays for the information stored in them. In the python API these arrays are 1D numpy arrays with the data placed in them sequentially. For example, if there is one free joint and one hinge joint in the entire model and the free joint is included first, the data.qpos array will look like below

$$\left[p_{fx}, p_{fy}, p_{fz}, q_{fw}, q_{fx}, q_{fy}, q_{fz}, \theta_h\right]$$

where $p_{fx},$ $p_{fy}$ and $p_{fz}$ are the position of the free joint, $q_{fw}$, $q_{fx}$, $q_{fy}$ and $q_{fz}$ are the quaternion of the free joint, and $\theta_h$ is the angle of the hinge joint.

If the hinge joint were added to the model first, the array would look like this:

$$\left[\theta_h, p_{fx}, p_{fy}, p_{fz}, q_{fw}, q_{fx}, q_{fy}, q_{fz}\right]$$

The same pattern can be observed in the case of data.sensor and data.ctrl arrays.
If there are many objects with many joints, sensors and actuators in the model, the data of the objects is put in the 1D arrays sequentially, in the same order as the objects appear in the XML file. This can get confusing very quickly when trying to simulate a complex model.

Fortunately, the Python API provides the capability to search in the arrays by name. If there is a free joint called "joint_sixdof" in the model, the following line of code returns to position of this joint only:

```python
joint_sixdof_qpos = data.joint("joint_sixdof").qpos
```

Here, *joint_sixdof_qpos* will be a numpy array of 7 elements: 3 for the position and 4 for the quaternion.

# Handling simulated objects (MovingObject) and mocap objects (MocapObject)

When the MJCF model is loaded, the simulator parses it with the parser functions received in the constructor. The purpose of this is to create a corresponding Python object to every object of interest in the MJCF model. At the end of the parsing process, the simulator will have a list of *MovingObject*'s and a list of *MocapObject*'s. The simulator then goes through the list of *MovingObject*'s at every update call, and calls *update* on each *MovingObject*. This is when new control can be calculated for the given vehicle. At every update call, the simulator also updates any *MocapObject* instances in its list that received new position from the motion capture system.

When implementing a Python class for an object, a few things need to be kept in mind:

* The resulting class should be a subclass of *MovingObject*, or at least be modeled after the *MovingObject* class.
* The evaluation of its trajectory and control needs to be implemented in its update method. It is recommended to create separate classes for the trajectory and the controller, and assign an instance of them to the instance of the given object.
* The sensors, actuators and any other useful property of the object should be referenced in the constructor of the corresponding python class, to enable use of them later

# Connecting to the motion capture system

Most motion capture systems are able to stream positions at a high frequency. The Optitrack system can stream at 120Hz. To connect to the system, the *motioncapture* Python package is used. The package provides a class called *MotionCaptureOptitrack* that can connect to the Motive stream and request position data of the tracked objects. If the stream is not available, unfortunately, the simulator freezes and needs to be restarted. Otherwise, since the data is streamed at 120Hz and most simulations are run at 100Hz control frequency, updating the mocap objects during simulation does not cause any jams.

The simulator can connect to the stream at initialization, or at any later time if the user presses 'c' on the keyboard. Connection can also be established in a script by calling the *connect_to_Optitrack()* method on the simulator.

## Simulation without graphics

There are three kinds of time steps used for simulation:
* **timestep**: The integrator timestep. This can be set in the XML file like so: ```<option timestep="0.001"/>```. It's called *sim_step* in the simulator class.
* **control step**: How frequently new control is computed for the vehicles. This can be set in the constructor of the simulator. It should be an integer multiple of timestep. If timestep is 0.001 and control step is 0.01, the physics is stepped 10 times between control calculations, so the vehicles go for 10 timesteps with the same control.
* **graphics step**: How frequently the scene is rendered. This should be an integer multiple of control step. MuJoCo limits the render frequency to 60 Hz, so graphics step should be greater than $\frac{1}{60}$.

Most of the time, the simulation is slowed down on purpose to provide real time graphics. So whenever simulation time is faster than real time, the simulation is delayed by the difference of the two. Syncing to wall clock is carried out at every control step. For example, if timestep is 0.001s and control step is 0.01s, and it takes 0.0033s to step the simulation 10 times and calculate new control, then the simulation is delayed for 0.0067s before any other operation. This is done so that the scene can be rendered as if it happened in real time and the simulation does not run ahead.

It can be useful to run the simulation as fast as possible to collect lots of data. In this case, the simulator can be run without graphics. This has to be specified in the constructor of the simulator, so it would not create a window. The simulation is simplified by a lot, because there is no need to handle any mocap objects, calculate frequencies, render the scene, record video, etc.

Data can be collected in the infinite loop of the simulation, by calling the appropriate methods on the vehicle instances.

# Pausing the simulation

Sometimes, it can be useful to pause the simulation in such a way, that the scene does not freeze, so the user can move around with the cameras to visually check the state of the simulation. For this, the scene has to be rendered the same way, but the new state does not have to be calculated, i.e. the *mujoco.mj_step()* function does not have to be called. This way, the scene keeps being rendered with the same simulation state, while the cameras can still be moved. The problem with pausing the infinite loop is that the entire window freezes and becomes unresponsive.


# ActiveSimulator Tutorial

The ActiveSimulator class implements the following functionalities:
* mirror real life objects based on motion capture system
* simulate virtual, controlled, moving objects such as quadcopters and cars
* automatic video recording based on predefined time intervals
* simulation of a scenario without graphics

This class is in the classes package which corresponds to the classes directory in this repository.
ActiveSimulator is a child class of Display which is also in the classes package. The main goal of this class is to enable us to simulate vehicles with the same controllers and trajectories as in real life.

## Usage with a simple scene without much simulation
First let's create an XML file that can be loaded using this class. The XML file will be the first example from [[MuJoCo XML Basics|Generating MuJoCo XML models#MuJoCo XML basics]] which contains two boxes:
```xml
<mujoco model="Example">

  <compiler angle="radian"/>
  <visual>
    <quality shadowsize="4096"/>
  </visual>

  <asset>
    <texture type="skybox" builtin="gradient" rgb1=".3 .5 .7" rgb2="0 0 0" width="512" height="512"/>
    <texture name="grid" type="2d" builtin="checker" width="512" height="512" rgb1=".1 .1 .1" rgb2=".2 .2 .2"/>
    <material name="grid" texture="grid" texrepeat="1 1" texuniform="true" reflectance=".05"/>
  </asset>

  <worldbody>
    <geom size="20 20 .05" type="plane" material="grid" condim="3"/>

    <light dir="0 -0.3 -1" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="1 1 15" cutoff="70"/>
    <light dir="-.2 1 -.4" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="2 -5 6" cutoff="70"/>
    
    <geom name="redBox" type="box" size="0.5 0.5 0.5" pos="1 1 1" rgba="0.9 0.1 0.1 1.0" euler="0.78 0 0.78" />l
    <geom name="blueBox" type="box" size="0.5 0.3 0.5" pos="1 -1.5 1" rgba="0.1 0.1 0.9 1.0" />

  </worldbody>

</mujoco>
```

Let's save this XML snippet as "boxes.xml", and write a python script that initializes an ActiveSimulator object and calls its update() method repeatedly until the user closes the window:

```python
from aiml_virtual.simulator import ActiveSimulator

simulator = ActiveSimulator("boxes.xml", None, 0.01, 0.02, None, None, False)

while not simulator.glfw_window_should_close():
    simulator.update()

simulator.close()
```

The first input of the constructor is the path to the XML file (if you receive a file not found error, make sure to check where the script is being run). The second input is predefined video recording intervals (None in this case). Th third is the control timestep of simulation whish does not matter in this case because there are no controlled objects. The fourth input is the time between two rendered graphics frames, so in this case, the scene is displayed at 1 / 0.02s = 50Hz. The fifth and sixth inputs are each a parser function which the class uses to parse moving objects and mocap objects from the model defined in the XML file. If only displaying the scene is necessary, input None's for the parser functions. The last input is a boolean that specifies whether the ActiveSimulator should connect to the Optitrack motion capture system from the start.

When the script is run, a window displaying the scene appears in which the user can navigate using the mouse buttons and wheel:

![tut00](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/a654373a-9fe4-49d3-bc61-93cc7c3bc350)

## Usage with a scene that contains mocap objects
#### Parsing mocap objects in the MJCF model
The following XML contains a mocap bumblebee: its top-level body has mocap="true". In this XML snippet the base XML file is included (xml_models/scene.xml), that defines the necessary meshes and the 3D model of the AIMotionLab as described in [[MuJoCo XML Basics|Generating MuJoCo XML models#MuJoCo XML basics]].

```xml
<mujoco>
    <include file="scene_base.xml" />
    <worldbody>
        <body name="DroneMocap_bumblebee_0" pos="0 0 1" quat="1 0 0 0" mocap="true">
            <geom name="DroneMocap_bumblebee_0_body" pos="0.0132 0 0" type="mesh"
                quat="-0.7071067811865475 -0.0 0.0 0.7071067811865476" mesh="bumblebee_body"
                rgba="0.2 0.2 0.85 1.0" />
            <geom type="box" size="0.0475 0.025 0.025" pos="0.01 0 -0.02" rgba="0.2 0.2 0.85 1.0" />
            <body name="DroneMocap_bumblebee_0_prop1">
                <joint name="DroneMocap_bumblebee_0_prop1" axis="0 0 1" pos="-0.074 0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop1" type="mesh" mesh="bumblebee_ccw_prop"
                    pos="-0.074 0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="DroneMocap_bumblebee_0_prop2">
                <joint name="DroneMocap_bumblebee_0_prop2" axis="0 0 1" pos="0.091 -0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop2" type="mesh" mesh="bumblebee_ccw_prop"
                    pos="0.091 -0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="DroneMocap_bumblebee_0_prop3">
                <joint name="DroneMocap_bumblebee_0_prop3" axis="0 0 1" pos="0.091 0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop3" type="mesh" mesh="bumblebee_cw_prop"
                    pos="0.091 0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="DroneMocap_bumblebee_0_prop4">
                <joint name="DroneMocap_bumblebee_0_prop4" axis="0 0 1" pos="-0.074 -0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop4" type="mesh" mesh="bumblebee_cw_prop"
                    pos="-0.074 -0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
        </body>
    </worldbody>
    <contact />
    <actuator />
    <sensor />
</mujoco>
```

Save this XML snippet as "mocap_bumblebee.xml" in the directory where scene.xml is (xml_models/).

To load it with the ActiveSimulator class, use the following script:

```python
from aiml_virtual.simulator import ActiveSimulator
from aiml_virtual.object import parseMocapObjects

mocap_parsers = [parseMocapObjects]

simulator = ActiveSimulator("xml_models/mocap_bumblebee.xml", None, 0.01, 0.02, None, mocap_parsers, False)

while not simulator.glfw_window_should_close():
    simulator.update()

simulator.close()
```

This time, the mocap object parser function needs to be imported so that it can be passed to the ActiveSimulator instance. This way, the class will be able to parse all the mocap objects from the model. This would not be needed, if the scene only has to be displayed, but if the drone's position has to be updated, the ActiveSimulator class needs to know what objects there are in the model.

The function looks for bodies in the MJCF model that follow a naming convention (see [Naming Convention](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/wiki/Naming-Convention)). In this case, the name of the top level body of the drone is DroneMocap_bumblebee_0. When the parser function finds a mocap drone, it creates the corresponding instance. The constructor of the class then searches for the joints in the MJCF model and saves a reference of them as a member variable. It also saves the mocapID of the object:

```python
class DroneMocap(MocapObject):
    def __init__(self, model: mujoco.MjModel, data: mujoco.MjData, drone_mocapid, name_in_xml, name_in_motive):

        super().__init__(name_in_xml, name_in_motive)
        self.data = data
        self.name_in_xml = name_in_xml
        self.name_in_motive = name_in_motive
        self.mocapid = drone_mocapid
        #print(name_in_xml)

        self.prop1_jnt = data.joint(name_in_xml + "_prop1")
        self.prop2_jnt = data.joint(name_in_xml + "_prop2")
        self.prop3_jnt = data.joint(name_in_xml + "_prop3")
        self.prop4_jnt = data.joint(name_in_xml + "_prop4")

        self.set_propeller_speed(21.6)
```

The mocap bumblebee in the scene:

![image](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/dd6098ae-22c9-401e-8f27-3908e5ae98f3)

To mirror the motion of a real world drone, the ActiveSimulator should connect to the motioncapture system. This can be done by setting the last input of the constructor to True, or by calling the method connect_to_Optitrack(), or by pressing 'c' on the keyboard, when the class is already running. As of now, only Optitrack is supported and only if the python version < 3.10 (handicap of motioncapture library).

To make the ActiveSimulator class update the position and orientation of the mocap objects, the objects' name must match those in the Motive stream (Motive is the software that handles the Optitrack motion capture system). To see and set the names of the objects, press 'n' when the class is already running. This produces a pop-up window:

![tut08](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/5b8d3c14-f054-4f85-bed7-32f1c009106f)

This window displays the complete list of parsed mocap objects. On the left, their name in XML is displayed while on the right their name in Motive can be seen or set. To have the objects position and orientation updated, make sure that their name match the corresponding name ticked in Motive.

## Usage of the class with SceneXmlGenerator

The XML file does not have to be created by hand, in fact, the previous example was generated programmatically. There is a utility class called SceneXmlGenerator in the util package (util directory in this repository) which supports the generation of all the currently used vehicles, obstacles and buildings. Its tutorial can be accessed [[here|Generating MuJoCo XML models#SceneXmlGenerator Tutorial]].

A scene can be built and displayed the following way:

```python
from aiml_virtual.simulator import ActiveSimulator
from aiml_virtual.xml_generator import SceneXmlGenerator
from aiml_virtual.object import parseMocapObjects
from aiml_virtual.object.drone import DRONE_TYPES
import os

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_filename = "scene_base.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_filename)
scene_generator.add_drone("0 0 1", "1 0 0 0", "0 1 0 1", DRONE_TYPES.BUMBLEBEE)
scene_generator.add_car("0 0 0", "1 0 0 0", "1 0 0 1", False)
scene_generator.add_hospital("0 1 0", "1 0 0 0")
scene_generator.save_xml(os.path.join(xml_path,save_filename))

mocap_parsers = [parseMocapObjects]
simulator = ActiveSimulator(os.path.join(xml_path, save_filename), None, 0.01, 0.02, None, mocap_parsers, False)

while not simulator.glfw_window_should_close():
    simulator.update()

simulator.close()
```

The model lookes like this:

![tut04](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/60583dc5-b7c6-448d-8f3e-4f6736672dba)

There is a green mocap Bumblebee, a red mocap Fleet1Tenth and a hospital in it. The Bumblebee's position is (0, 0, 1); its orientation is given by the (1, 0, 0, 0) quaternion; its color is specified by the third input: (0, 1, 0, 1) which is an RGBA vector (green); the fourth input determines that it's not a simulated object but a mocap one; and the fifth input specifies the drone's type. The Fleet1Tenth's position is (0, 0, 0); its orientation is also (1, 0, 0, 0); its color is (1, 0, 0, 1) (red in RGBA); and the fourth input specifies that it is not a simulated object, but a mocap one.

Notice that the list of mocap parsers now contains CarMocap.parse as well. Therefore, the ActiveSimulator class is able to parse all the mocap car objects. If 'n' is pressed on the keyboard, the pop-up window now also contains the mocap Fleet1Tenth (realfleet1tenth_0):

![tut09](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/5fcbc088-c784-459b-8d81-ed9141dd951e)



## Usage with controlled vehicles

```
- create a scene with the necessary objects

- initialize ActiveSimulator with the scene and the parser methods

- grab the objects that need control and/or trajectory from the simulator by their name in XML

- create controller and/or trajectory for the objects that need them

- assign the controllers and trajectories to the corresponding objects

- run the simulator
```

First, lets create a scene that contains a Fleet1Tenth using the [[SceneXmlGenerator|Generating MuJoCo XML models#SceneXmlGenerator Tutorial]] class. The following code assumes that it is saved in the scripts directory of this repository.

```python
import os
from aiml_virtual.xml_generator import SceneXmlGenerator
from aiml_virtual.util import carHeading2quaternion

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_file_name = "scene_base.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_file_name)

car0_name = scene_generator.add_car(pos="0 0 0.052", quat=carHeading2quaternion(0.64424), color="0.85 0.2 0.2 1.0", is_virtual=True, has_rod=False)

scene_generator.save_xml(os.path.join(xml_path, save_filename))
```

Now that the scene is saved, lets load it with the ActiveSimulator.

```python
from aiml_virtual.simulator import ActiveSimulator
from aiml_virtual.object import parseMovingObjects

virt_parsers = [parseMovingObjects]
control_step, graphics_step = 0.025, 0.025
xml_filename = os.path.join(xml_path, save_filename)

simulator = ActiveSimulator(xml_filename, None, control_step, graphics_step, virt_parsers, mocap_parsers=None, connect_to_optitrack=False)
```

Get the objects that need control and trajectory from the simulator.

```python
car0 = simulator.get_MovingObject_by_name_in_xml(car0_name)
```

Here, car0 is an instance of the Car class that's been parsed by the simulator using the parseMovingObjects function. Let's create a controller and a trajectory for it and assign them to it. It's important to note, that controllers and trajectories are not necessary parts of the simulation process, the user can write anything in the object's update() method.

```python
from aiml_virtual.trajectory import CarTrajectory
from aiml_virtual.controller import CarLPVController
import numpy as np

car0_trajectory = CarTrajectory()

path_points = np.array(
    [
        [0, 0],
        [1, 1],
        [2, 2],
        [3, 2],
        [4, 1],
        [4.5, 0],
        [4, -1],
        [3, -2],
        [2, -2],
        [1, -1],
        [0, 0],
        [-1, 1],
        [-2, 2],
        [-3, 2],
        [-4, 1],
        [-4.5, 0],
        [-4, -2.1],
        [-3, -2.3],
        [-2, -2],
        [-1, -1],
        [0, 0],
    ]
)

car0_trajectory.build_from_points_const_speed(path_points=path_points, path_smoothing=0.01, path_degree=4, const_speed=2.2)
car0_trajectory.plot_trajectory()

car0_controller = CarLPVController(car0.mass, car0.inertia)

car0.set_trajectory(car0_trajectory)
car0.set_controllers([car0_controller])
```

And finally, let's run the simulator.

```python
while not simulator.glfw_window_should_close():
    simulator.update()

simulator.close()
```

If simulation data of the car is needed, the following can be done.

```python
x=[]
y=[]
while not simulator.glfw_window_should_close():
    simulator.update()
    st = car0.get_state()
    x.append(st["pos_x"])
    y.append(st["pos_y"])

simulator.close()

# do something with x and y
```
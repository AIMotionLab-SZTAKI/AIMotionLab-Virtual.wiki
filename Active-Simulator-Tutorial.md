# ActiveSimulator

The ActiveSimulator class implements the following functionalities:
* mirror real life objects based on motion capture system
* simulate virtual, controlled, moving objects such as quadcopters and cars
* automatic video recording based on predefined time intervals
* simulation of a scenario without graphics

This class is in the classes package which corresponds to the classes directory in this repository.
ActiveSimulator is a child class of Display which is also in the classes package. The main goal of this class is to enable us to simulate vehicles with the same controllers and trajectories as in real life.

## Usage with a simple scene without much simulation
First let's create an XML file that can be loaded using this class. The XML file will be the first example from [[Modeling In MuJoCo|Modeling In MuJoCo]] which contains two boxes:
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
The following XML contains a mocap bumblebee: its top-level body has mocap="true". In this XML snippet the base XML file is included (xml_models/scene.xml), that defines the necessary meshes and the 3D model of the AIMotionLab as described in [[Modeling In MuJoCo|Modeling In MuJoCo]].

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

The XML file does not have to be created by hand, in fact, the previous example was generated programmatically. There is a utility class called SceneXmlGenerator in the util package (util directory in this repository) which supports the generation of all the currently used vehicles, obstacles and buildings. Its tutorial can be accessed [[here|Scene Xml Generator Tutorial]].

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

First, lets create a scene that contains a Fleet1Tenth using the [[SceneXmlGenerator|Scene Xml Generator Tutorial]] class. The following code assumes that it is saved in the scripts directory of this repository.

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
# Example controlled object

As an example, let's create a new type of controlled object from scratch that fits in the Mujoco-Simulator framework.

The steps are the following:

```
- naming convention for main body and free joint: ClassName_index

- create an XML model following the naming convention

- create the corresponding python class for the object

- test with the ActiveSimulator class
```

The example object will have two wheels and a crossbar. Let's call the object bicycle. Each wheel will have a hinge type joint so that they can roll; and the bicycle will also have an actuator on the rear wheel, and a velocimeter sensor.

### Naming convention

This is the way the global parsing function creates Python instances for every object in the model. When a new class is created, it is very important **to go to file classes/object_parser.py and import the new class at the top of the file**!

* top-level body name: ```Bicycle_n```
* free joint name: ```Bicycle_n```
* actuator name: ```Bicycle_n_actr```
* velocimeter sensor name: ```Bicycle_n_velocimeter```

These will be important when the corresponding Python class is referencing the joints, actuators and sensors.

### XML model
Next, let's build it in an XML file. The object's top-level body will contain an inertia definition, a free joint, a site for attaching the sensors, a geom for the crossbar, and two more bodies for the wheels. The wheel bodies each will contain a hinge type joint and a cylinder type geom.

```xml
<mujoco>
    <include file="scene.xml" />

    <worldbody>

        <body name="Bicycle_0" pos="0 0 0.06">

            <inertial pos="0 0 0" diaginertia=".01 .01 .01" mass="1.0" />
            <joint type="free" name="Bicycle_0" />
            <site name="Bicycle_0_cog" pos="0 0 0" />

            <geom name="Bicycle_0_crossbar" type="box" size="0.06 0.015 0.02" pos="0. 0. 0."
                rgba="0.2 0.2 0.8 1.0" />

            <body name="Bicycle_0_wheelf">
                <joint name="Bicycle_0_wheelf" type="hinge" pos="0.1 0 0"
                    axis="0 1 0" frictionloss="0.001" damping="0.00001" armature="0.01" />

                <geom name="Bicycle_0_wheelf" type="cylinder" size="0.04 0.015" pos="0.1 0 0"
                    euler="1.571 0 0" material="material_check" />
            </body>

            <body name="Bicycle_0_wheelr">
                <joint name="Bicycle_0_wheelr" type="hinge" pos="-0.1 0 0"
                    axis="0 1 0" frictionloss="0.001" damping="0.00001" armature="0.01" />

                <geom name="Bicycle_0_wheelr" type="cylinder" size="0.04 0.015" pos="-0.1 0 0"
                    euler="1.571 0 0" material="material_check" />
            </body>
        </body>

    </worldbody>

    <actuator>
        <motor name="Bicycle_0_actr" joint="Bicycle_0_wheelr" />
    </actuator>

    <sensor>
        <velocimeter site="Bicycle_0_cog" name="Bicycle_0_velocimeter" />
    </sensor>

</mujoco>
```

The model looks like this:

![tut07](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/8d40745b-3322-4d7b-9cd5-546425d909c9)

### Corresponding Python class

Let's write a class that digs out the actuator and the sensor from the model in its constructor.

```python
import mujoco
from classes.moving_object import MovingObject

class Bicycle(MovingObject):

    def __init__(self, model: mujoco.MjModel, data: mujoco.MjData, name_in_xml):
        
        super().__init__(model, name_in_xml)

        self.actr = data.actuator(name_in_xml + "_actr")
        self.ctrl = self.actr.ctrl
        self.sensor_velocimeter = data.sensor(name_in_xml + "_velocimeter").data
    
    def update(self, i, control_step):
        
        if self.controllers is not None:
            ctrl = self.controllers[0].compute_control(i)

            self.ctrl[0] = ctrl
```

Bicycle is a subclass of MovingObject.

The constructor receives the entire mjModel and mjData of the model when the parser method calls it. It looks for and saves a reference of its actuator and sensor in the model so that when its update method is called, it can compute its new control based on the sensor data. Instances of subclasses of MovingObject should not be created by the user, they should be created by the parser method (classes.object_parser.parseMovingObjects) that is called by the ActiveSimulator instance.

The update method serves as a simple example to show that the developer can write whatever they want in it. This is the method that the ActiveSimulator calls at every control timestep. The MovingObject base class contains the declaration of self.controllers. It'll be clear later in this tutorial why it calls the first element of the self.controllers list.

### A dummy bicycle controller

Let's create a dummy controller to show how the components fit together.

```python
from classes.controller_base import ControllerBase

class BicycleController(ControllerBase):

    def __init__(self):
        pass
    
    def compute_control(self, i):
        
        return 0.1
```

The compute_control method always returns 0.1 which will be the control input of the rear wheel actuator which is a *motor* type actuator whose control input is a torque value.

### Test the model with the ActiveSimulator class

The following script assumes that the XML snippet was saved in this repository as bicycle.xml and the Bicycle and BicycleController classes were saved as bicycle.py.

```python
import os
from classes.active_simulation import ActiveSimulator
from classes.bicycle import BicycleController
from classes.object_parser import parseMovingObjects

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")

xml_filename = "bicycle.xml"

virt_parsers = [parseMovingObjects]

simulator = ActiveSimulator(os.path.join(xml_path, xml_filename), None, 0.01, 0.02, virt_parsers, None, False)

bicycle0 = simulator.get_MovingObject_by_name_in_xml("virtbicycle_0")

bicycle0_controller = BicycleController()

bicycle0.set_controllers([bicycle0_controller])

i = 0
while not simulator.glfw_window_should_close():
    simulator.update(i)
    i += 1

simulator.close()
```

The script creates a one-element list out of the parseMovingObject function and initializes the simulator with the XML file name and the parser. Then it grabs the Bicycle instance that the parser method created, initializes and assignes the controller to it, and starts the simulation. A MovingObject can have multiple controllers and can decide for itself when to use which. In this case, the bicycle only has one controller which is what its update method assumed earlier.

As expected, because of the constant torque control input, the bicycle starts accelerating:

![tut08](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/c93508ec-4ee2-436d-be32-3a768448e51c)

## Generate the XML code by Python code

If the XML needs to be generated automatically, the [[SceneXmlGenerator|Scene Xml Generator Tutorial]] class can be used. For every new object, the class can be extended with a method that generates the new object type.

The constructor of the class initializes the xml.etree.ElementTree module that will generate the XML. Let's also add a counter variable to the constructor to keep record of how many bicycles have been added to the model:

```python
    def __init__(self, base_scene_filename):

        self.root = ET.Element("mujoco")
        ET.SubElement(self.root, "include", file=base_scene_filename)
        self.worldbody = ET.SubElement(self.root, "worldbody")
        self.contact = ET.SubElement(self.root, "contact")
        self.actuator = ET.SubElement(self.root, "actuator")
        self.sensor = ET.SubElement(self.root, "sensor")

        self._bicycle_cntr = 0
```

Next, let's create the method that adds the necessary XML elements to the tree:

```python
    def add_bicycle(self, pos, quat, color):

        name = "Bicycle_" + str(self._bicycle_counter)
        self._bicycle_counter += 1

        site_name = name + "_cog"

        bicycle = ET.SubElement(self.worldbody, "body", name=name, pos=pos, quat=quat)

        ET.SubElement(bicycle, "inertial", pos="0 0 0", diaginertia=".01 .01 .01", mass="1.0")
        ET.SubElement(bicycle, "joint", name = name, type="free")
        ET.SubElement(bicycle, "site", name=site_name, pos="0 0 0")

        ET.SubElement(bicycle, "geom", name=name + "_crossbar", type="box", size=".06 .015 .02", pos="0 0 0", rgba=color)

        front_wheel_name = name + "_wheelf"
        wheelf = ET.SubElement(bicycle, "body", name=front_wheel_name)

        ET.SubElement(wheelf, "joint", name=front_wheel_name, type="hinge", pos="0.1 0 0",
                      axis="0 1 0", frictionloss="0.001", damping="0.00001", armature="0.01")
        ET.SubElement(wheelf, "geom", name=front_wheel_name, type="cylinder", size="0.04 0.015",
                      pos="0.1 0 0", euler="1.571 0 0", material="material_check")

        rear_wheel_name = name + "_wheelr"
        wheelr = ET.SubElement(bicycle, "body", name=rear_wheel_name)

        ET.SubElement(wheelr, "joint", name=rear_wheel_name, type="hinge", pos="-0.1 0 0",
                      axis="0 1 0", frictionloss="0.001", damping="0.00001", armature="0.01")
        ET.SubElement(wheelr, "geom", name=rear_wheel_name, type="cylinder", size="0.04 0.015",
                      pos="-0.1 0 0", euler="1.571 0 0", material="material_check")
        
        ET.SubElement(self.actuator, "motor", name=name + "_actr", joint=rear_wheel_name)
        ET.SubElement(self.sensor, "velocimeter", site=site_name, name=name + "_velocimeter")
```

This is how to use it in a script:

```python
from classes.active_simulation import ActiveSimulator
from util.xml_generator import SceneXmlGenerator
from classes.object_parser import parseMocapObjects, parseMovingObjects
import os

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_filename = "scene.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_filename)
scene_generator.add_bicycle("0 0 0", ".7 0 0 .7", "0.1 0.7 0.7 1.0")
scene_generator.save_xml(os.path.join(xml_path,save_filename))

mocap_parsers = [parseMocapObjects]
virtual_parsers = [parseMovingObjects]
simulator = ActiveSimulator(os.path.join(xml_path, save_filename), None, 0.01, 0.02, 
                            virtual_parsers, mocap_parsers, False)

i = 0
while not simulator.glfw_window_should_close():
    simulator.update(i)
    i += 1

simulator.close()
```

This adds a bicycle to the model, that has a turquoise colored crossbar:

![turquoise_bicycle](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/84185733/54af7796-ee4a-418e-8692-197afdef355f)

And the generated XML is the following:

```xml
<mujoco>
    <include file="scene.xml" />
    <worldbody>
        <body name="Bicycle_0" pos="0 0 0" quat=".7 0 0 .7">
            <inertial pos="0 0 0" diaginertia=".01 .01 .01" mass="1.0" />
            <joint name="Bicycle_0" type="free" />
            <site name="Bicycle_0_cog" pos="0 0 0" />
            <geom name="Bicycle_0_crossbar" type="box" size=".06 .015 .02" pos="0 0 0"
                rgba="0.1 0.7 0.7 1.0" />
            <body name="Bicycle_0_wheelf">
                <joint name="Bicycle_0_wheelf" type="hinge" pos="0.1 0 0" axis="0 1 0"
                    frictionloss="0.001" damping="0.00001" armature="0.01" />
                <geom name="Bicycle_0_wheelf" type="cylinder" size="0.04 0.015" pos="0.1 0 0"
                    euler="1.571 0 0" material="material_check" />
            </body>
            <body name="Bicycle_0_wheelr">
                <joint name="Bicycle_0_wheelr" type="hinge" pos="-0.1 0 0" axis="0 1 0"
                    frictionloss="0.001" damping="0.00001" armature="0.01" />
                <geom name="Bicycle_0_wheelr" type="cylinder" size="0.04 0.015" pos="-0.1 0 0"
                    euler="1.571 0 0" material="material_check" />
            </body>
        </body>
    </worldbody>
    <contact />
    <actuator>
        <motor name="Bicycle_0_actr" joint="Bicycle_0_wheelr" />
    </actuator>
    <sensor>
        <velocimeter site="Bicycle_0_cog" name="Bicycle_0_velocimeter" />
    </sensor>
</mujoco>
```


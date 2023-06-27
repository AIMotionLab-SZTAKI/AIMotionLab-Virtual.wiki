# Example controlled object

As an example, let's create a new type of controlled object from scratch that fits in the Mujoco-Simulator framework.

The steps are the following:

```
- come up with a naming convention for the parts of the object

- create an XML model following the naming convention

- create the corresponding python class for the object

- test with the ActiveSimulator class
```

The example object will have two wheels and a crossbar. Let's call the object bicycle. Each wheel will have a hinge type joint so that they can roll; and the bicycle will also have an actuator on the rear wheel, and a velocimeter sensor.

### Naming convention

* top-level body name: ```virtbicycle_n```
* free joint name: ```virtbicycle_n```
* actuator name: ```virtbicycle_n_actr```
* velocimeter sensor name: ```virtbicycle_n_velocimeter```

### XML model
Next, let's build it in an XML file. The object's top-level body will contain an inertia definition, a free joint, a site for attaching the sensors, a geom for the crossbar, and two more bodies for the wheels. The wheel bodies each will contain a hinge type joint and a cylinder type geom.

```xml
<mujoco>
    <include file="scene.xml" />

    <worldbody>

        <body name="virtbicycle_0" pos="0 0 0.06">

            <inertial pos="0 0 0" diaginertia=".01 .01 .01" mass="1.0" />
            <joint type="free" name="virtbicycle_0" />
            <site name="virtbicycle_0_cog" pos="0 0 0" />

            <geom name="virtbicycle_0_crossbar" type="box" size="0.06 0.02 0.02" pos="0. 0. 0."
                rgba="0.2 0.2 0.8 1.0" />

            <body name="virtbicycle_0_wheelf">
                <joint name="virtbicycle_0_wheelf" type="hinge" pos="0.1 0 0"
                    axis="0 1 0" frictionloss="0.001" damping="0.00001" armature="0.01" />

                <geom name="virtbicycle_0_wheelf" type="cylinder" size="0.04 0.015" pos="0.1 0 0"
                    euler="1.571 0 0" material="material_check" />
            </body>

            <body name="virtbicycle_0_wheelr">
                <joint name="virtbicycle_0_wheelr" type="hinge" pos="-0.1 0 0"
                    axis="0 1 0" frictionloss="0.001" damping="0.00001" armature="0.01" />

                <geom name="virtbicycle_0_wheelr" type="cylinder" size="0.04 0.015" pos="-0.1 0 0"
                    euler="1.571 0 0" material="material_check" />
            </body>
        </body>

    </worldbody>

    <actuator>
        <motor name="virtbicycle_0_actr" joint="virtbicycle_0_wheelr" />
    </actuator>

    <sensor>
        <velocimeter site="virtbicycle_0_cog" name="virtbicycle_0_velocimeter" />
    </sensor>

</mujoco>
```

The model looks like this:

![tut07](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/8d40745b-3322-4d7b-9cd5-546425d909c9)

### Corresponding Python class

Let's write a class that digs out the actuator and the sensor from the model in its constructor and has a parser method.

```python
import mujoco
from classes.moving_object import MovingObject
from util import mujoco_helper

class Bicycle(MovingObject):

    def __init__(self, model: mujoco.MjModel, data: mujoco.MjData, name_in_xml):
        
        super().__init__(model, name_in_xml)

        self.actr = data.actuator(name_in_xml + "_actr")
        self.ctrl = self.actr.ctrl
        self.sensor_velocimeter = data.sensor(name_in_xml + "_velocimeter").data
    
    def update(self, i, control_step):
        
        ctrl = self.controllers[0].compute_control(i)
        self.ctrl[0] = ctrl

        
    @staticmethod
    def parse(data: mujoco.MjData, model: mujoco.MjModel):

        bikes = []
        joint_names = mujoco_helper.get_joint_name_list(model)

        for name in joint_names:
            name_cut = name[: len(name) - 1]

            if name.startswith("virtbicycle") and not name_cut.endswith("wheel"):
                bike = Bicycle(model, data, name)
                bikes += [bike]
        
        return bikes
```

Bicycle is a subclass of MovingObject. The parser method receives the whole mjModel and mjData of the model described by the XML snippet above. Then, it goes through the joint names in the model to check if there are any that start with 'virtbicycle' and the name without the last character does not end with 'wheel'. If these two conditions are true, the parser method creates a new bicycle instance, and adds it to a list. After it's finished with the joint name list, it returns the list of bicycles. This parser method needs to be passed to the constructor of ActiveSimulator.

The constructor also receives the entire mjModel and mjData of the model. It looks for and saves a reference of its actuator and sensor in the model so that when its update method is called, it can compute its new control based on the sensor data.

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
from classes.bicycle import Bicycle
from classes.bicycle import BicycleController

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")

xml_filename = "bicycle.xml"

virt_parsers = [Bicycle.parse]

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

The script creates a one-element list out of the Bicycle.parse method and initializes the simulator with the XML file name and the parser. Then it grabs the Bicycle instance that the parser method created, initializes and assignes the controller to it, and starts the simulation. A MovingObject can have multiple controllers and can decide for itself when to use which. In this case, the bicycle only has one controller which is what its update method assumed earlier.

As expected, because of the constant torque control input, the bicycle starts accelerating:

![tut08](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/c93508ec-4ee2-436d-be32-3a768448e51c)

# PassiveDisplay
This class realizes two goals:
* display a scene defined in an XML file as an MJCF model
* connect to a motion capture system, and mirror real life objects in the virtual scene

PassiveDisplay is in the classes package (classes directory in this repository).

## Usage of the class

### Usage with a simple scene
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

Let's save this XML snippet as "boxes.xml", and write a python script that initializes a PassiveDisplay object and calls its run() method:

```python
from classes.passive_display import PassiveDisplay

display = PassiveDisplay("boxes.xml", 0.02, None, None, False)

display.run()
```

The first input of the constructor is the path to the XML file (in this example, it's in the same folder as the python script). The second input is the time between two rendered graphics frames, so in this case, the scene is displayed at 1 / 0.02s = 50Hz. The third and fourth inputs are each a list of parser methods which the class uses to parse moving objects from the model defined in the XML file. If only displaying the scene is necessary, input None's for the parser lists. The last input is a boolean that specifies whether the PassiveDisplay should connect to the Optitrack motion capture system from the start.

When the script is run, a window displaying the scene appears in which the user can navigate using the mouse buttons and wheel:

![tut00](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/a654373a-9fe4-49d3-bc61-93cc7c3bc350)

### Usage with a scene that contains mocap objects
#### Parsing mocap objects in the MJCF model
The following XML contains a mocap bumblebee: its top-level body has mocap="true". In this XML snippet the base XML file is included (xml_models/scene.xml), that defines the necessary meshes and the 3D model of the AIMotionLab as described in [[Modeling In MuJoCo|Modeling In MuJoCo]].

```xml
<mujoco>
    <include file="scene.xml" />
    <worldbody>
        <body name="realbumblebee_0" pos="0 0 1" quat="1 0 0 0" mocap="true">
            <geom name="realbumblebee_0_body" pos="0.0132 0 0" type="mesh"
                quat="-0.7071067811865475 -0.0 0.0 0.7071067811865476" mesh="drone_body_large"
                rgba="0.2 0.2 0.85 1.0" />
            <geom type="box" size="0.0475 0.025 0.025" pos="0.01 0 -0.02" rgba="0.2 0.2 0.85 1.0" />
            <body name="realbumblebee_0_prop1">
                <joint name="realbumblebee_0_prop1" axis="0 0 1" pos="-0.074 0.087 0.036" />
                <geom name="realbumblebee_0_prop1" type="mesh" mesh="drone_ccw_prop_large"
                    pos="-0.074 0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="realbumblebee_0_prop2">
                <joint name="realbumblebee_0_prop2" axis="0 0 1" pos="0.091 -0.087 0.036" />
                <geom name="realbumblebee_0_prop2" type="mesh" mesh="drone_ccw_prop_large"
                    pos="0.091 -0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="realbumblebee_0_prop3">
                <joint name="realbumblebee_0_prop3" axis="0 0 1" pos="0.091 0.087 0.036" />
                <geom name="realbumblebee_0_prop3" type="mesh" mesh="drone_cw_prop_large"
                    pos="0.091 0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="realbumblebee_0_prop4">
                <joint name="realbumblebee_0_prop4" axis="0 0 1" pos="-0.074 -0.087 0.036" />
                <geom name="realbumblebee_0_prop4" type="mesh" mesh="drone_cw_prop_large"
                    pos="-0.074 -0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
        </body>
    </worldbody>
</mujoco>
```

Save this XML snippet as "mocap_bumblebee.xml" in the directory where scene.xml is (xml_models/).

To load it with the PassiveDisplay class, use the following script:

```python
from classes.passive_display import PassiveDisplay
from classes.drone import DroneMocap

mocap_parsers = [DroneMocap.parse]

display = PassiveDisplay("xml_models/built_scene.xml", 0.02, None, mocap_parsers, False)

display.run()
```

This time, the DroneMocap class needs to be imported so that its parser method can be passed to the PassiveDisplay instance. This way, the class will be able to parse all the mocap drones from the model. This would not be needed, if the scene only has to be displayed, but if the drone's position has to be updated, the PassiveDisplay class needs to know what objects there are in the model.

The parser method DroneMocap.parse looks like this:

```python
    @staticmethod
    def parse(data: mujoco.MjData, model: mujoco.MjModel):

        body_names = mujoco_helper.get_body_name_list(model)

        realdrones = []
        icf = 0
        ibb = 0
        for _name in body_names:

            _name_cut = _name[:len(_name) - 1]

            if _name.startswith("realbumblebee_hooked") and not _name.endswith("hook") and not _name_cut.endswith("prop"):
                hook = DroneMocap.find_mocap_hook_for_drone(body_names, _name)
                if hook:

                    drone_mocapid = model.body(_name).mocapid[0]

                    d = DroneMocapHooked(model, data, drone_mocapid, "bb" + str(ibb + 1), _name, hook)

                    realdrones += [d]
                    ibb += 1

                else:
                    print("Error: did not find hook body for this drone: " +
                          _name + " ... Ignoring drone.")

            elif _name.startswith("realbumblebee") and not _name.endswith("hook") and not _name_cut.endswith("prop"):

                drone_mocapid = model.body(_name).mocapid[0]

                d = DroneMocap(model, data, drone_mocapid, "bb" + str(ibb + 1), _name)
                realdrones += [d]
                ibb += 1

            elif _name.startswith("realcrazyflie") and not _name_cut.endswith("prop"):

                drone_mocapid = model.body(_name).mocapid[0]

                d = DroneMocap(model, data, drone_mocapid, "cf" + str(icf + 1), _name)
                realdrones += [d]
                icf += 1

        return realdrones
```

The method looks for bodies in the MJCF model that follow a naming convention (see [[Naming Convention|Naming Convention]]). In this case, the name of the top level body of the drone is realbumblebee_0. When the parser method finds a mocap drone, it creates the corresponding instance. The constructor of the class then searches for the joints in the MJCF model and saves a reference of them as a member variable. It also saves the mocapID of the object:

```python
class DroneMocap(MovingMocapObject):
    def __init__(self, model: mujoco.MjModel, data: mujoco.MjData, drone_mocapid, name_in_motive, name_in_xml):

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

To mirror the motion of a real world drone, the PassiveDisplay should connect to the motioncapture system. This can be done by setting the last input of the constructor to True, or by calling the method connect_to_Optitrack(), or by pressing 'c' on the keyboard, when the class is already running. As of now, only Optitrack is supported and only if the python version < 3.10 (handicap of motioncapture library).

To make the PassiveDisplay class update the position and orientation of the mocap objects, the objects' name must match that of the names in the Motive stream (Motive is the software that handles the Optitrack motion capture system). To see and set the names of the objects, press 'n' when the class is already running. This produces a pop-up window:

![tut03](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/6e6097a5-46b2-441b-ab31-2c741fa46198)

This window displays the complete list of parsed mocap objects. On the left, their name in XML is displayed while on the right their name in Motive can be seen or set. To have the objects position and orientation updated, make sure that their name match the corresponding name ticked in Motive.

### Usage of the class with SceneXmlGenerator

The XML file does not have to be created by hand, in fact the previous example was generated programmatically. There is a utility class called SceneXmlGenerator in the util package (util directory in this repository) which supports the generation of all the currently used vehicles, obstackles and buildings. Its tutorial can be accessed [[here|Scene Xml Generator Tutorial]].

A scene can be built and displayed the following way:

```python
from classes.passive_display import PassiveDisplay
from classes.drone import DroneMocap
from classes.car import CarMocap
from util.xml_generator import SceneXmlGenerator
import os

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_filename = "scene.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_filename)
scene_generator.add_drone("0 0 1", "1 0 0 0", "0 1 0 1", False, "bumblebee")
scene_generator.add_car("0 0 0", "1 0 0 0", "1 0 0 1", False)
scene_generator.add_hospital("0 1 0", "1 0 0 0")
scene_generator.save_xml(os.path.join(xml_path,save_filename))

mocap_parsers = [DroneMocap.parse, CarMocap.parse]
display = PassiveDisplay(os.path.join(xml_path, save_filename), 0.02, None, mocap_parsers, False)


display.run()
```

The model lookes like this:

![tut04](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/60583dc5-b7c6-448d-8f3e-4f6736672dba)

There is a green mocap Bumblebee, a red mocap Fleet1Tenth and a hospital in it. The Bumblebee's position is (0, 0, 1); its orientation is given by the (1, 0, 0, 0) quaternion; its color is specified by the third input: (0, 1, 0, 1) which is an RGBA vector (green); the fourth input determines that it's not a simulated object but a mocap one; and the fifth input specifies the drone's type. The Fleet1Tenth's position is (0, 0, 0); its orientation is also (1, 0, 0, 0); its color is (1, 0, 0, 1) (red in RGBA); and the fourth input specifies that it is not a simulated object, but a mocap one.

Notice that the list of mocap parsers now contains CarMocap.parse as well. Therefore, the PassiveDisplay class is able to parse all the mocap car objects. If 'n' is pressed on the keyboard, the pop-up window now also contains the mocap Fleet1Tenth (realfleet1tenth_0):

![tut05](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/8539dbcc-8c07-49cc-96a6-5163244bcddb)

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
The following scene contains a mocap bumblebee. In this XML snippet the base XML file is included (xml_models/scene.xml), that defines the necessary meshes and the 3D model of the AIMotionLab as described in [[Modeling In MuJoCo|Modeling In MuJoCo]].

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

This time, the DroneMocap class needs to be imported so that its parser method can be passed to the PassiveDisplay instance. This way, the class will be able to parse all the mocap drones from the model. This would not be needed, if the scene only has to be displayed, but if the drone's position has to be updated, the PassiveDisplay class needs to know what kind of objects there are in the model.

![image](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/dd6098ae-22c9-401e-8f27-3908e5ae98f3)
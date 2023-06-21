# PassiveDisplay
This class realizes two goals:
* display a scene defined in an XML file as an MJCF model
* connect to a motion capture system, and mirror real life objects in the virtual scene

PassiveDisplay is in the classes package (classes directory in this repository).

## Usage of the class

### With a simple scene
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


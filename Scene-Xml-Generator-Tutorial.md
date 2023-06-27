SceneXmlGenerator can be found in the util package which corresponds to the util directory in this repository. The purpose of this class is to provide a way to programmatically generate MuJoCo MJCF models as an XML file using a set of predefined models. They are defined in the class's methods themselves which generate parts of the XML file based on the provided inputs.
These models include:
* Miniature buildings used at AIMotionLab:
  * Hospital
  * SZTAKI building
  * Post office
  * Airport
  * Parking lot
  * Obstacle poles
  * Landing zones

* Vehicles:
  * Controlled
    * Quadcopters:
      * Crazyflie
      * Bumblebee
      * Bumblebee that has a hook hanging with 1 or 2 degrees of freedom
    * Cars:
      * Fleet1Tenth (with or without a 95cm rod sticking out of it vertically)
  * Mocap:
    * Quadcopters:
      * Crazyflie
      * Bumblebee
      * Bumblebee with a mocap hook
    * Cars:
      * Fleet1Tenth (with or without a 95cm rod sticking out of it vertically)

* Simulated or mocap payloads for the bumblebee to carry:
  * Rectangular box shape
  * Teardrop shape

# Usage

```python
from util import xml_generator
```

The constructor of SceneXmlGenerator expects an xml file name. This file can contain default classes, meshes, textures, materials and static objects that have a fixed position throughout the simulation. In our case, this file is xml_models/scene.xml that contains drone- and building meshes, carpet textures etc. Initially, scene.xml is displayed when scripts/load_and_display_scene.py is run. SceneXmlGenerator will "include" this file in the generated XML file as described in [[Modeling In MuJoCo|Modeling In MuJoCo]].

Initializing SceneXmlGenerator:

```python
abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_filename = "scene.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_filename)
```

To add buildings to the model:

```python
# the inputs must be strings in a format that MuJoCo expects
# the first is position and second is quaternion

scene_generator.add_hospital("1 1 0", "1 0 0 0")
scene_generator.add_sztaki("0 0 0", "1 0 0 0")
scene_generator.add_post_office("0 1 0", "1 0 0 0")
scene_generator.add_airport("1 0 0", "1 0 0 0")
scene_generator.add_pole("0.4 0.4 0", "1 0 0 0")
```

To add drones to the model:

```python
position = "-1 1 0"
orientation = "1 0 0 0" # as quaternion
color = "0.2 0.2 0.85 1.0"

# this will be a simulated (not a mocap), blue crazyflie drone
drone0_name = scene_generator.add_drone(position, orientation, color, True, "crazyflie")

position = "1 0 1"
orientation = "1 0 0 0"
color = "0.2 0.85 0.2 1.0"

# this will be a simulated (not a mocap), green bumblebee drone with a hook (because last argument is True)
drone1_name = scene_generator.add_drone(position, orientation, color, True, "bumblebee", True)


position = "0 1 1"
orientation = "1 0 0 0"
color = "0.85 0.2 0.2 1.0"

# this will be a mocap (because 4th argument is False), red bumblebee drone without a hook
drone2_name = scene_generator.add_drone(position, orientation, color, False, "bumblebee", False)
```

To add a payload to the model:

```python
# arguments are position, size, mass, quaternion and color
scene_generator.add_load("0 -1 0", ".1 .1 .1", ".15", "1 0 0 0", "0.1 0.1 0.9 1.0")
```

To save the xml to hard disk:

```python
save_filename = "built_scene.xml"

# saving the scene as xml so that the simulator can load it
scene_generator.save_xml(os.path.join(xml_path, save_filename))
```

If the model is displayed, it looks like this:

![tut06](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/d800e4ea-fc7c-4379-80b0-1655dbf956d5)

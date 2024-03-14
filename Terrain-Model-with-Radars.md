This page discusses how to put together a scenario in which a drone avoids radars placed on mountains.

# The model of the mountain terrain

MuJoCo provides tools to handle terrain models in height field format. A height field is a rectangular grid of elevation data loaded from either PNG or binary files. The compiler normalizes the data to the range [0-1]. The actual spatial extent of the height field is then determined by the size parameters of the referencing geom in which the height field is loaded. To make the model realistic, a texture of the same rectangular shape can be placed on the height field. An example of a height field and its texture can be seen below:

![hfield_and_texture](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/8765f896-8d32-41c0-83dc-c0d879e83255)

This model was generated using a program called [World Machine](https://www.world-machine.com/) by following [this tutorial](https://www.world-machine.com/content/index/how/WMFeature1.mp4). The project file can be found on nextcloud [here](https://nextcloud.sztaki.hu/f/1329391).

In the MuJoCo environment, it looks like this:

![terrain](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/da6335a8-a05d-408d-918a-d668b0f42392)


# The radar model

The goal is to create a radar model such as this:

![radar_goal](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/755ac92f-1794-4edf-ad9b-e5a5aa0d5aa2)


The radar lobe is approximated by a teardrop shape.
To create the 3D model, a 2D teardrop shape is rotated by 360° about the vertical axis where every rotation is saved and an stl file is generated from the resulting vertices. [[This page|Radar field]] documents the steps of the 3D model generation.

When a model is created, the user can add multiple radars to it. SceneXmlGenerator implements the functionality to add radars to a model. The collision for radars is turned off, so that drones can pass through them. The code that checks whether a drone is inside the radar field has to be put in the infinite loop of the simulator, because it is not the simulator's responsibility. A Radar class has been written that takes care of all this, so the user  only has to call methods on this class. An exemple script is provided at the end of this page.

## How to check if the radar can see a point in space

For this, it needs to be determined whether the 3D point is inside the surface of the 3D donut shape.

If the 2D teardrop shape is **not tilted** before the 360° rotation, just calculate the distance *d* on the x-y plane between the center of the radar and the point. Then if *d > 2a*, the point is outside of the radar field:

![dtoogreat](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/168149b6-babe-45a3-8a5a-868fb8130a02)

Otherwise, substitute *d* for *x* in the equation of the curve:

$$z_{lim} = a \cdot sin\left(cos^{-1}\left(\frac{a - d}{a}\right)\right) \cdot \left(sin\left(\frac{cos^{-1}\left(\frac{a - d}{a}\right)}{2}\right)\right)^n$$

And check if the third coordinate of the point is within $\pm z_{lim}$ from the center of the radar.

![point_inside](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/d087a244-4a57-48b1-b5d3-8d373088fbb3)

If the teardrop shape is **tilted** before the 360° rotation, first, rotate the point by the value of the tilt in the opposite direction. This can be done by moving the point on the surface of a sphere whose center is the center of the radar. Then, the situation can be treated as if the teardrop shape has not been tilted so the same equation can be used.

![untilt](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/c791e77f-4c68-418b-b041-8ccae672b021)

The following function performs the check:

```python
def is_point_inside_lobe(point, radar_center, a, exponent, height_scale, tilt):

    p = move_point_on_sphere(point - radar_center, -tilt, 0.0) + radar_center

    d = math.sqrt((radar_center[0] - p[0])**2 + (radar_center[1] - p[1])**2)

    if d <= 2 * a:

        z_lim = height_scale * a * math.sin(math.acos((a - d) / a)) * math.sin(math.acos((a - d) / a) / 2.0)**exponent

        if p[2] < radar_center[2] + z_lim and p[2] > (radar_center[2] - z_lim):
            return True
        
    return False
```

# Example script for building the radar world

Steps:
```
1. Create Radar instances to store the parameters of the radars
2. Add the radars to the scene using the SceneXmlGenerator and the Radar instances
3. Save the scene
4. Initialize the simulator with the scene
5. Parse the radars from the model so that their data can be references
6. Run the simulator
```

The ```Radar``` class differs from other MuJoCo object classes (like ```Drone```) in that it is not a ```MovingObject``` nor a ```MocapObject```, therefore, the simulator cannot parse it automatically. The user has to do it by calling the parse method on the Radar instances. This way the Radar instances can store a reference to their data. This will be useful when a radar will be mounted on an airplane, and the radar field has to move with the plane. The position of the Radar instance can just be updated in the MuJoCo data structure based on the position of the airplane.

```python
import os

from aiml_virtual.xml_generator import SceneXmlGenerator
from aiml_virtual.simulator import ActiveSimulator
from aiml_virtual.object import parseMovingObjects
import numpy as np
from aiml_virtual.object import Radar


abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_file_name = "scene_base_terrain.xml"
save_filename = "built_scene.xml"

# ---------- 1. -----------
radar0 = Radar(np.array((-2250, 2250, 1000)), 1000., 1.5, 50, 60, height_scale=1., tilt=-0.3)
radar1 = Radar(np.array((1000, 1900, 800)), 1000., 2.5, 50, 60, height_scale=1., tilt=0.0)
radar2 = Radar(np.array((-1800, -1900, 360)), 750., 2.5, 50, 60, height_scale=1., tilt=0.0)

radars = [radar0, radar1, radar2]

scene = SceneXmlGenerator(xml_base_file_name)

# ---------- 2. -----------
for radar in radars:
    radar_name = scene.add_radar_field(np.array2string(radar.pos)[1:-1], radar.color, radar.a, radar.exp,
                                       radar.rres, radar.res, radar.height_scale, radar.tilt, sampling="curv")
    # save their name as they appear in the XML so that they can be parsed later
    radar.set_name(radar_name)


# ---------- 3. -----------
scene.save_xml(os.path.join(xml_path, save_filename))


# ---------- 4. -----------
virt_parsers = [parseMovingObjects]
mocap_parsers = None

control_step, graphics_step = 0.01, 0.02
xml_filename = os.path.join(xml_path, save_filename)

simulator = ActiveSimulator(xml_filename, None, control_step, graphics_step, virt_parsers, mocap_parsers, connect_to_optitrack=False, window_size=[1280, 720])
simulator.cam.lookat = np.array((0, 0, 1000))
simulator.scroll_distance_step = 10


# ---------- 5. -----------
for radar in radars:
    radar.parse(simulator.model, simulator.data)

# ---------- 6. -----------
while not simulator.should_close():
    simulator.update()

simulator.close()
```


# Configuration file that describes a radar world scenario

Since the trajectory planner runs independently of the simulator, a configuration file is needed that describes the scenario. Both the trajectory planner and the simulator can load this file and behave accordingly. In the file, the following information is needed:

```
1. The simulation volume size.
2. The highest point of the mountain.
3. The filename of the height map that contains the mountain model.
4. The list of the target points among which the drones have to move.
5. The list of drone parameters where each element contains the size of the drone, an index that specifies
its starting position from the target point list and the radius of its safe sphere. The center of the
safe sphere is bound to the target position of the drone's setpoint. The drone should follow the trajectory
such that it always stays inside the safe sphere.
6. The list of the parameters of the radars. Each element contains the *position*, *a*, *exp*, *height_scale*
and *tilt* of an individual radar.
```

Each category has to be in one line. The lists should be in box brackets.
An example configuration file with 1 drone and 3 radars:

```
x: 5000 y: 5000 z: 1500
maxh: 1000
world0.png
[[-250 2325 224] [2250 -2250 108]]
[[[1. 1. 1.] [1] [10]]]
[[[-2250 2250 1000] [1000] [1.5] [1.] [-0.3]] [[1000 1900 800] [1000] [2.5] [1.] [0.]] [[-1800 -1900 360] [750] [2.5] [1.] [0.0]]]
```

In the framework, a class has been created that is responsible for loading the configuration file and creating the necessary objects described in the file. The class is located in ```aiml_virtual/scenario/radar_scenario.py``` and is called *RadarScenario*.

To load the file, call the static method ```parse_config_file``` on the class that returns an instance of the class in which the necessary information has already been loaded. After this, the MuJoCo XML file can be generated that contains the terrain, the radars and the drones by calling the ```generate_xml method```. The stl resolution of the radars is not contained in the config file, so it is stored in static variables in the *RadarScenario* class, and can be changed **before** the parse method is called. If it is changed after the file has been parsed, it has no effect on the generated scene.


Example script to parse the config file:

```python
import os
from aiml_virtual.scenario import RadarScenario

# can set the resolution of the radars beforehand
RadarScenario.radar_stl_resolution = 50
RadarScenario.radar_stl_rot_resolution = 60

abs_path = os.path.dirname(os.path.abspath(__file__))

filename = os.path.join(abs_path, "..", "radar_scenario.config")
radar_scenario = RadarScenario.parse_config_file(filename)

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_file_name = "scene_base_terrain.xml"

xml_filename, drone_names = radar_scenario.generate_xml(xml_base_file_name, xml_path)
```

The ```generate_xml``` method returns the full filepath to the generated XML file, and the list of drone names in the XML.
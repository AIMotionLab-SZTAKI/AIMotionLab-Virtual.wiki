# ActiveSimulator

The ActiveSimulator class implements the following functionalities:
* mirror real life objects based on motion capture system
* simulate virtual, controlled, moving objects such as quadcopters and cars
* automatic video recording based on predefined time intervals
* simulation of a scenario without graphics

This class is in the classes package which corresponds to the classes directory in this repository.
ActiveSimulator is a child class of Display which is also in the classes package. The main goal of this class is to enable us to simulate vehicles with the same controllers and trajectories as in real life.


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
from util.xml_generator import SceneXmlGenerator
from util import carHeading2quaternion

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_file_name = "scene.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_file_name)

car0_name = scene_generator.add_car(pos="0 0 0.052", quat=carHeading2quaternion(0.64424), color="0.85 0.2 0.2 1.0", is_virtual=True, has_rod=False)

scene_generator.save_xml(os.path.join(xml_path, save_filename))
```

Now that the scene is saved, lets load it with the ActiveSimulator.

```python
from classes.active_simulation import ActiveSimulator
from classes.object_parser import parseMovingObjects

virt_parsers = [parseMovingObjects]
control_step, graphics_step = 0.025, 0.025
xml_filename = os.path.join(xml_path, save_filename)

simulator = ActiveSimulator(xml_filename, None, control_step, graphics_step, virt_parsers, mocap_parsers=None, connect_to_optitrack=False)
```

Get the objects that need control and trajectory from the simulator.

```python
car0 = simulator.get_MovingObject_by_name_in_xml(car0_name)
```

Here, car0 is an instance of the Car class that's been parsed by the simulator using the Car.parse method. Let's create a controller and a trajectory for it and assign them to it.

```python
from classes.car_classes import CarTrajectory, CarLPVController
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
i = 0
while not simulator.glfw_window_should_close():
    simulator.update(i)
    i += 1

simulator.close()
```

If simulation data of the car is needed, the following can be done.

```python
i = 0
x=[]
y=[]
while not simulator.glfw_window_should_close():
    simulator.update(i)
    st = car0.get_state()
    x.append(st["pos_x"])
    y.append(st["pos_y"])
    i += 1
simulator.close()

# do something with x and y
```
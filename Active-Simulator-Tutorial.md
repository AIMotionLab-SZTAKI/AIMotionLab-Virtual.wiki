# ActiveSimulator

The ActiveSimulator class implements the following functionalities:
* mirror real life objects based on motion capture system
* simulate virtual moving objects such as quadcopters and cars
* automatic video recording based on predefined time intervals
* simulation of a scenario without graphics

This class is in the classes package which corresponds to the classes directory in this repository.
ActiveSimulator is a child class of Display which is also in the classes package.

## Goal
The main goal of this class is to enable us to simulate vehicles with the same controllers and trajectories as in real life.

## Usage with controlled vehicles

```
- create a scene with the necessary objects

- initialize ActiveSimulator with the scene and the parser methods

- grab the objects that need control and/or trajectory from the simulator

- create controller and/or trajectory for the objects that need them

- assign the controllers and trajectories to the corresponding objects

- run the simulator
```

First, lets create a scene that contains a Fleet1Tenth using the [[SceneXmlGenerator|Scene Xml Generator Tutorial]] class. The following code assumes that it is saved in the scripts directory of this repository.

```python
from util.xml_generator import SceneXmlGenerator

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_file_name = "scene.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_file_name)

scene_generator.add_drone
```

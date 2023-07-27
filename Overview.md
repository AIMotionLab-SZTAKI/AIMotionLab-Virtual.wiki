## Purpose
The purpose of this software is to make us able to flexibly simulate autonomous drones, and autonomous ground vehicles in the MuJoCo environment. The software's aim is to make complex simulation experiments easy to configure. The simulations can serve as a basis for controller design and trajectory planning algorithms. The core of the 

## MuJoCo
[MuJoCo](https://mujoco.readthedocs.io/en/latest/overview.html) stands for Multi-Joint dynamics with Contact. It is a general purpose physics engine that aims to facilitate research and development in robotics, biomechanics, graphics and animation, machine learning, and other areas that demand fast and accurate simulation of articulated structures interacting with their environment. It is a C/C++ library with a C API and python bindings. The Python API is consistent with the underlying C API which leads to some non-Pythonic code structure, but this way the documentation is supposed to be applicable to both languages.

The code in this repository propagates the required functionality of MuJoCo in a more object-oriented and high-level way to make it quicker and easier to use, and enables writing more reusable code.

#### Modeling in MuJoCo
The user can define a model in an XML file written in MJCF or URDF format. This project only uses the MJCF format. The XML file is then loaded and parsed by MuJoCo that creates an mjCModel (a C++ class) in memory, which is then compiled into an mjModel (a C struct):

(text editor) → MJCF/URDF file → (MuJoCo parser → mjCModel → MuJoCo compiler) → mjModel

[[Modeling In MuJoCo|Modeling In MuJoCo]] provides a more detailed description of how to build a model.

## Types of objects in the simulation

Right now there are four types of objects that can take part in the simulation:
* **Static objects**: they have fixed position throughout the simulation but take part in the collisions, like walls, floor and miniature buildings. These objects do not have corresponding python classes because they don't have to be or cannot be manipulated by a script.
* **Moving objects** with degrees of freedom: like a payload. The corresponding python classes are child classes of MovingObject base class. The reason for python classes is to be able to read information about these objects during simulation (like the mass or position of a payload).
* **Controlled objects**: objects that have actuators that can be controlled by a script, like quadcopters and cars. These are also child classes of MovingObject base class but have one or more controllers attached to them, that gets evaluated in their *update* method. So the difference is that these objects need controllers and trajectories.
* **Mocap objects**: motion capture objects that take part in the collisions but do not take part in the simulation in any other way, and their position is updated based on a motion capture system. The corresponding python classes are subclasses of MovingMocapObject.


## General steps of simulations
1. **Scene construction**: the scene is defined in one or more XML files. These files have to contain definitions of the objects that need to take part in the simulation because once the model is loaded, new objects cannot be added programmatically. Elements that may be needed to define objects:
  * Meshes, textures, materials that can define what objects look like
  * Bodies that contain geoms, joints, other bodies, sites and definitions of inertia and mass
  * Actuators
  * Sensors
  * Contacts

A scene can be constructed by hand which is not recommended, or by the [[SceneXmlGenerator|Scene Xml Generator Tutorial]] class which contains definitions for a set of predefined objects and can generate XML files based on them. For details on how to build models and objects, see [[Modeling In Mujoco|Modeling In Mujoco]]

2. **Loading the model**: the model can be loaded by either the [[PassiveDisplay|Passive Display Tutorial]] class or the [[ActiveSimulator|Active Simulator Tutorial]] class that call the mujoco.MjModel.from_xml_path() to obtain the mjModel. The difference between the two classes is that the PassiveDisplay cannot do any controlled vehicle simulation. The PassiveDisplay class can be used to inspect scenes, or mirror mocap objects. On initialization, these classes call the list of object parser functions that were passed to their constructor and if these functions find any objects whose names conform to the [[naming convention|Naming Convention]], they create a list of corresponding Python objects and return this list. The PassiveDisplay or the ActiveSimulator class appends the list to its own list of objects which is initially empty. The simulator will later use this list to update the objects by calling their update method. The list of currently existing Python object types, each of which having its own parser method:
  * MovingObject subclasses:
    * Uncontrolled:
      * Payload
    * Controlled
      * Drone
      * DroneHooked
      * Car
  * MovingMocapObject subclasses:
    * PayloadMocap
    * HookMocap
    * DroneMocap
    * CarMocap
3. **Running the simulation**: After the PassiveDisplay loaded and parsed the mjModel, it can be run by calling its run() method which has an infinite loop inside. All it does is repeatedly fetch data from the Optitrack motioncapture system, update the position of mocap objects, step the physics engine, render the graphics and save the rendered frames in a list if video recording is on. Runnig the ActiveSimulator class is different because its update method needs to be called repeatedly in an infinite loop. This method does everything that the run() method of the PassiveDisplay does, plus it calls update on every parsed object.
```python
i = 0
while not active_simulator.glfw_window_should_close():
    active_simulator.update(i)
    i += 1
```

## Structure of the packages
1. **classes** package (classes directory in the repository): All the classes (except for SceneXmlGenerator) are in the this package.
These classes consist of
* base classes: MovingObject, MovingMocapObject, ControllerBase, TrajectoryBase, Display
* PassiveDisplay
* ActiveSimulator
* Car, CarMocap
* Drone, DroneHooked, DroneMocap, DroneMocapHooked
* Payload, PayloadMocap
* CarTrajectory, CarLPVController
* GeomControl, LqrLoadControl, LtvLqrLoadControl
* HookedDroneTrajectory
* PressureSampler

2. **util** package (util directory in the repository): contains the SceneXmlGenerator class in the xml_generator module and modules mujoco_helper and util. The mujoco_helper module a set of functions that can be useful during setup and simulation like quaternion conversion to euler and vica versa, quaternion multiplication, name extraction from an mjModel, etc.

3. **gui** package (gui directory in the repository): contains small graphical interfaces for constructing- and loading models and naming mocap objects during simulation.
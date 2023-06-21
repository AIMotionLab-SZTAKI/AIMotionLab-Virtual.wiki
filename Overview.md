## Purpose
The purpose of this software is to make us able to flexibly simulate autonomous drones, and autonomous ground vehicles in the MuJoCo environment. The software's aim is to make complex simulation experiments easy to configure. The simulations can serve as a basis for controller design and trajectory planning algorithms.

## MuJoCo
MuJoCo stands for Multi-Joint dynamics with Contact. It is a general purpose physics engine that aims to facilitate research and development in robotics, biomechanics, graphics and animation, machine learning, and other areas that demand fast and accurate simulation of articulated structures interacting with their environment. It is a C/C++ library with a C API and python bindings. The Python API is consistent with the underlying C API which leads to some non-Pythonic code structure, but this way the documentation is supposed to be applicable to both languages.

The code in this repo acts as a wrapper that propagates the required functionality of MuJoCo in a more object-oriented and high-level way to make it easier to use.

#### Modeling in MuJoCo
The user can define a model in an XML file written in MJCF or URDF format. This project only uses the MJCF format. The XML file is then loaded and parsed by MuJoCo that creates an mjCModel (a C++ class) in memory, which is then compiled into an mjModel (a C struct):

(text editor) → MJCF/URDF file → (MuJoCo parser → mjCModel → MuJoCo compiler) → mjModel

[[Modeling In MuJoCo|Modeling In MuJoCo]] provides a more detailed description of how to build a model.


## Structure of the packages
All the classes (except for SceneXmlGenerator) are in the classes package which corresponds to the classes directory in the repository.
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

The SceneXmlGenerator class is in package util (util directory in the repository). The util package also contains modules mujoco_helper and util. The mujoco_helper module contains a low-pass filter class and a set of functions that can be useful during setup and simulation.
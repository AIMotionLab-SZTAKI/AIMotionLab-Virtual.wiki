In this page, the general concept of the simulator is discussed.

Tasks of the simulator:

* Manage the MuJoCo and GLFW libraries
* Ability to handle simulated objects (MovingObject) and motion capture objects (MocapObject)
* Ability to connect to the Optitrack motion capture system and display the digital twin model of a given scenario in real time
* Ability to record video of simulations
* Ability to carry out a simulation without graphics, so that it can run as fast as possible
* Ability to pause the simulation


## Display and ActiveSimulator classes

The ```Display``` class is the base class for ```ActiveSimulator```.

```Display``` is responsible for
* managing the window
* setting up the cameras
* loading the MJCF model
* handling callbacks
* implementing the render method
* implementing methods for video capture
* connecting to Optitrack
* implementing methods for acquiring MovingObject and MocapObject instances

```ActiveSimulator``` is responsible for
* parsing the MJCF model for MovingObject and MocapObject instances
* stepping the physics engine
* updating MovingObject and MocapObject instances at every control timestep
* rendering the graphics
* calculating actual control- and graphics frequency
* synchronizing the simulation to the wall clock
* implementing simulation without graphics
* managing the video capture
* pausing and unpausing the simulation


## Managing the MuJoCo and GLFW libraries

When a simulator instance is created, it initializes a GLFW window with the specified size and sets up the keyboard- and mouse callbacks. The simulation will be displayed in this window. The mouse events are used to navigate in the scenario. Some keyboard events can be accessed from outside the simulator to provide the ability to control a vehicle by keyboard for example. Other events are used by the simulator to provide the user with abilities such as navigation within the scene, setting the name of mocap objects to their corresponding name in Motive, pausing and unpausing the simulation.

The MuJoCo library is basically initialized by loading the specified MJCF model; creating it's corresponding ```MjData``` object; acquiring parameters of the simulation (like gravity value, and simulation timestep); creating an ```MjvScene```-, an ```MjrContext```- and an ```MjvOption``` object; creating a viewport for the window; and initializing two ```MjvCamera``` objects (one as a main camera, and one as an on-board camera for the vehicles).

Once everything has been initialized, the physics engine can be stepped by the ActiveSimulator class by calling one of its ```update``` methods. In the ```update``` method, the cameras, the mocap- and simulated vehicles and the physics get updated in the correct order.

## Handling simulated objects (MovingObject) and mocap objects (MocapObject)

When the MJCF model is loaded, the simulator parses it with the parser functions received in the constructor. The purpose of this is to create a corresponding Python object to every object of interest in the MJCF model. At the end of the parsing process, the simulator will have a list of ```MovingObject```'s and a list of ```MocapObject```'s. The simulator then goes through the list of ```MovingObject```'s at every update call, and calls ```update``` on each ```MovingObject```. This is when new control can be calculated for the given vehicle. At every update call, the simulator also updates any ```MocapObject``` instances in its list that received new position from the motion capture system.

When implementing a Python class for an object, a few things need to be kept in mind:

* The resulting class should be a subclass of ```MovingObject```, or at least be modeled after the ```MovingObject``` class.
* The evaluation of its trajectory and control needs to be implemented in its update method. It is recommended to create separate classes for the trajectory and the controller, and assign an instance of them to the instance of the given object.
* The sensors, actuators and any other useful property of the object should be referenced in the constructor of the corresponding python class, to enable use of them later

## Connecting to the motion capture system

Most motion capture systems are able to stream positions at a high frequency. The Optitrack system can stream at 120Hz. To connect to the system, the ```motioncapture``` Python package is used. The package provides a class called ```MotionCaptureOptitrack``` that can connect to the Motive stream and request position data of the tracked objects. If the stream is not available, unfortunately, the simulator freezes and needs to be restarted. Otherwise, since the data is streamed at 120Hz and most simulations are run at 100Hz control frequency, updating the mocap objects during simulation does not cause any jams.

The simulator can connect to the stream at initialization, or at any later time if the user presses 'c' on the keyboard. Connection can also be established in a script by calling the ```connect_to_Optitrack()``` method on the simulator.

## Simulation without graphics


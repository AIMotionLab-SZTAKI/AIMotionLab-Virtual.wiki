In this page, the general concept of the simulator is discussed.

Tasks of the simulator:

* Manage the MuJoCo and GLFW libraries
* Ability to handle simulated objects (MovingObject) and motion capture objects (MocapObject)
* Ability to connect to the Optitrack motion capture system and display the digital twin model of a given scenario in real time
* Ability to simulate virtual equivalent of real vehicles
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

When a simulator instance is created, it initializes a GLFW window with the specified size and sets up the keyboard- and mouse callbacks. The simulation will be displayed in this window. The mouse events are used to navigate in the scenario. Some keyboard events can be accessed from outside the simulator to provide the ability to control a vehicle by keyboard for example. Other events are used by the simulator to provide 
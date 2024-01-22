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

The Display class is the base class for ActiveSimulator.

## Managing the MuJoCo and GLFW libraries

When a simulator instance is created, it initializes a GLFW window with the specified size and sets up the keyboard- and mouse callbacks. The simulation will be displayed in this window. The mouse events are used to navigate in the scenario. Some keyboard events can be accessed from outside the simulator to provide the ability to control a vehicle by keyboard for example.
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
* implementing methods for acquiring MovingObject and MocapObject instances using the received parser functions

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

When a simulator instance is created, it initializes a **GLFW** window with the specified size and sets up the keyboard- and mouse callbacks. The simulation will be displayed in this window. The mouse events are used to navigate in the scenario. Some keyboard events can be accessed from outside the simulator to provide the ability to control a vehicle by keyboard for example. Other events are used by the simulator to provide the user with abilities such as navigation within the scene, setting the name of mocap objects to their corresponding name in Motive, pausing and unpausing the simulation.

The **MuJoCo** library is basically initialized by loading the specified MJCF model; creating it's corresponding ```MjData``` object; acquiring parameters of the simulation (like gravity value, and simulation timestep); creating an ```MjvScene```-, an ```MjrContext```- and an ```MjvOption``` object; creating a viewport for the window; and initializing two ```MjvCamera``` objects (one as a main camera, and one as an on-board camera for the vehicles).

Once everything has been initialized, the physics engine can be stepped by the ActiveSimulator class by calling one of its ```update``` methods. In the ```update``` method, the cameras, the mocap- and simulated vehicles and the physics get updated in the correct order.

### The MuJoCo data structures

The MjModel is the data structure holding the MuJoCo model while the MjData holds the current state of the simulation. They are both big C structs that contain arrays for the information stored in them. In the python API these arrays are 1D numpy arrays with the data placed in them sequentially. For example, if there is one free joint and one hinge joint in the entire model and the free joint is included first, the data.qpos array will look like below

$$\left[p_{fx}, p_{fy}, p_{fz}, q_{fw}, q_{fx}, q_{fy}, q_{fz}, \theta_h\right]$$

where $p_{fx},$ $p_{fy}$ and $p_{fz}$ are the position of the free joint, $q_{fw}$, $q_{fx}$, $q_{fy}$ and $q_{fz}$ are the quaternion of the free joint, and $\theta_h$ is the angle of the hinge joint.

If the hinge joint were added to the model first, the array would look like this:

$$\left[\theta_h, p_{fx}, p_{fy}, p_{fz}, q_{fw}, q_{fx}, q_{fy}, q_{fz}\right]$$

The same pattern can be observed in the case of data.sensor and data.ctrl arrays.
If there are many objects with many joints, sensors and actuators in the model, the data of the objects is put in the 1D arrays sequentially, in the same order as the objects appear in the XML file. This can get confusing very quickly when trying to simulate a complex model.

Fortunately, the Python API provides the capability to search in the arrays by name. If there is a free joint called "joint_sixdof" in the model, the following line of code returns to position of this joint only:

```python
joint_sixdof_qpos = data.joint("joint_sixdof").qpos
```

Here, ```joint_sixdof_qpos``` will be a numpy array of 7 elements: 3 for the position and 4 for the quaternion.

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

There are three kinds of time steps used for simulation:
* **timestep**: The integrator timestep. This can be set in the XML file like so: ```<option timestep="0.001"/>```. It's called ```sim_step``` in the simulator class.
* **control step**: How frequently new control is computed for the vehicles. This can be set in the constructor of the simulator. It should be an integer multiple of timestep. If timestep is 0.001 and control step is 0.01, the physics is stepped 10 times between control calculations, so the vehicles go for 10 timesteps with the same control.
* **graphics step**: How frequently the scene is rendered. This should be an integer multiple of control step. MuJoCo limits the render frequency to 60 Hz, so graphics step should be greater than $\frac{1}{60}$.

Most of the time, the simulation is slowed down on purpose to provide real time graphics. So whenever simulation time is faster than real time, the simulation is delayed by the difference of the two. Syncing to wall clock is carried out at every control step. For example, if timestep is 0.001s and control step is 0.01s, and it takes 0.0033s to step the simulation 10 times and calculate new control, then the simulation is delayed for 0.0067s before any other operation. This is done so that the scene can be rendered as if it happened in real time and the simulation does not run ahead.

It can be useful to run the simulation as fast as possible to collect lots of data. In this case, the simulator can be run without graphics. This has to be specified in the constructor of the simulator, so it would not create a window. The simulation is simplified by a lot, because there is no need to handle any mocap objects, calculate frequencies, render the scene, record video, etc.

Data can be collected in the infinite loop of the simulation, by calling the appropriate methods on the vehicle instances.

## Pausing the simulation

Sometimes, it can be useful to pause the simulation in such a way, that the scene does not freeze, so the user can move around with the cameras to visually check the state of the simulation. For this, the scene has to be rendered the same way, but the new state does not have to be calculated, i.e. the ```mujoco.mj_step()``` function does not have to be called. This way, the scene keeps being rendered with the same simulation state, while the cameras can still be moved. The problem with pausing the infinite loop is that the entire window freezes and becomes unresponsive.

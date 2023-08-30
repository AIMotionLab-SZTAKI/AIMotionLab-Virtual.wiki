The Python class of a simulated object determines how the object will behave during simulation. They are generally subclasses of the MovingObject base class that provides functionalities common to all moving objects and some tools to attach controllers and trajectories to a vehicle.

## Drone

All the drone types can be descended from the Drone class. It would be more accurate to call this class quadcopter, because it only supports 4-rotor drones for now. This class does everything that all drones have in common such as referencing the four rotor actuators, the various sensors, implementing the update() method, and providing several utility methods, for example one that sets the control input, one that calculates the input matrix, etc.


## Crazyflie, Bumblebee

Crazyflie and Bumblebee are direct subclasses of the Drone class that is the subclass of MovingObject. They class can be found in the classes/drone.py file. The only thing that add to the Drone class, is that they calculate their input matrix with their own parameters.


## DroneHooked

This class is also the subclass of Drone. It adds the functionalities that handle the hook hanging off the drone. 
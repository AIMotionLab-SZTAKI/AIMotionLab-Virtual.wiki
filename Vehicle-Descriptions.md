The Python class of a simulated object determines how the object will behave during simulation. They are generally subclasses of the MovingObject base class that provides functionalities common to all moving objects and some tools to attach controllers and trajectories to a vehicle.

## Drone
All the drone types can be descended from the Drone class. This class does everything that all drones have in common such as referencing the four rotor actuators, the various sensors, implementing the update() method, 


## Crazyflie

Crazyflie is a direct subclass of the Drone class that is subclass of MovingObject. The Crazyflie class can be found in the classes/drone.py file. 
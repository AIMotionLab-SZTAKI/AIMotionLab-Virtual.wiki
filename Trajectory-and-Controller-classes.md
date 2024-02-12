In this page, the concept of trajectory and controller of the vehicles will be discussed.

As mentioned earlier, the simulator only knows that the simulated vehicles have an ```update()``` method which has to be called at every control step. In this method, the developer can put basically anything, but it is recommended to use two separate classes for the vehicle's trajectory and controller.

Conceptually, the update method of the vehicles is the following:

```python
    def update(self, i, control_step):

        setpoint = self.trajectory.evaluate(self.state, i, control_step)

        time = i * control_step
        control = self.controller.compute_control(self.state, setpoint, time)

        self.set_ctrl(control)
```

The method receives the loop iteration and the control timestep from the ActiveSimulator.

This method is fine, as long as the vehicle has only one controller, and the trajectory can be planned in advance. In practice, a vehicle can have multiple controllers and its trajectory can be planned dynamically based on other dynamic objects its environment. The next sections will describe the implementation of these two features.

# Multiple controllers

Before the start of the simulation, the developer can assign to a vehicle a list of controllers of different types. To switch among these controllers, the developer also has to write a function that determines which controller needs to be used at any given time. For example, in one of the experiments where the drone picks up and transports a payload using a hook, a different controller needs to be used after the payload has been picked up to stabilize the wobbles of the hanging payload. In this case, the developer writes a function that returns with the index of the first controller as long as the payload is on the ground; and returns with the index of the second controller once the payload has been hitched. This function also has to be assigned to the vehicle and will be called in every update call to determine the current controller.

Suppose that a ```geom_controller``` and ```lqr_controller``` are two drone controllers and there is a drone instance called ```drone```. Before picking up the payload, ```geom_controller``` has to be used and during transportation ```lqr_controller``` needs to be used. If the payload is being picked up at 6 seconds, the function that determines which controller to be used would be such:

```python
controllers = [geom_controller, lqr_controller]

drone.set_controllers(controllers)

def get_controller_index(state, setpoint, time, i):

    if time < 6.0:
        return 0
    else:
        return 1

drone.set_update_controller_type_method(get_controller_index)
```

The function can be more complex, and also take into account the state and the setpoint of the vehicle. This is just a simple example to demonstrate the concept of how to use multiple controllers.

The drone stores a reference to the function ```get_controller_index()``` in the ```Drone.update_controller_type_function``` variable. This function can be called in the update of the drone like this:

```python
    def update(self, i, control_step):

        setpoint = self.trajectory.evaluate(self.state, i, control_step)

        controller_index = self.update_controller_type_function(self.state, setpoint, time, i)
        self.controller = self.controllers[controller_index]

        time = i * control_step
        control = self.controller.compute_control(self.state, setpoint, time)

        self.set_ctrl(control)
```

Now, the update method of the vehicle is extended so that it can handle multiple controllers.

# Dynamic Trajectory

In real life, the trajectories are calculated on a separate computer. To be continued...
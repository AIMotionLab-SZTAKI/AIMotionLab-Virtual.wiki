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

This is fine, as long as the vehicle has only one controller, and the trajectory can be planned in advance. In practice, a vehicle can have multiple controllers and its trajectory can be planned dynamically based on other dynamic objects its environment. The next sections will describe the implementation of these features.

# Multiple controllers

Before the start of the simulation, the developer can assign to a vehicle a list of controllers of different types. To switch among these controllers, the developer also has to write a function that determines which controller needs to be used at any given time. For example, in the experiment where the drone picks up and transports a payload using a hook, a different controller needs to be used after the payload has been picked up to stabilize the . 
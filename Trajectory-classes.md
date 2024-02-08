In this page, the trajectory of the vehicles will be discussed.

As mentioned earlier, the simulator only knows that the simulated vehicles have an ```update()``` method which has to be called at every control step. In this method, the developer can put basically anything, but it is recommended to use two separate classes for the vehicle's trajectory and controller.

The trajectory class should have an evaluate method with the following header:

```evaluate(self, state, i, time, control_step)```

This method returns the setpoint for the vehicle as a dictionary.
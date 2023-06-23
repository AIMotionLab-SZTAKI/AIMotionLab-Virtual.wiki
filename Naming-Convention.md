Fot the parser methods to be able to parse moving objects or mocap objects, the objects must follow a naming convention.

Replace 'n' with the index of the vehicle.

### Drones

real crazyflie (mocap crazyflie):
* body name: ```realcrazyflie_n```

virtual crazyflie (simulated crazyflie):
* body name: ```virtcrazyflie_n```
* free joint name: ```virtcrazyflie_n```

real bumblebee (mocap bumblebee):
* body name: ```realbumblebee_n```
	
virtual bumblebee (simulated bumblebee):
* body name: ```virtbumblebee_n```
* free joint name: ```virtbumblebee_n```

real bumblebee with hook (mocap bumblebee with mocap hook):
* body name: ```realbumblebee_hooked_n```
* hook joint name: ```realdrone_hooked_n_hook```

virtual bumblebee with hook (simulated bumblebee with hook):
* body name: ```virtbumblebee_hooked_n```
* free joint name: ```virtbumblebee_hooked_n```
* hook joint name: ```virtbumblebee_hooked_n_hook```


site for drone center of gravity:
* ```drone_name_cog```

site for simulated hook end:
* ```drone_name_rod_end```
	
	example for virtbumblebee_hooked_2:
		* ```virtbumblebee_hooked_2_rod_end```

4 actuators per drone:
* ```drone_name_actr1```
* ```drone_name_actr2```
* ```drone_name_actr3```
* ```drone_name_actr4```
	
	example for realcrazyflie_69:
		* ```realcrazyflie_69_actr1```
		* ```realcrazyflie_69_actr2```
		* ```realcrazyflie_69_actr3```
		* ```realcrazyflie_69_actr4```

4 propeller joints per drone:
* ```drone_name_prop1```
* ```drone_name_prop2```
* ```drone_name_prop3```
* ```drone_name_prop4```


sensors for drone:
* ```drone_name_gyro```
* ```drone_name_velocimeter```
* ```drone_name_accelerometer```
* ```drone_name_posimeter```
* ```drone_name_orimeter```
* ```drone_name_ang_accelerometer```

### Cars

real fleet1tenth (mocap fleet1tenth):
* body name: ```realfleet1tenth_n```

virtual fleet1tenth:
* body name: ```virtfleet1tenth_n```
* free joint name: ```virtfleet1tenth_n```
* to be completed!!!

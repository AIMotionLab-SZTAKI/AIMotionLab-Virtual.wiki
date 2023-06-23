Fot the parser methods to be able to parse moving objects or mocap objects, the objects in the XML must follow a naming convention.

Replace 'n' with the index of the vehicle.

## Drones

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
	

4 actuators per drone:
* ```drone_name_actr1```
* ```drone_name_actr2```
* ```drone_name_actr3```
* ```drone_name_actr4```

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

### Example for virtual crazyflie
```
<mujoco>
    <include file="scene.xml" />
    <worldbody>
        <body name="virtcrazyflie_0" pos="0 0 1" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia="1.4e-5 1.4e-5 2.17e-5" mass="0.028" />
            <joint name="virtcrazyflie_0" type="free" />
            <geom name="virtcrazyflie_0_body" type="mesh" mesh="drone_body" rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtcrazyflie_0_4_motormounts" type="mesh" mesh="drone_4_motormounts"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtcrazyflie_0_4_motors" type="mesh" mesh="drone_4_motors"
                rgba="0.85 0.2 0.2 1.0" />
            <site name="virtcrazyflie_0_cog" pos="0 0 0" />
            <body name="virtcrazyflie_0_prop1">
                <joint name="virtcrazyflie_0_prop1" axis="0 0 1" pos="0.047 -0.047 0.032" />
                <geom name="virtcrazyflie_0_prop1" type="mesh" mesh="drone_ccw_prop" mass="0.00001"
                    pos="0.047 -0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 -0.785" />
            </body>
            <body name="virtcrazyflie_0_prop2">
                <joint name="virtcrazyflie_0_prop2" axis="0 0 1" pos="-0.047 -0.047 0.032" />
                <geom name="virtcrazyflie_0_prop2" type="mesh" mesh="drone_cw_prop" mass="0.00001"
                    pos="-0.047 -0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 -0.785" />
            </body>
            <body name="virtcrazyflie_0_prop3">
                <joint name="virtcrazyflie_0_prop3" axis="0 0 1" pos="-0.047 0.047 0.032" />
                <geom name="virtcrazyflie_0_prop3" type="mesh" mesh="drone_ccw_prop" mass="0.00001"
                    pos="-0.047 0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 0.785" />
            </body>
            <body name="virtcrazyflie_0_prop4">
                <joint name="virtcrazyflie_0_prop4" axis="0 0 1" pos="0.047 0.047 0.032" />
                <geom name="virtcrazyflie_0_prop4" type="mesh" mesh="drone_cw_prop" mass="0.00001"
                    pos="0.047 0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 0.785" />
            </body>
        </body>
    </worldbody>
    <contact />
    <actuator>
        <general joint="virtcrazyflie_0_prop1" name="virtcrazyflie_0_actr1"
            gear=" 0 0 1 0 0 0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="virtcrazyflie_0_prop2" name="virtcrazyflie_0_actr2"
            gear=" 0 0 1 0 0 -0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="virtcrazyflie_0_prop3" name="virtcrazyflie_0_actr3"
            gear=" 0 0 1 0 0 0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="virtcrazyflie_0_prop4" name="virtcrazyflie_0_actr4"
            gear=" 0 0 1 0 0 -0.02514" ctrllimited="true" ctrlrange="0 0.16" />
    </actuator>
    <sensor>
        <gyro site="virtcrazyflie_0_cog" name="virtcrazyflie_0_gyro" />
        <velocimeter site="virtcrazyflie_0_cog" name="virtcrazyflie_0_velocimeter" />
        <accelerometer site="virtcrazyflie_0_cog" name="virtcrazyflie_0_accelerometer" />
        <framepos objtype="site" objname="virtcrazyflie_0_cog" name="virtcrazyflie_0_posimeter" />
        <framequat objtype="site" objname="virtcrazyflie_0_cog" name="virtcrazyflie_0_orimeter" />
        <frameangacc objtype="site" objname="virtcrazyflie_0_cog"
            name="virtcrazyflie_0_ang_accelerometer" />
    </sensor>
</mujoco>
```

## Cars

real fleet1tenth (mocap fleet1tenth):
* body name: ```realfleet1tenth_n```

virtual fleet1tenth:
* body name: ```virtfleet1tenth_n```
* free joint name: ```virtfleet1tenth_n```
* to be completed!!!

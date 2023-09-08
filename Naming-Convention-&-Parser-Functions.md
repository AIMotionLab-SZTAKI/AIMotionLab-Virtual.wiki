Fot the parser methods and the class constructors to be able to parse moving objects or mocap objects, the objects in the XML must follow a naming convention.

## Drones

(Replace 'n' with the index of the vehicle.)

real crazyflie (mocap crazyflie):
* body name: ```DroneMocap_crazyflie_n```

real bumblebee (mocap bumblebee):
* body name: ```DroneMocap_bumblebee_n```

virtual crazyflie (simulated crazyflie):
* body name: ```Drone_crazyflie_n```
* free joint name: ```Drone_crazyflie_n```

virtual bumblebee (simulated bumblebee):
* body name: ```Drone_bumblebee_n```
* free joint name: ```Drone_bumblebee_n```

real bumblebee with hook (mocap bumblebee with mocap hook):
* body name: ```DroneMocapHooked_bumblebee_n```
* hook body name: ```HookMocap_bumblebee_n```

virtual bumblebee with hook (simulated bumblebee with hook):
* body name: ```DroneHooked_bumblebee_n```
* free joint name: ```DroneHooked_bumblebee_n```
* hook joint name: ```DroneHooked_bumblebee_n_hook```

4 actuators per virtual drone:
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

```xml
<mujoco>
    <include file="scene.xml" />
    <worldbody>
        <body name="Drone_crazyflie_0" pos="0 0 1" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia="1.4e-5 1.4e-5 2.17e-5" mass="0.028" />
            <joint name="Drone_crazyflie_0" type="free" />
            <geom name="Drone_crazyflie_0_body" type="mesh" mesh="drone_body"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="Drone_crazyflie_0_4_motormounts" type="mesh" mesh="drone_4_motormounts"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="Drone_crazyflie_0_4_motors" type="mesh" mesh="drone_4_motors"
                rgba="0.85 0.2 0.2 1.0" />
            <site name="Drone_crazyflie_0_cog" pos="0 0 0" />
            <body name="Drone_crazyflie_0_prop1">
                <joint name="Drone_crazyflie_0_prop1" axis="0 0 1" pos="0.047 -0.047 0.032" />
                <geom name="Drone_crazyflie_0_prop1" type="mesh" mesh="drone_ccw_prop"
                    mass="0.00001" pos="0.047 -0.047 0.032" rgba="0.1 0.1 0.1 1.0"
                    euler="0 0 -0.785" />
            </body>
            <body name="Drone_crazyflie_0_prop2">
                <joint name="Drone_crazyflie_0_prop2" axis="0 0 1" pos="-0.047 -0.047 0.032" />
                <geom name="Drone_crazyflie_0_prop2" type="mesh" mesh="drone_cw_prop" mass="0.00001"
                    pos="-0.047 -0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 -0.785" />
            </body>
            <body name="Drone_crazyflie_0_prop3">
                <joint name="Drone_crazyflie_0_prop3" axis="0 0 1" pos="-0.047 0.047 0.032" />
                <geom name="Drone_crazyflie_0_prop3" type="mesh" mesh="drone_ccw_prop"
                    mass="0.00001" pos="-0.047 0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 0.785" />
            </body>
            <body name="Drone_crazyflie_0_prop4">
                <joint name="Drone_crazyflie_0_prop4" axis="0 0 1" pos="0.047 0.047 0.032" />
                <geom name="Drone_crazyflie_0_prop4" type="mesh" mesh="drone_cw_prop" mass="0.00001"
                    pos="0.047 0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 0.785" />
            </body>
        </body>
    </worldbody>
    <contact />
    <actuator>
        <general joint="Drone_crazyflie_0_prop1" name="Drone_crazyflie_0_actr1"
            gear=" 0 0 1 0 0 0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="Drone_crazyflie_0_prop2" name="Drone_crazyflie_0_actr2"
            gear=" 0 0 1 0 0 -0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="Drone_crazyflie_0_prop3" name="Drone_crazyflie_0_actr3"
            gear=" 0 0 1 0 0 0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="Drone_crazyflie_0_prop4" name="Drone_crazyflie_0_actr4"
            gear=" 0 0 1 0 0 -0.02514" ctrllimited="true" ctrlrange="0 0.16" />
    </actuator>
    <sensor>
        <gyro site="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_gyro" />
        <velocimeter site="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_velocimeter" />
        <accelerometer site="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_accelerometer" />
        <framepos objtype="site" objname="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_posimeter" />
        <framequat objtype="site" objname="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_orimeter" />
        <frameangacc objtype="site" objname="Drone_crazyflie_0_cog"
            name="Drone_crazyflie_0_ang_accelerometer" />
    </sensor>
</mujoco>
```

## Cars

real fleet1tenth (mocap fleet1tenth):
* body name: ```CarMocap_fleet1tenth_n```

virtual fleet1tenth:
* body name: ```Car_fleet1tenth_n```
* free joint name: ```Car_fleet1tenth_n```

virtual car wheel body names:
  * ```car_name_wheelfl```
  * ```car_name_wheelfr```
  * ```car_name_wheelrl```
  * ```car_name_wheelrr```

virtual car wheel joint names:
  * ```car_name_wheelfl_steer```
  * ```car_name_wheelfr_steer```
  * ```car_name_wheelfl```
  * ```car_name_wheelfr```
  * ```car_name_wheelrl```
  * ```car_name_wheelrr```

virtual car actuators:
* engine:
  * ```car_name_wheelfl_actr```
  * ```car_name_wheelfr_actr```
  * ```car_name_wheelrl_actr```
  * ```car_name_wheelrr_actr```
* steer:
  * ```car_name_wheelfl_actr_steer```
  * ```car_name_wheelfr_actr_steer```

virtual car sensors:
* ```car_name_gyro```
* ```car_name_velocimeter```
* ```car_name_posimeter```
* ```car_name_orimeter```

### Example for virtual fleet1tenth

```xml
<mujoco>
    <include file="scene.xml" />
    <worldbody>
        <body name="Car_fleet1tenth_0" pos="0 0 .052388" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia=".05 .05 .08" mass="3.0" />
            <joint name="Car_fleet1tenth_0" type="free" />
            <site name="Car_fleet1tenth_0_cog" pos="0 0 0" />
            <geom name="Car_fleet1tenth_0_chassis_b" type="box" size=".10113 .1016 .02"
                pos="-.06 0 0" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Car_fleet1tenth_0_chassis_f" type="box" size=".06 .07 .02" pos=".10113 0 0"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="Car_fleet1tenth_0_front" type="box" size=".052388 .02 .02" pos=".2135 0 0"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="Car_fleet1tenth_0_back" type="box" size=".052388 .02 .02" pos="-.2135 0 0"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="Car_fleet1tenth_0_front_bumper" type="box" size=".005 .09 .02"
                pos=".265888 0 0.02" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Car_fleet1tenth_0_back_bumper" type="box" size=".005 .08 .02"
                pos="-.265888 0 0.02" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Car_fleet1tenth_0_number" type="cylinder" size=".01984 .03" pos=".12 0 .05"
                rgba="0.1 0.1 0.1 1.0" />
            <geom name="Car_fleet1tenth_0_camera" type="box" size=".012 .06 0.02" pos=".18 0 .08" />
            <geom name="Car_fleet1tenth_0_camera_holder" type="box" size=".012 .008 .02"
                pos=".18 0 .04" />
            <geom name="Car_fleet1tenth_0_circuits" type="box" size=".08 .06 .03" pos="-.05 0 .05"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="Car_fleet1tenth_0_antennal" type="box" size=".007 .004 .06"
                pos="-.16 -.01 .105" euler="0.2 0 0" rgba=".1 .1 .1 1.0" />
            <geom name="Car_fleet1tenth_0_antennar" type="box" size=".007 .004 .06"
                pos="-.16 .01 .105" euler="-0.2 0 0" rgba=".1 .1 .1 1.0" />
            <geom name="Car_fleet1tenth_0_antenna_holder" type="box" size=".008 .008 .02"
                pos="-.16 0 .04" rgba=".1 .1 .1 1.0" />
            <body name="Car_fleet1tenth_0_wheelfl">
                <joint name="Car_fleet1tenth_0_wheelfl_steer" type="hinge" pos="0.16113 .10016 0"
                    limited="true" frictionloss="0.2" damping="0.2" armature="0.001"
                    range="-0.6 0.6" axis="0 0 1" />
                <joint name="Car_fleet1tenth_0_wheelfl" type="hinge" pos="0.16113 .122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="Car_fleet1tenth_0_wheelfl" type="cylinder" size=".052388 .022225"
                    pos="0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="Car_fleet1tenth_0_wheelrl">
                <joint name="Car_fleet1tenth_0_wheelrl" type="hinge" pos="-0.16113 .122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="Car_fleet1tenth_0_wheelrl" type="cylinder" size=".052388 .022225"
                    pos="-0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="Car_fleet1tenth_0_wheelfr">
                <joint name="Car_fleet1tenth_0_wheelfr_steer" type="hinge" pos="0.16113 -.10016 0"
                    limited="true" frictionloss="0.2" damping="0.2" armature="0.001"
                    range="-0.6 0.6" axis="0 0 1" />
                <joint name="Car_fleet1tenth_0_wheelfr" type="hinge" pos="0.16113 -.122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="Car_fleet1tenth_0_wheelfr" type="cylinder" size=".052388 .022225"
                    pos="0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="Car_fleet1tenth_0_wheelrr">
                <joint name="Car_fleet1tenth_0_wheelrr" type="hinge" pos="-0.16113 -.122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="Car_fleet1tenth_0_wheelrr" type="cylinder" size=".052388 .022225"
                    pos="-0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
        </body>
    </worldbody>
    <contact>
        <pair geom1="Car_fleet1tenth_0_wheelfl" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="Car_fleet1tenth_0_wheelfr" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="Car_fleet1tenth_0_wheelrl" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="Car_fleet1tenth_0_wheelrr" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
    </contact>
    <actuator>
        <motor name="Car_fleet1tenth_0_wheelfl_actr" joint="Car_fleet1tenth_0_wheelfl" />
        <motor name="Car_fleet1tenth_0_wheelfr_actr" joint="Car_fleet1tenth_0_wheelfr" />
        <motor name="Car_fleet1tenth_0_wheelrl_actr" joint="Car_fleet1tenth_0_wheelrl" />
        <motor name="Car_fleet1tenth_0_wheelrr_actr" joint="Car_fleet1tenth_0_wheelrr" />
        <position forcelimited="true" forcerange="-5 5" name="Car_fleet1tenth_0_wheelfl_actr_steer"
            joint="Car_fleet1tenth_0_wheelfl_steer" kp="15" />
        <position forcelimited="true" forcerange="-5 5" name="Car_fleet1tenth_0_wheelfr_actr_steer"
            joint="Car_fleet1tenth_0_wheelfr_steer" kp="15" />
    </actuator>
    <sensor>
        <gyro site="Car_fleet1tenth_0_cog" name="Car_fleet1tenth_0_gyro" />
        <velocimeter site="Car_fleet1tenth_0_cog" name="Car_fleet1tenth_0_velocimeter" />
        <framepos objtype="site" objname="Car_fleet1tenth_0_cog" name="Car_fleet1tenth_0_posimeter" />
        <framequat objtype="site" objname="Car_fleet1tenth_0_cog" name="Car_fleet1tenth_0_orimeter" />
    </sensor>
</mujoco>
```

# Parse the vehicles from the loaded model

...
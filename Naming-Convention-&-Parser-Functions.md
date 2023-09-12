For the parser methods and the class constructors to be able to parse moving objects or mocap objects, the objects in the XML must follow a naming convention.

## Drones

(Replace 'n' with the index of the vehicle.)

real crazyflie (mocap crazyflie):
* body name: ```DroneMocap_crazyflie_n```

real bumblebee (mocap bumblebee):
* body name: ```DroneMocap_bumblebee_n```

virtual crazyflie (simulated crazyflie):
* body name: ```Crazyflie_n```
* free joint name: ```Crazyflie_n```

virtual bumblebee (simulated bumblebee):
* body name: ```Bumblebee_n```
* free joint name: ```Bumblebee_n```

real bumblebee with hook (mocap bumblebee with mocap hook):
* body name: ```DroneMocapHooked_bumblebee_n```
* hook body name: ```HookMocap_bumblebee_n```

virtual bumblebee with hook (simulated bumblebee with hook):
* body name: ```BumblebeeHooked_n```
* free joint name: ```BumblebeeHooked_n```
* hook joint name: ```BumblebeeHooked_n_hook```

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
    <include file="scene_base.xml" />
    <worldbody>
        <body name="Crazyflie_0" pos="0 0 1" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia="1.4e-5 1.4e-5 2.17e-5" mass="0.028" />
            <joint name="Crazyflie_0" type="free" />
            <geom name="Crazyflie_0_body" type="mesh" mesh="crazyflie_body" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Crazyflie_0_4_motormounts" type="mesh" mesh="crazyflie_4_motormounts" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Crazyflie_0_4_motors" type="mesh" mesh="crazyflie_4_motors" rgba="0.85 0.2 0.2 1.0" />
            <site name="Crazyflie_0_cog" pos="0 0 0" />
            <body name="Crazyflie_0_prop1">
                <joint name="Crazyflie_0_prop1" axis="0 0 1" pos="0.047 -0.047 0.032" />
                <geom name="Crazyflie_0_prop1" type="mesh" mesh="crazyflie_ccw_prop" mass="0.00001" pos="0.047 -0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 -0.785" />
            </body>
            <body name="Crazyflie_0_prop2">
                <joint name="Crazyflie_0_prop2" axis="0 0 1" pos="-0.047 -0.047 0.032" />
                <geom name="Crazyflie_0_prop2" type="mesh" mesh="crazyflie_cw_prop" mass="0.00001" pos="-0.047 -0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 -0.785" />
            </body>
            <body name="Crazyflie_0_prop3">
                <joint name="Crazyflie_0_prop3" axis="0 0 1" pos="-0.047 0.047 0.032" />
                <geom name="Crazyflie_0_prop3" type="mesh" mesh="crazyflie_ccw_prop" mass="0.00001" pos="-0.047 0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 0.785" />
            </body>
            <body name="Crazyflie_0_prop4">
                <joint name="Crazyflie_0_prop4" axis="0 0 1" pos="0.047 0.047 0.032" />
                <geom name="Crazyflie_0_prop4" type="mesh" mesh="crazyflie_cw_prop" mass="0.00001" pos="0.047 0.047 0.032" rgba="0.1 0.1 0.1 1.0" euler="0 0 0.785" />
            </body>
        </body>
    </worldbody>
    <contact />
    <actuator>
        <general joint="Crazyflie_0_prop1" name="Crazyflie_0_actr1" gear=" 0 0 1 0 0 0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="Crazyflie_0_prop2" name="Crazyflie_0_actr2" gear=" 0 0 1 0 0 -0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="Crazyflie_0_prop3" name="Crazyflie_0_actr3" gear=" 0 0 1 0 0 0.02514" ctrllimited="true" ctrlrange="0 0.16" />
        <general joint="Crazyflie_0_prop4" name="Crazyflie_0_actr4" gear=" 0 0 1 0 0 -0.02514" ctrllimited="true" ctrlrange="0 0.16" />
    </actuator>
    <sensor>
        <gyro site="Crazyflie_0_cog" name="Crazyflie_0_gyro" />
        <velocimeter site="Crazyflie_0_cog" name="Crazyflie_0_velocimeter" />
        <accelerometer site="Crazyflie_0_cog" name="Crazyflie_0_accelerometer" />
        <framepos objtype="site" objname="Crazyflie_0_cog" name="Crazyflie_0_posimeter" />
        <framequat objtype="site" objname="Crazyflie_0_cog" name="Crazyflie_0_orimeter" />
        <frameangacc objtype="site" objname="Crazyflie_0_cog" name="Crazyflie_0_ang_accelerometer" />
    </sensor>
</mujoco>
```

## Cars

real fleet1tenth (mocap fleet1tenth):
* body name: ```CarMocap_fleet1tenth_n```

virtual fleet1tenth:
* body name: ```Fleet1tenth_n```
* free joint name: ```Fleet1tenth_n```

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
    <include file="scene_base.xml" />
    <worldbody>
        <body name="Fleet1Tenth_0" pos="0 0 .052388" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia=".05 .05 .08" mass="3.0" />
            <joint name="Fleet1Tenth_0" type="free" />
            <site name="Fleet1Tenth_0_cog" pos="0 0 0" />
            <geom name="Fleet1Tenth_0_chassis_b" type="box" size=".10113 .1016 .02" pos="-.06 0 0" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Fleet1Tenth_0_chassis_f" type="box" size=".06 .07 .02" pos=".10113 0 0" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Fleet1Tenth_0_front" type="box" size=".052388 .02 .02" pos=".2135 0 0" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Fleet1Tenth_0_back" type="box" size=".052388 .02 .02" pos="-.2135 0 0" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Fleet1Tenth_0_front_bumper" type="box" size=".005 .09 .02" pos=".265888 0 0.02" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Fleet1Tenth_0_back_bumper" type="box" size=".005 .08 .02" pos="-.265888 0 0.02" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Fleet1Tenth_0_number" type="cylinder" size=".01984 .03" pos=".12 0 .05" rgba="0.1 0.1 0.1 1.0" />
            <geom name="Fleet1Tenth_0_camera" type="box" size=".012 .06 0.02" pos=".18 0 .08" />
            <geom name="Fleet1Tenth_0_camera_holder" type="box" size=".012 .008 .02" pos=".18 0 .04" />
            <geom name="Fleet1Tenth_0_circuits" type="box" size=".08 .06 .03" pos="-.05 0 .05" rgba="0.85 0.2 0.2 1.0" />
            <geom name="Fleet1Tenth_0_antennal" type="box" size=".007 .004 .06" pos="-.16 -.01 .105" euler="0.2 0 0" rgba=".1 .1 .1 1.0" />
            <geom name="Fleet1Tenth_0_antennar" type="box" size=".007 .004 .06" pos="-.16 .01 .105" euler="-0.2 0 0" rgba=".1 .1 .1 1.0" />
            <geom name="Fleet1Tenth_0_antenna_holder" type="box" size=".008 .008 .02" pos="-.16 0 .04" rgba=".1 .1 .1 1.0" />
            <body name="Fleet1Tenth_0_wheelfl">
                <joint name="Fleet1Tenth_0_wheelfl_steer" type="hinge" pos="0.16113 .10016 0" limited="true" frictionloss="0.2" damping="0.2" armature="0.001" range="-0.6 0.6" axis="0 0 1" />
                <joint name="Fleet1Tenth_0_wheelfl" type="hinge" pos="0.16113 .122385 0" axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05" limited="false" />
                <geom name="Fleet1Tenth_0_wheelfl" type="cylinder" size=".052388 .022225" pos="0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="Fleet1Tenth_0_wheelrl">
                <joint name="Fleet1Tenth_0_wheelrl" type="hinge" pos="-0.16113 .122385 0" axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05" limited="false" />
                <geom name="Fleet1Tenth_0_wheelrl" type="cylinder" size=".052388 .022225" pos="-0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="Fleet1Tenth_0_wheelfr">
                <joint name="Fleet1Tenth_0_wheelfr_steer" type="hinge" pos="0.16113 -.10016 0" limited="true" frictionloss="0.2" damping="0.2" armature="0.001" range="-0.6 0.6" axis="0 0 1" />
                <joint name="Fleet1Tenth_0_wheelfr" type="hinge" pos="0.16113 -.122385 0" axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05" limited="false" />
                <geom name="Fleet1Tenth_0_wheelfr" type="cylinder" size=".052388 .022225" pos="0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="Fleet1Tenth_0_wheelrr">
                <joint name="Fleet1Tenth_0_wheelrr" type="hinge" pos="-0.16113 -.122385 0" axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05" limited="false" />
                <geom name="Fleet1Tenth_0_wheelrr" type="cylinder" size=".052388 .022225" pos="-0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
        </body>
    </worldbody>
    <contact>
        <pair geom1="Fleet1Tenth_0_wheelfl" geom2="roundabout" condim="6" friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="Fleet1Tenth_0_wheelfr" geom2="roundabout" condim="6" friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="Fleet1Tenth_0_wheelrl" geom2="roundabout" condim="6" friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="Fleet1Tenth_0_wheelrr" geom2="roundabout" condim="6" friction="2.5 2.5 .009 .0001 .0001" />
    </contact>
    <actuator>
        <motor name="Fleet1Tenth_0_wheelfl_actr" joint="Fleet1Tenth_0_wheelfl" />
        <motor name="Fleet1Tenth_0_wheelfr_actr" joint="Fleet1Tenth_0_wheelfr" />
        <motor name="Fleet1Tenth_0_wheelrl_actr" joint="Fleet1Tenth_0_wheelrl" />
        <motor name="Fleet1Tenth_0_wheelrr_actr" joint="Fleet1Tenth_0_wheelrr" />
        <position forcelimited="true" forcerange="-5 5" name="Fleet1Tenth_0_wheelfl_actr_steer" joint="Fleet1Tenth_0_wheelfl_steer" kp="15" />
        <position forcelimited="true" forcerange="-5 5" name="Fleet1Tenth_0_wheelfr_actr_steer" joint="Fleet1Tenth_0_wheelfr_steer" kp="15" />
    </actuator>
    <sensor>
        <gyro site="Fleet1Tenth_0_cog" name="Fleet1Tenth_0_gyro" />
        <velocimeter site="Fleet1Tenth_0_cog" name="Fleet1Tenth_0_velocimeter" />
        <framepos objtype="site" objname="Fleet1Tenth_0_cog" name="Fleet1Tenth_0_posimeter" />
        <framequat objtype="site" objname="Fleet1Tenth_0_cog" name="Fleet1Tenth_0_orimeter" />
    </sensor>
</mujoco>
```

# Parse the vehicles from the loaded model

Currently, one parser function is used to parse all the simulated moving objects, and one is used to parse all the mocap objects. Both of them can be found in classes/object_parser.py, even though they are not classes, only two functions.

The function that parses virtual moving objects:

```python
def parseMovingObjects(data: mujoco.MjData, model: mujoco.MjModel):

    moving_objects = []

    freejoint_names = mujoco_helper.get_freejoint_name_list(model)

    for i in range(len(freejoint_names)):
        name = freejoint_names[i]
        split_name = name.split("_")

        try:
            class_to_be_created = globals()[split_name[0]]

            moving_obj = class_to_be_created(model, data, name)

            moving_objects += [moving_obj]

        except Exception as e:
            print()
            print("[parseMovingObjects] Could not find class for ", e)

    
    return moving_objects
```

First, it gets a list of free joints (as every simulated moving object has a free joint). Then, it goes through the list, and checks whether there is an imported class that matches the first part of its name (up to the first underscore). If yes, an instance of that class is created, and appended to the list that the function will return. When the objects are created, the MjModel, MjData and their name are passed to their constructor, so that they can find all their corresponding data in the model.
SceneXmlGenerator can be found in the aiml_virtual.xml_generator package which corresponds to the xml_generator directory in the aiml_virtual directory in this repository. The purpose of this class is to provide a way to programmatically generate MuJoCo MJCF models as an XML file using a set of predefined models. They are defined in the class's methods themselves which generate parts of the XML file based on the provided inputs.
These models include:
* Miniature buildings used at AIMotionLab:
  * Hospital
  * SZTAKI building
  * Post office
  * Airport
  * Parking lot
  * Obstacle poles
  * Landing zones

* Vehicles:
  * Controlled
    * Quadcopters:
      * Crazyflie
      * Bumblebee
      * Bumblebee that has a hook hanging with 1 or 2 degrees of freedom
    * Cars:
      * Fleet1Tenth (with or without a 95cm rod sticking out of it vertically)
  * Mocap:
    * Quadcopters:
      * Crazyflie
      * Bumblebee
      * Bumblebee with a mocap hook
    * Cars:
      * Fleet1Tenth (with or without a 95cm rod sticking out of it vertically)

* Simulated or mocap payloads for the bumblebee to carry:
  * Rectangular box shape
  * Teardrop shape

# Usage

```python
from aiml_virtual.xml_generator import SceneXmlGenerator
```

The constructor of SceneXmlGenerator expects an xml file name. This file can contain default classes, meshes, textures, materials and static objects that have a fixed position throughout the simulation. In our case, this file is xml_models/scene.xml that contains drone- and building meshes, carpet textures etc. Initially, scene.xml is displayed when scripts/load_and_display_scene.py is run. SceneXmlGenerator will "include" this file in the generated XML file as described in [[Modeling In MuJoCo|Modeling In MuJoCo]].

Initializing SceneXmlGenerator:

```python
import os

abs_path = os.path.dirname(os.path.abspath(__file__))
xml_path = os.path.join(abs_path, "..", "xml_models")
xml_base_filename = "scene_base.xml"
save_filename = "built_scene.xml"

scene_generator = SceneXmlGenerator(xml_base_filename)
```

To add buildings to the model:

```python
# the inputs must be strings in a format that MuJoCo expects
# the first is position and second is quaternion

scene_generator.add_hospital("1 1 0", "1 0 0 0")
scene_generator.add_sztaki("0 0 0", "1 0 0 0")
scene_generator.add_post_office("0 1 0", "1 0 0 0")
scene_generator.add_airport("1 0 0", "1 0 0 0")
scene_generator.add_pole("0.4 0.4 0", "1 0 0 0")
```

To add drones to the model:

```python
from aiml_virtual.object.drone import DRONE_TYPES

position = "-1 1 0"
orientation = "1 0 0 0" # as quaternion
color = "0.2 0.2 0.85 1.0"

# this will be a simulated (not a mocap), blue crazyflie drone
drone0_name = scene_generator.add_drone(position, orientation, color, DRONE_TYPES.CRAZYFLIE)

position = "1 0 1"
orientation = "1 0 0 0"
color = "0.2 0.85 0.2 1.0"

# this will be a simulated (not a mocap), green bumblebee drone with a hook
drone1_name = scene_generator.add_drone(position, orientation, color, DRONE_TYPES.BUMBLEBEE_HOOKED)


position = "0 1 1"
orientation = "1 0 0 0"
color = "0.85 0.2 0.2 1.0"

# this will be a mocap, red bumblebee drone without a hook
drone2_name = scene_generator.add_mocap_drone(position, orientation, color, DRONE_TYPES.BUMBLEBEE)
```

To add a payload to the model:

```python
from aiml_virtual.object.payload import PAYLOAD_TYPES

# arguments are position, size, mass, quaternion and color
scene_generator.add_payload("0 -1 0", ".1 .1 .1", ".15", "1 0 0 0", "0.1 0.1 0.9 1.0", PAYLOAD_TYPES.Box)
```

To save the xml to hard disk:

```python
save_filename = "built_scene.xml"

# saving the scene as xml so that the simulator can load it
scene_generator.save_xml(os.path.join(xml_path, save_filename))
```

If the model is displayed, it looks like this:

![tut06](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/d800e4ea-fc7c-4379-80b0-1655dbf956d5)

And the generated XML file:

```xml
<mujoco>
    <include file="scene_base.xml" />
    <worldbody>
        <body name="hospital" pos="1 1 0" quat="1 0 0 0">
            <geom name="hospital" type="box" pos="0 0 0.445" size="0.1275 0.13 0.445"
                material="mat-hospital" />
        </body>
        <body name="sztaki" pos="0 0 0" quat="1 0 0 0">
            <geom name="sztaki" type="box" pos="0 0 0.0925" size="0.105 0.105 0.0925"
                rgba="0.8 0.8 0.8 1.0" material="mat-sztaki" />
        </body>
        <body name="post_office" pos="0 1 0" quat="1 0 0 0">
            <geom name="post_office" type="box" pos="0 0 0.205" size="0.1275 0.1275 0.205"
                material="mat-post_office" />
        </body>
        <geom name="airport" pos="1 0 0" quat="1 0 0 0" size="0.105 0.105 .05" type="plane"
            material="mat-airport" />
        <body name="pole_0" pos="0.4 0.4 0" quat="1 0 0 0">
            <geom class="pole_top" />
            <geom class="pole_bottom1" />
            <geom class="pole_bottom2" />
        </body>
        <body name="Drone_crazyflie_0" pos="-1 1 0" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia="1.4e-5 1.4e-5 2.17e-5" mass="0.028" />
            <joint name="Drone_crazyflie_0" type="free" />
            <geom name="Drone_crazyflie_0_body" type="mesh" mesh="drone_body"
                rgba="0.2 0.2 0.85 1.0" />
            <geom name="Drone_crazyflie_0_4_motormounts" type="mesh" mesh="drone_4_motormounts"
                rgba="0.2 0.2 0.85 1.0" />
            <geom name="Drone_crazyflie_0_4_motors" type="mesh" mesh="drone_4_motors"
                rgba="0.2 0.2 0.85 1.0" />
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
        <body name="DroneHooked_bumblebee_0" pos="1 0 1" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia="1.5e-3 1.45e-3 2.66e-3" mass="0.605" />
            <joint name="DroneHooked_bumblebee_0" type="free" />
            <geom name="DroneHooked_bumblebee_0_body" pos="0.0132 0 0" type="mesh"
                quat="-0.7071067811865475 -0.0 0.0 0.7071067811865476" mesh="drone_body_large"
                rgba="0.2 0.85 0.2 1.0" />
            <site name="DroneHooked_bumblebee_0_cog" pos="0 0 0" />
            <body name="DroneHooked_bumblebee_0_rod" pos="0 0 0">
                <geom type="cylinder" fromto="0 0 0  0 0 -0.4" size="0.005" mass="0.00" />
                <site name="DroneHooked_bumblebee_0_rod_end" pos="0 0 -0.4" type="sphere"
                    size="0.002" />
                <joint name="DroneHooked_bumblebee_0_hook_y" axis="0 1 0" pos="0 0 0"
                    damping="0.001" />
                <body name="DroneHooked_bumblebee_0_hook" pos="0 0 -0.4" euler="0 3.141592 -1.57">
                    <geom type="capsule" pos="0 0.01299 0.0475" euler="-1.0472 0 0"
                        size="0.005 0.018" mass="0.0001" />
                    <geom type="capsule" pos="0 0 0.02" size="0.005 0.02" mass="0.01" />
                    <geom type="capsule" pos="0 0.02598 0.07" euler="0 0 0" size="0.005 0.018"
                        mass="0.0001" />
                    <geom type="capsule" pos="0 0.01299 0.0925" euler="1.0472 0 0"
                        size="0.005 0.018" mass="0.0001" />
                    <geom type="capsule" pos="0 -0.01299 0.0925" euler="2.0944 0 0"
                        size="0.005 0.018" mass="0.0001" />
                </body>
            </body>
            <body name="DroneHooked_bumblebee_0_prop1">
                <joint name="DroneHooked_bumblebee_0_prop1" axis="0 0 1" pos="0.091 -0.087 0.036" />
                <geom name="DroneHooked_bumblebee_0_prop1" type="mesh" mesh="drone_ccw_prop_large"
                    mass="0.00001" pos="0.091 -0.087 0.036" rgba="0.1 0.02 0.5 1.0" />
            </body>
            <site name="DroneHooked_bumblebee_0_prop1" pos="0.091 -0.087 0.036" />
            <body name="DroneHooked_bumblebee_0_prop2">
                <joint name="DroneHooked_bumblebee_0_prop2" axis="0 0 1" pos="-0.074 -0.087 0.036" />
                <geom name="DroneHooked_bumblebee_0_prop2" type="mesh" mesh="drone_cw_prop_large"
                    mass="0.00001" pos="-0.074 -0.087 0.036" rgba="0.1 0.02 0.5 1.0" />
            </body>
            <site name="DroneHooked_bumblebee_0_prop2" pos="-0.074 -0.087 0.036" />
            <body name="DroneHooked_bumblebee_0_prop3">
                <joint name="DroneHooked_bumblebee_0_prop3" axis="0 0 1" pos="-0.074 0.087 0.036" />
                <geom name="DroneHooked_bumblebee_0_prop3" type="mesh" mesh="drone_ccw_prop_large"
                    mass="0.00001" pos="-0.074 0.087 0.036" rgba="0.1 0.02 0.5 1.0" />
            </body>
            <site name="DroneHooked_bumblebee_0_prop3" pos="-0.074 0.087 0.036" />
            <body name="DroneHooked_bumblebee_0_prop4">
                <joint name="DroneHooked_bumblebee_0_prop4" axis="0 0 1" pos="0.091 0.087 0.036" />
                <geom name="DroneHooked_bumblebee_0_prop4" type="mesh" mesh="drone_cw_prop_large"
                    mass="0.00001" pos="0.091 0.087 0.036" rgba="0.1 0.02 0.5 1.0" />
            </body>
            <site name="DroneHooked_bumblebee_0_prop4" pos="0.091 0.087 0.036" />
        </body>
        <body name="DroneMocap_bumblebee_0" pos="0 1 1" quat="1 0 0 0" mocap="true">
            <geom name="DroneMocap_bumblebee_0_body" pos="0.0132 0 0" type="mesh"
                quat="-0.7071067811865475 -0.0 0.0 0.7071067811865476" mesh="drone_body_large"
                rgba="0.85 0.2 0.2 1.0" />
            <geom type="box" size="0.0475 0.025 0.025" pos="0.01 0 -0.02" rgba="0.85 0.2 0.2 1.0" />
            <body name="DroneMocap_bumblebee_0_prop1">
                <joint name="DroneMocap_bumblebee_0_prop1" axis="0 0 1" pos="-0.074 0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop1" type="mesh" mesh="drone_ccw_prop_large"
                    pos="-0.074 0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="DroneMocap_bumblebee_0_prop2">
                <joint name="DroneMocap_bumblebee_0_prop2" axis="0 0 1" pos="0.091 -0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop2" type="mesh" mesh="drone_ccw_prop_large"
                    pos="0.091 -0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="DroneMocap_bumblebee_0_prop3">
                <joint name="DroneMocap_bumblebee_0_prop3" axis="0 0 1" pos="0.091 0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop3" type="mesh" mesh="drone_cw_prop_large"
                    pos="0.091 0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
            <body name="DroneMocap_bumblebee_0_prop4">
                <joint name="DroneMocap_bumblebee_0_prop4" axis="0 0 1" pos="-0.074 -0.087 0.036" />
                <geom name="DroneMocap_bumblebee_0_prop4" type="mesh" mesh="drone_cw_prop_large"
                    pos="-0.074 -0.087 0.036" rgba="0.1 0.1 0.1 1.0" />
            </body>
        </body>
        <body name="Payload_0" pos="0 -1 0" quat="1 0 0 0">
            <geom name="Payload_0" type="box" size=".1 .1 .1" pos="0 0 .1" mass=".15"
                rgba="0.1 0.1 0.9 1.0" />
            <joint name="Payload_0" type="free" />
            <body name="Payload_0_hook" pos="0 0 0.2" euler="0 0 3">
                <geom type="capsule" pos="0 0 0.02" size="0.002 0.02" mass="0.0001" />
                <geom type="capsule" pos="0 0.01173 0.04565" euler="-1.12200 0 0"
                    size="0.004 0.01562" mass="0.0001" />
                <geom type="capsule" pos="0 0.01061 0.04439" euler="-1.17810 0 0"
                    size="0.004 0.01378" mass="0.0001" />
                <geom type="capsule" pos="0 0.02561 0.05939" euler="-0.39270 0 0"
                    size="0.004 0.01378" mass="0.0001" />
                <geom type="capsule" pos="0 0.02561 0.08061" euler="0.39270 0 0"
                    size="0.004 0.01378" mass="0.0001" />
                <geom type="capsule" pos="0 0.01061 0.09561" euler="1.17810 0 0"
                    size="0.004 0.01378" mass="0.0001" />
                <geom type="capsule" pos="0 -0.01061 0.09561" euler="1.96350 0 0"
                    size="0.004 0.01378" mass="0.0001" />
                <geom type="capsule" pos="0 -0.02561 0.08061" euler="2.74889 0 0"
                    size="0.004 0.01378" mass="0.0001" />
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
        <general site="DroneHooked_bumblebee_0_prop1" name="DroneHooked_bumblebee_0_actr1"
            gear=" 0 0 1 0 0 0.5954" ctrllimited="true" ctrlrange="0 15" />
        <general site="DroneHooked_bumblebee_0_prop2" name="DroneHooked_bumblebee_0_actr2"
            gear=" 0 0 1 0 0 -0.5954" ctrllimited="true" ctrlrange="0 15" />
        <general site="DroneHooked_bumblebee_0_prop3" name="DroneHooked_bumblebee_0_actr3"
            gear=" 0 0 1 0 0 0.5954" ctrllimited="true" ctrlrange="0 15" />
        <general site="DroneHooked_bumblebee_0_prop4" name="DroneHooked_bumblebee_0_actr4"
            gear=" 0 0 1 0 0 -0.5954" ctrllimited="true" ctrlrange="0 15" />
    </actuator>
    <sensor>
        <gyro site="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_gyro" />
        <velocimeter site="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_velocimeter" />
        <accelerometer site="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_accelerometer" />
        <framepos objtype="site" objname="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_posimeter" />
        <framequat objtype="site" objname="Drone_crazyflie_0_cog" name="Drone_crazyflie_0_orimeter" />
        <frameangacc objtype="site" objname="Drone_crazyflie_0_cog"
            name="Drone_crazyflie_0_ang_accelerometer" />
        <jointvel joint="DroneHooked_bumblebee_0_hook_y"
            name="DroneHooked_bumblebee_0_hook_jointvel_y" />
        <jointpos joint="DroneHooked_bumblebee_0_hook_y"
            name="DroneHooked_bumblebee_0_hook_jointpos_y" />
        <framepos objtype="site" objname="DroneHooked_bumblebee_0_rod_end"
            name="DroneHooked_bumblebee_0_hook_pos" />
        <framelinvel objtype="site" objname="DroneHooked_bumblebee_0_rod_end"
            name="DroneHooked_bumblebee_0_hook_vel" />
        <framequat objtype="site" objname="DroneHooked_bumblebee_0_rod_end"
            name="DroneHooked_bumblebee_0_hook_quat" />
        <frameangvel objtype="site" objname="DroneHooked_bumblebee_0_rod_end"
            name="DroneHooked_bumblebee_0_hook_angvel" />
        <gyro noise="0.0027" site="DroneHooked_bumblebee_0_cog" name="DroneHooked_bumblebee_0_gyro" />
        <velocimeter noise="0.00078" site="DroneHooked_bumblebee_0_cog"
            name="DroneHooked_bumblebee_0_velocimeter" />
        <accelerometer site="DroneHooked_bumblebee_0_cog"
            name="DroneHooked_bumblebee_0_accelerometer" />
        <framepos noise="0.00014" objtype="site" objname="DroneHooked_bumblebee_0_cog"
            name="DroneHooked_bumblebee_0_posimeter" />
        <framequat noise="0.00026" objtype="site" objname="DroneHooked_bumblebee_0_cog"
            name="DroneHooked_bumblebee_0_orimeter" />
        <frameangacc objtype="site" objname="DroneHooked_bumblebee_0_cog"
            name="DroneHooked_bumblebee_0_ang_accelerometer" />
        <framepos objtype="body" objname="Payload_0" name="Payload_0_posimeter" />
        <framequat objtype="body" objname="Payload_0" name="Payload_0_orimeter" />
    </sensor>
</mujoco>
```

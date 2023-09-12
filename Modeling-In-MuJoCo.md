This page only discusses information relevant to this project. For the complete documentation please go to [MuJoCo docs](https://mujoco.readthedocs.io/en/stable/overview.html#)

There's also a great introductory level Python tutorial [here](https://colab.research.google.com/github/deepmind/mujoco/blob/main/python/tutorial.ipynb).

## Building a simple scene with some objects
### Two boxes in a scene
```xml
<mujoco model="Example">

  <compiler angle="radian"/>
  <visual>
    <quality shadowsize="4096"/>
  </visual>

  <asset>
    <texture type="skybox" builtin="gradient" rgb1=".3 .5 .7" rgb2="0 0 0" width="512" height="512"/>
    <texture name="grid" type="2d" builtin="checker" width="512" height="512" rgb1=".1 .1 .1" rgb2=".2 .2 .2"/>
    <material name="grid" texture="grid" texrepeat="1 1" texuniform="true" reflectance=".05"/>
  </asset>

  <worldbody>
    <geom size="20 20 .05" type="plane" material="grid" condim="3"/>

    <light dir="0 -0.3 -1" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="1 1 15" cutoff="70"/>
    <light dir="-.2 1 -.4" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="2 -5 6" cutoff="70"/>
    
    <geom name="redBox" type="box" size="0.5 0.5 0.5" pos="1 1 1" rgba="0.9 0.1 0.1 1.0" euler="0.78 0 0.78" />l
    <geom name="blueBox" type="box" size="0.5 0.3 0.5" pos="1 -1.5 1" rgba="0.1 0.1 0.9 1.0" />

  </worldbody>

</mujoco>
```

The scene defined in the XML above contains a plane with the checkerboard pattern, two light sources, a skybox, and two boxes (3D rectangular shapes). The worldbody is the toplevel layer of the kinematic tree. It corresponds to the origin of the world frame, within which the rest of the kinematic tree is defined.

To see what it looks like, copy-paste the code into a text editor and save it as an .xml file. Run the script: scripts/load_and_display_scene.py. Press 'l' on the keyboard, and when the pop-up window appears, navigate to the xml file you just saved and open it. If everything goes well, this should appear in the window:


![Screenshot 2023-05-12 115020](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/4e960e19-8815-452a-8294-0be33f9619e0)

As can be seen, the red box is rotated and the blue one is aligned with the world coordinate system because the blue box does not have a rotation specified, and all unspecified attributes have a default value (0, 0, 0 in this case). The true size of the boxes is twice the values specified in the xml as those are half the side lengths.
A 3D object is defined as a geom. It can be one of MuJoCo's built in shapes like box, sphere, cylinder, etc., or it can be a triangle mesh in *.stl or *.obj format. If a geom is defined straight in the worldbody elemet, it is a static object. Therefore, geoms are usually not used by themselves, but are attached to a body element, so that they can move around, have joints etc. For a body to be able to move, it needs to have at least one joint. The joint types are: free, ball, slide and hinge.

A **free joint** gives a body 6 degrees of freedom (it makes the object float). This joint type is only allowed in bodies that are direct children of the worldbody. The **ball** type creates a ball joint with three rotational degrees of freedom. The rotation is represented as a unit quaternion. The **slide** type creates a sliding or prismatic joint with one translational degree of freedom. The **hinge** type creates a hinge joint with one rotational degree of freedom. The rotation takes place around a specified axis through a specified position. This is the most common type of joint and is therefore the default. Most models contain only hinge and free joints.

### A body element that has a joint

```xml
<mujoco model="Example">

  <compiler angle="radian"/>
  <visual>
    <quality shadowsize="4096"/>
  </visual>

  <asset>
    <texture type="skybox" builtin="gradient" rgb1=".3 .5 .7" rgb2="0 0 0" width="512" height="512"/>
    <texture name="grid" type="2d" builtin="checker" width="512" height="512" rgb1=".1 .1 .1" rgb2=".2 .2 .2"/>
    <material name="grid" texture="grid" texrepeat="1 1" texuniform="true" reflectance=".05"/>
  </asset>

  <worldbody>
    <geom size="20 20 .05" type="plane" material="grid" condim="3"/>

    <light dir="0 -0.3 -1" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="1 1 15" cutoff="70"/>
    <light dir="-.2 1 -.4" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="2 -5 6" cutoff="70"/>
    
    <body name="pendulum" pos="0.0 0.0 1.2">
      <geom name="blueBox" type="box" size="0.5 0.3 0.5" pos="0 0 0" rgba="0.1 0.1 0.9 1.0" />
      <body pos="0.55 0.5 0.0">
        <geom name="arm" type="box" size="0.05 0.5 0.05" rgba="0.6 0.0 0.6 1.0" />
        <joint name="arm" type="hinge" axis="1 0 0" pos="0.0 -0.5 0.0" />
      </body>
    </body>

  </worldbody>

</mujoco>
```

If this xml is compiled and displayed, this should be seen:

![joint](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/3fc6237b-2c71-4951-8dac-f5f2b5cf7eb2)

The blue box geom is now part of the body element called pendulum. Inside it, there's another body element that contains a geom and a joint called arm. The joint is placed at one of the endpoints of the magenta geom. Therefore, the arm starts a pendulum motion due to gravity. The joint is a hinge type that can rotate about the x axis.


### Including another MJCF model
Multiple XML files can be used to build a single MJCF model. An XML file can be included in another by the following syntax:

```xml
<include file="scene_base.xml" />
```

This way, all the materials, textures, meshes, objects and other elements that can be reused can be separated in a different file.
In the case of this project, there is a base XML file (xml_models/scene.xml) that contains the AIMotionLab 3D model and a number of meshes, textures and materials. This file can be included in all the other generated XML files and it usually is.

It contains the following objects:

![tut01](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/2106bb99-04da-4b0c-a2e0-c58529ce2e92)


## Building the MuJoCo model of the Fleet1Tenth car

In this section, the components and the structure of the virtual Fleet1Tenth model are discussed.

A 3D mesh is not available for the car, so it is constructed out of MuJoCo's built in shapes. It needs a cylinder for each wheel, and some rectangular boxes for the chassis. The main body has a free joint to be able to move around in the world, an "inertial" property in which its mass and inertia can be specified and a "site" which will later be needed to attach sensors to the object. As a first step, the wheels are added:

```xml
<body name="virtfleet1tenth_0" pos="0 0 .052388" quat="1 0 0 0">
    <inertial pos="0 0 0" diaginertia=".05 .05 .08" mass="3.0" />
    <joint name="virtfleet1tenth_0" type="free" />
    <site name="virtfleet1tenth_0_cog" pos="0 0 0" />

    <body name="virtfleet1tenth_0_wheelfl" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelfl" type="cylinder" size=".052388 .022225"
            pos="0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
    <body name="virtfleet1tenth_0_wheelrl" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelrl" type="cylinder" size=".052388 .022225"
            pos="-0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
    <body name="virtfleet1tenth_0_wheelfr" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelfr" type="cylinder" size=".052388 .022225"
            pos="0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
    <body name="virtfleet1tenth_0_wheelrr" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelrr" type="cylinder" size=".052388 .022225"
            pos="-0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
</body>
```
In this XML snippet, the main body of the car contains 4 bodies, each of which contain a cylinder type geom. The material of the wheel is defined in the "scene_base.xml" base XML file, so for this snippet to compile, the base XML needs to be included as discussed in the previous section.
If displayed, it'd look like this, where the tiny sphere in the middle is the visual representation of the site:

<img src="https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/7aa4a5dc-e631-4a66-9268-79e41db34212" width="400" >

<br></br>

Next, let's add two rectangle boxes that represent the **chassis**. These do not need to be inside a separate body, since they do not move with respect to the car's coordinate frame:
```xml
<body name="virtfleet1tenth_0" pos="0 0 .052388" quat="1 0 0 0">
    <inertial pos="0 0 0" diaginertia=".05 .05 .08" mass="3.0" />
    <joint name="virtfleet1tenth_0" type="free" />
    <geom name="virtfleet1tenth_0_chassis_b" type="box" size=".10113 .1016 .02"
        pos="-.06 0 0" rgba="0.85 0.2 0.2 1.0" />
    <geom name="virtfleet1tenth_0_chassis_f" type="box" size=".06 .07 .02" pos=".10113 0 0"
        rgba="0.85 0.2 0.2 1.0" />
    <body name="virtfleet1tenth_0_wheelfl" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelfl" type="cylinder" size=".052388 .022225"
            pos="0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
    <body name="virtfleet1tenth_0_wheelrl" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelrl" type="cylinder" size=".052388 .022225"
            pos="-0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
    <body name="virtfleet1tenth_0_wheelfr" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelfr" type="cylinder" size=".052388 .022225"
            pos="0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
    <body name="virtfleet1tenth_0_wheelrr" quat="1 0 0 0">
        <geom name="virtfleet1tenth_0_wheelrr" type="cylinder" size=".052388 .022225"
            pos="-0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
    </body>
</body>
```
The model with the "chassis":

<img src="https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/f1083b40-072f-43dc-9b8a-91bbda3a2563">


### Adding joints to the model

For the wheels to be able to spin, a y-axis hinge joint needs to be added to each. The front wheels also get a hinge joint on the vertical axis (z) to make steering possible.
The XML code of the front left wheel:
```xml
<body name="virtfleet1tenth_0_wheelfl" >
    <joint name="virtfleet1tenth_0_wheelfl_steer" type="hinge" pos="0.16113 .10016 0"
        limited="true" frictionloss="0.2" damping="0.2" armature="0.001"
        range="-0.6 0.6" axis="0 0 1" />
    <joint name="virtfleet1tenth_0_wheelfl" type="hinge" pos="0.16113 .122385 0"
        axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
        limited="false" />
    <geom name="virtfleet1tenth_0_wheelfl" type="cylinder" size=".052388 .022225"
        pos="0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
</body>
```

A joint element can have attributes such as frictionloss, damping and armature. The frictionloss attribute means friction loss due to dry friction. This value is the same for all degrees of freedom created by this joint. Damping is simply a force linear in velocity and is applied in all degrees of freedom. Armature is the rotor inertia which is added to the diagonal of the inertia matrix in generalized coordinates. The XML reference of the MuJoCo documentation provides more details.

The joint responsible for rolling is at the same position as the geom (the position of the geom specifies the position of the center of it). The steer joint is a bit shifted to the inside because the real wheel rotates about a vertical axis at inner side of the wheel.


### Adding actuators to the model

Right now the car can roll if it is pushed but it's not capable of moving on its own. Therefore, actuators need to be added to the joints. Since the Fleet1Tenth car is a four-wheel drive car, it is modeled with an actuator at each wheel. The actuators that simulate the engine are four *motor* type MuJoCo actuators whose control input is a torque value. Each actuators input will be the same, as the torque is the same on each wheel because of the differential drive.

For steering, a position type actuator is added to each front wheel steer joint. The control input of these actuators is an angle in radians that determines how much the wheel should be tilted.

To add actuators, the <actuator> element of the XML tree needs to be used. Here, all the actuators can be specified, no matter which pbject they are attached to. In the case of the Fleet1Tenth the joint attribute of the specific actuator determines which joint the actuator acts on. The actuators of the Fleet1Tenth can be seen below:

```xml
<actuator>
    <motor name="virtfleet1tenth_0_wheelfl_actr" joint="virtfleet1tenth_0_wheelfl" />
    <motor name="virtfleet1tenth_0_wheelfr_actr" joint="virtfleet1tenth_0_wheelfr" />
    <motor name="virtfleet1tenth_0_wheelrl_actr" joint="virtfleet1tenth_0_wheelrl" />
    <motor name="virtfleet1tenth_0_wheelrr_actr" joint="virtfleet1tenth_0_wheelrr" />
    <position forcelimited="true" forcerange="-5 5" name="virtfleet1tenth_0_wheelfl_actr_steer"
        joint="virtfleet1tenth_0_wheelfl_steer" kp="15" />
    <position forcelimited="true" forcerange="-5 5" name="virtfleet1tenth_0_wheelfr_actr_steer"
        joint="virtfleet1tenth_0_wheelfr_steer" kp="15" />
</actuator>
```

### Adding sensors to the model

MuJoCo provides sensor modeling capabilities. There is a whole range of sensors that can be checked out in the [MuJoCo documentation](https://mujoco.readthedocs.io/en/stable/XMLreference.html?highlight=sensor#sensor). These include  accelerometer, gyroscope, velocimeter, magnetometer, position etc.. The Fleet1Tenth needs a gyroscope, a velocimeter, a position and an orientation sensor. The first two sensors are attached to a site which has to be specified inside the 3D object itself. The framepos and framequat sensors are also attached to the site, but they can also be attached to bodies, xbodies, geoms or camera. In case of the Fleet1Tenth the site is at the origin of its coordinate frame.

The sensors need to be added in the <sensor> element of the XML tree.

```xml
<sensor>
    <gyro site="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_gyro" />
    <velocimeter site="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_velocimeter" />
    <framepos objtype="site" objname="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_posimeter" />
    <framequat objtype="site" objname="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_orimeter" />
</sensor>
```

### Defining friction between two specific objects

The MuJoCo grouping element *contact* serves the purpose to create predefined geom pairs that will be checked for collision. Unlike dynamically generated pairs whose properties are inferred from the corresponding geom properties, the pairs created here specify all their properties explicitly or through defaults, and the properties of the individual geoms are not used. Anisotropic friction can only be created with this element.

For the Fleet1Tenth car, contact pairs are defined between wheel and floor.

```xml
<contact>
    <pair geom1="virtfleet1tenth_0_wheelfl" geom2="roundabout" condim="6"
         friction="2.5 2.5 .009 .0001 .0001" />
    <pair geom1="virtfleet1tenth_0_wheelfr" geom2="roundabout" condim="6"
        friction="2.5 2.5 .009 .0001 .0001" />
    <pair geom1="virtfleet1tenth_0_wheelrl" geom2="roundabout" condim="6"
        friction="2.5 2.5 .009 .0001 .0001" />
    <pair geom1="virtfleet1tenth_0_wheelrr" geom2="roundabout" condim="6"
        friction="2.5 2.5 .009 .0001 .0001" />
</contact>
```
The roundabout represents the floor, because even though it has a 3m x 3m texture, it is an infinite plane for collision detection purposes (as stated in the [MuJoCo docs](https://mujoco.readthedocs.io/en/latest/XMLreference.html?highlight=plane#body-geom)) and this is the topmost plane in the scene.

condim="6" means that the contact can oppose motion in all relative degrees of freedom between the two geoms. In particular it adds rolling friction, which can be used for example to stop a ball from rolling indefinitely on a plane. It can also be used to model rolling friction between tires and a road, and in general to stabilize contacts.


### The final Fleet1Tenth model

A scene containing one single Fleet1Tenth car:

```xml
<mujoco>
    <include file="scene_base.xml" />
    <worldbody>
        <body name="virtfleet1tenth_0" pos="0 0 .052388" quat="1 0 0 0">
            <inertial pos="0 0 0" diaginertia=".05 .05 .08" mass="3.0" />
            <joint name="virtfleet1tenth_0" type="free" />
            <site name="virtfleet1tenth_0_cog" pos="0 0 0" />
            <geom name="virtfleet1tenth_0_chassis_b" type="box" size=".10113 .1016 .02"
                pos="-.06 0 0" rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtfleet1tenth_0_chassis_f" type="box" size=".06 .07 .02" pos=".10113 0 0"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtfleet1tenth_0_front" type="box" size=".052388 .02 .02" pos=".2135 0 0"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtfleet1tenth_0_back" type="box" size=".052388 .02 .02" pos="-.2135 0 0"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtfleet1tenth_0_front_bumper" type="box" size=".005 .09 .02"
                pos=".265888 0 0.02" rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtfleet1tenth_0_back_bumper" type="box" size=".005 .08 .02"
                pos="-.265888 0 0.02" rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtfleet1tenth_0_number" type="cylinder" size=".01984 .03" pos=".12 0 .05"
                rgba="0.1 0.1 0.1 1.0" />
            <geom name="virtfleet1tenth_0_camera" type="box" size=".012 .06 0.02" pos=".18 0 .08" />
            <geom name="virtfleet1tenth_0_camera_holder" type="box" size=".012 .008 .02"
                pos=".18 0 .04" />
            <geom name="virtfleet1tenth_0_circuits" type="box" size=".08 .06 .03" pos="-.05 0 .05"
                rgba="0.85 0.2 0.2 1.0" />
            <geom name="virtfleet1tenth_0_antennal" type="box" size=".007 .004 .06"
                pos="-.16 -.01 .105" euler="0.2 0 0" rgba=".1 .1 .1 1.0" />
            <geom name="virtfleet1tenth_0_antennar" type="box" size=".007 .004 .06"
                pos="-.16 .01 .105" euler="-0.2 0 0" rgba=".1 .1 .1 1.0" />
            <geom name="virtfleet1tenth_0_antenna_holder" type="box" size=".008 .008 .02"
                pos="-.16 0 .04" rgba=".1 .1 .1 1.0" />
            <body name="virtfleet1tenth_0_wheelfl">
                <joint name="virtfleet1tenth_0_wheelfl_steer" type="hinge" pos="0.16113 .10016 0"
                    limited="true" frictionloss="0.2" damping="0.2" armature="0.001"
                    range="-0.6 0.6" axis="0 0 1" />
                <joint name="virtfleet1tenth_0_wheelfl" type="hinge" pos="0.16113 .122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="virtfleet1tenth_0_wheelfl" type="cylinder" size=".052388 .022225"
                    pos="0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="virtfleet1tenth_0_wheelrl">
                <joint name="virtfleet1tenth_0_wheelrl" type="hinge" pos="-0.16113 .122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="virtfleet1tenth_0_wheelrl" type="cylinder" size=".052388 .022225"
                    pos="-0.16113 .122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="virtfleet1tenth_0_wheelfr">
                <joint name="virtfleet1tenth_0_wheelfr_steer" type="hinge" pos="0.16113 -.10016 0"
                    limited="true" frictionloss="0.2" damping="0.2" armature="0.001"
                    range="-0.6 0.6" axis="0 0 1" />
                <joint name="virtfleet1tenth_0_wheelfr" type="hinge" pos="0.16113 -.122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="virtfleet1tenth_0_wheelfr" type="cylinder" size=".052388 .022225"
                    pos="0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
            <body name="virtfleet1tenth_0_wheelrr">
                <joint name="virtfleet1tenth_0_wheelrr" type="hinge" pos="-0.16113 -.122385 0"
                    axis="0 1 0" frictionloss="0.01" damping="0.00001" armature="0.05"
                    limited="false" />
                <geom name="virtfleet1tenth_0_wheelrr" type="cylinder" size=".052388 .022225"
                    pos="-0.16113 -.122385 0" mass="0.1" material="material_check" euler="1.571 0 0" />
            </body>
        </body>
    </worldbody>
    <contact>
        <pair geom1="virtfleet1tenth_0_wheelfl" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="virtfleet1tenth_0_wheelfr" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="virtfleet1tenth_0_wheelrl" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
        <pair geom1="virtfleet1tenth_0_wheelrr" geom2="roundabout" condim="6"
            friction="2.5 2.5 .009 .0001 .0001" />
    </contact>
    <actuator>
        <motor name="virtfleet1tenth_0_wheelfl_actr" joint="virtfleet1tenth_0_wheelfl" />
        <motor name="virtfleet1tenth_0_wheelfr_actr" joint="virtfleet1tenth_0_wheelfr" />
        <motor name="virtfleet1tenth_0_wheelrl_actr" joint="virtfleet1tenth_0_wheelrl" />
        <motor name="virtfleet1tenth_0_wheelrr_actr" joint="virtfleet1tenth_0_wheelrr" />
        <position forcelimited="true" forcerange="-5 5" name="virtfleet1tenth_0_wheelfl_actr_steer"
            joint="virtfleet1tenth_0_wheelfl_steer" kp="15" />
        <position forcelimited="true" forcerange="-5 5" name="virtfleet1tenth_0_wheelfr_actr_steer"
            joint="virtfleet1tenth_0_wheelfr_steer" kp="15" />
    </actuator>
    <sensor>
        <gyro site="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_gyro" />
        <velocimeter site="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_velocimeter" />
        <framepos objtype="site" objname="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_posimeter" />
        <framequat objtype="site" objname="virtfleet1tenth_0_cog" name="virtfleet1tenth_0_orimeter" />
    </sensor>
</mujoco>
```
Several more geoms were added to the model to imitate the parts of the car.
Visual representation:

![tut02](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/b160fbe4-836e-421a-b31f-6389bb1d2279)

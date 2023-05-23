This page only discusses information relevant to this project. For the complete documentation please go to [MuJoCo docs](https://mujoco.readthedocs.io/en/stable/overview.html#)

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
    <camera pos="2.867 -5.173 1.776" xyaxes="0.875 0.485 0.000 -0.139 0.252 0.958"/>
    <geom size="20 20 .05" type="plane" material="grid" condim="3"/>

    <light dir="0 -0.3 -1" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="1 1 15" cutoff="70"/>
    <light dir="-.2 1 -.4" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="2 -5 6" cutoff="70"/>
    
    <geom name="redBox" type="box" size="0.5 0.5 0.5" pos="1 1 1" rgba="0.9 0.1 0.1 1.0" euler="0.78 0 0.78" />l
    <geom name="blueBox" type="box" size="0.5 0.3 0.5" pos="1 -1.5 1" rgba="0.1 0.1 0.9 1.0" />

  </worldbody>

</mujoco>
```

The scene defined in the XML above contains a plane with the checkerboard pattern, two light sources, a skybox, and two boxes (3D rectangular shapes).

To see what it looks like, copy-paste the code into a text editor and save it as an .xml file. Run the script: scripts/load_and_display_scene.py. Press 'l' on the keyboard, and when the pop-up window appears, navigate to the xml file you just saved and open it. If everything goes well, this should appear in the window:


![Screenshot 2023-05-12 115020](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/4e960e19-8815-452a-8294-0be33f9619e0)

As can be seen, the red box is rotated and the blue one is aligned with the world coordinate system because the blue box does not have a rotation specified, and all unspecified attributes have a default value (0, 0, 0 in this case). The true size of the boxes is twice the values specified in the xml as those are half the side lengths.
A 3D object is defined as a geom. It can be one of MuJoCo's built in shapes like box, sphere, cylinder, etc., or it can be a triangle mesh in *.stl or *.obj format. Geoms are usually not used by themselves, but are attached to a body element, so that they can move around, have joints etc.

### The next example is a body element that has a joint

```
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
    <camera pos="2.867 -5.173 1.776" xyaxes="0.875 0.485 0.000 -0.139 0.252 0.958"/>
    <geom size="20 20 .05" type="plane" material="grid" condim="3"/>

    <light dir="0 -0.3 -1" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="1 1 15" cutoff="70"/>
    <light dir="-.2 1 -.4" diffuse=".9 .9 .9" specular="0.6 0.9 0.6" pos="2 -5 6" cutoff="70"/>
    
    <body name="pendulum" pos="0.0 0.0 1.2">
      <geom name="blueBox" type="box" size="0.5 0.3 0.5" pos="0 0 0" rgba="0.1 0.1 0.9 1.0" />
      <body pos="0.55 0.5 0.0">
        <geom name="arm" type="box" size="0.05 0.05 0.5" euler="1.571 0.0 0.0" rgba="0.6 0.0 0.6 1.0" />
        <joint name="arm" type="hinge" axis="1 0 0" pos="0.0 -0.5 0.0" />
      </body>
    </body>

  </worldbody>

</mujoco>
```

If this xml is compiled and displayed, this should be seen:
![joint](https://github.com/AIMotionLab-SZTAKI/Mujoco-Simulator/assets/8826953/3fc6237b-2c71-4951-8dac-f5f2b5cf7eb2)

The blue box geom is now part of the body element called pendulum. Inside it, there's another body element that contains a geom and a joint called arm. The arm geom is rotated by 90° about the x axis, and the joint is shifted to one of its endpoints. Therefore, the arm starts a pendulum motion due to gravity. The joint is a hinge type that can rotate about the x axis. The position of the joint is shifted on the y axis because of the 90° rotation.
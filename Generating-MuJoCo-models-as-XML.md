As mentioned in the overview, the user can create XML files by hand which is fine if the same model needs to be used many times with only minor modifications. However, when a complex model needs to be changed according to new needs, it is much more convenient to generate a new model programmatically every time before the simulation is run. This is doable because generating an XML file only takes a moment with the xml.etree.ElementTree package and if done correctly, it only requires a few lines of Python code.

In this section, the concept of creating an MJCF model as an XML file will be discussed.

## Organizing the XML generator code into a class

### 1. Create a class that initializes the xml.etree.ElementTree package in its constructor

Store a reference to every subelement that might be needed later. These are asset, worldbody, contact, actuator and sensor. Textures, materials, meshes etc. can be added in the asset element. Bodies, geoms can be added to the worldbody element. Friction between objects can be specified in the contact element. In the actuator element, actuators can be attached to objects. And finally, various sensors can be attached to objects in the sensor element.

```python
import xml.etree.ElementTree as ET

class XmlGenerator:

    def __init__(self, base_scene_filename):

        self.base_scene_filename = base_scene_filename
        
        self.root = ET.Element("mujoco")
        
        ET.SubElement(self.root, "include", file=base_scene_filename)

        self.asset = ET.SubElement(self.root, "asset")
        self.worldbody = ET.SubElement(self.root, "worldbody")
        self.contact = ET.SubElement(self.root, "contact")
        self.actuator = ET.SubElement(self.root, "actuator")
        self.sensor = ET.SubElement(self.root, "sensor")
```
This way, there's a reference to each subelement for later use.

### 2. Create a method within the class that saves the XML tree to a file

```python
    def save_xml(self, file_name):
        
        tree = ET.ElementTree(self.root)
        tree.write(file_name)
        print()
        print("[XmlGenerator] Scene xml file saved at: " + os.path.normpath(file_name))
```

After an instance of the class is initialized, the tree can already be saved to see what a template XML file looks like:

```python
import XmlGenerator # from wherever it is
xml_generator = XmlGenerator("base_scene.xml")
xml_generator.save_xml("empty.xml")
```
And the generated ```empty.xml``` looks like this:

```xml
<mujoco>
    <include file="base_scene.xml" />
    <asset />
    <worldbody />
    <contact />
    <actuator />
    <sensor />
</mujoco>
```

Asset, worldbody, contact, actuator and sensor are the subelements where other elements will be placed later. As can be seen, there's also an include subelement, where other XML files can be linked to the file that's to be generated. The included file must be a valid XML file and can contain predefined assets, settings, objects, etc. The file location is relative to the directory of the main MJCF file. So the ```base_scene.xml``` file should be in the same directory as the generated ```empty.xml```. If the file is not in the same directory, it should be prefixed with a relative path.

### 3. Writing methods within the class to generate particular objects

As a very simple example, here is a method that creates a "ball":

```python
    def add_ball(self, pos, size, color, name):

        body = ET.SubElement(self.worldbody, "body", name=name, pos=pos)

        ET.SubElement(body, "geom", type="sphere", size=size, rgba=color)
        ET.SubElement(body, "joint", type="free", name=name)
```

The method creates a body subelement in the worldbody element, plus a sphere type geom and a free joint within this body.

Here is a simple script that uses the new method:

```python
import XmlGenerator

xml_generator = XmlGenerator("base_scene.xml")

xml_generator.add_ball("0 0 1", "0.1", "0.3 0.4 0.5 1.0", "labda00")

xml_generator.save_xml("ball.xml")
```

And the ```ball.xml``` file that's been generated:

```xml
<mujoco>
    <include file="base_scene.xml" />
    <asset />
    <worldbody>
        <body name="labda00" pos="0 0 1">
            <geom type="sphere" size="0.1" rgba="0.3 0.4 0.5 1.0" />
            <joint type="free" name="labda00" />
        </body>
    </worldbody>
    <contact />
    <actuator />
    <sensor />
</mujoco>
```

In the framework, the [[SceneXmlGenerator|Scene Xml Generator Tutorial]] class follows this concept. To create more complex MuJoCo objects, the same rules can be followed.
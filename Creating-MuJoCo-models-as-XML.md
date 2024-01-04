As mentioned in the overview, the user can create XML files by hand which is fine if the same model needs to be used many times with only minor modifications. However, when a complex model needs to be changed according to new needs, it is much more convenient to generate a new model programmatically every time before the simulation is run. This is doable because generating an XML file only takes a moment with the xml.etree.ElementTree package and if done correctly, it only requires a few lines of Python code.

In this section, the concept of creating an MJCF model as an XML file will be discussed.

## Organizing the XML generator code into a class

#### 1. Create a class that initializes the xml.etree.ElementTree package in its constructor

```python
import xml.etree.ElementTree as ET

class SceneXmlGenerator:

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

#### 2. Create a method within the class that saves the XML tree to a file

```python
    def save_xml(self, file_name):
        
        tree = ET.ElementTree(self.root)
        tree.write(file_name)
        print()
        print("[SceneXmlGenerator] Scene xml file saved at: " + os.path.normpath(file_name))
```

After an instance of the class is initialized, the tree can already be saved to see what an initialized XML file looks like:

```python
import SceneXmlGenerator # from wherever it is (in the framework, it is in aiml_virtual.xml_generator)
scene = SceneXmlGenerator("base_scene.xml")
scene.save_xml("empty.xml")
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


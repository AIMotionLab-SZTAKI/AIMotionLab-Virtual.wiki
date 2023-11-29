As mentioned in the overview, the user can create XML files by hand which is fine if the same model needs to be used many times with only minor modifications. However, when a complex model needs to be changed according to new needs, it is much more convenient to generate a new model programmatically every time before the simulation is run. This is doable because generating an XML file only takes a moment with the xml.etree.ElementTree package and if done correctly, it only requires a few lines of Python code.

In this section, the concept of creating an MJCF model as an XML file will be discussed.


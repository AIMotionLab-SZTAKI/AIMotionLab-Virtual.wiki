This page discusses how to put together a scenario in which a drone avoids radars placed on mountains.

# The model of the mountain terrain

MuJoCo provides tools to handle terrain models in height field format. A height field is a rectangular grid of elevation data loaded from either PNG or binary files. The compiler normalizes the data to the range [0-1]. The actual spatial extent of the height field is then determined by the size parameters of the referencing geom in which the height field is loaded. To make the model realistic, a texture of the same rectangular shape can be placed on the height field. An example of a height field and its texture can be seen below:

![hfield_and_texture](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/8765f896-8d32-41c0-83dc-c0d879e83255)

This model was generated using a program called [World Machine](https://www.world-machine.com/) by following [this tutorial](https://www.world-machine.com/content/index/how/WMFeature1.mp4). The project file can be found on nextcloud [here](https://nextcloud.sztaki.hu/f/1329391).

In the MuJoCo environment, it looks like this:

![terrain](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/da6335a8-a05d-408d-918a-d668b0f42392)


# The radar model

To visualize the space that the radars "see", 3D shapes like the following are generated:

![radar](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/2382c0df-8fd5-41f8-874b-1ee6af8df067)

To achieve this, a 2D teardrop shape is rotated by 360° about the vertical axis and an stl file is generated from the resulting vertices. [[This page|Radar field]] documents the steps of the 3D model generation.

When a model is created, the user can add multiple radars to it. SceneXmlGenerator implements the functionality to add radars to a model. The collision for radars is turned off, so that drones can pass through them. The code that checks whether a drone is inside the radar field has to be put in the infinite loop of the simulator, because it is not the simulator's responsibility. A Radar class has been written that takes care of all this, so the user  only has to call methods on this class.




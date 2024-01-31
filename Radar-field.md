The shape of the radar field is generated using the following equation:

$$z = a \cdot sin\left(cos^{-1}\left(\frac{a - x}{a}\right)\right) \cdot \left(sin\left(\frac{cos^{-1}\left(\frac{a - x}{a}\right)}{2}\right)\right)^n$$

where

$$ 0 \leq x \leq 2 \cdot a $$

If $a = 20$ and $n = 1.5$, the curve looks like in the plot below:

![half_tear_drop](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/9f0a9363-e111-4fe0-8381-d1dd5ef5bf78)

The parameter $a$ determines both the length and the height of the curve, while $n$ determines the shape of it. The greater $n$ is, the more concave the shape will be.

The curve is then mirrored about the x axis with the following result:

![full_teardrop](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/ed28dabe-315d-43fe-8e15-970749cd280f)


Finally, the teardrop shape is rotated about the vertical axis by 360° to get the following 3D model:


![radar_field3D](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/2de3c619-6baf-4072-a99e-1ba0f11d8448)


The teardrop shape can also be tilted before the rotation to imitate the lobe of a real radar:

![full_tear_drop_tilted](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/3b626b5a-dc6f-470b-9d7a-f2bee07925af)

And the z values can be scaled before the tilt to squash the shape:

![full_teardrop_tilted_scaled](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/assets/8826953/4c5b6226-ca0a-4ad7-ad80-078597242638)

### Radar class

To store the parameters of the radar field, a class has been created. Additionally, it contains methods to check whether a point is inside the 3D volume or not.

The class can be found [here](https://github.com/AIMotionLab-SZTAKI/AIMotionLab-Virtual/blob/main/aiml_virtual/object/radar.py).
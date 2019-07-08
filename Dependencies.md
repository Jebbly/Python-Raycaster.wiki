# Dependencies

## [PyGame v1.9.6](https://www.pygame.org/docs/)
PyGame is a Python library that wraps the [SDL (Simple DirectMedia Layer) library](https://en.wikipedia.org/wiki/Simple_DirectMedia_Layer), and is used to create 2D Games.

PyGame is mainly used to get user input for controlling the camera and to display the calculated wall pixel slices. For more detail on how slices are calculated, refer to either the [raycasting page](https://github.com/Jebbly/PyCaster/wiki/Raycasting-Process) or the [floorcasting page](https://github.com/Jebbly/PyCaster/wiki/Floorcasting-Process).

## [Pillow v6.1.0](https://pillow.readthedocs.io/en/stable/)
Pillow is a fork of [PIL (Python Imaging Library) ](https://en.wikipedia.org/wiki/Python_Imaging_Library), which is used for image manipulation.

PyCaster uses Pillow's provided Image and ImageEnhancer modules. Pillow is used to load the provided textures and to adjust the brightness relative to distance. For more detail on how this works, refer to the [texturing page](https://github.com/Jebbly/PyCaster/wiki/Texturing-Process).
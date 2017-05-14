Once we have all kinds of textures, we can consider how to map those textures onto real objects in the scene. In the class, we mainly discussed 2 ways of mapping a texture to an object: 2D texture and solid (3D) texture. Among the 3 textures we generated, namely marble, cloud and fire, marble is the most commonly seen one. It does not make too much sense if we consider 2D texture mapping here since it would be like "wrap"  a piece of paper with marble texture on it to an object, which is not realistic. Therefore, here we consider solid texture mapping, which means that the final result would be like "carving" the object from the material. This is the most realistic way to render a marble object.

# Texture Mapping Method

In this part, we introduce our own method for texture mapping. In our project, all the textures are generated procedurally. Therefore, we can consider mapping the texture by generating it on the object. This method can be implemented directly on the original ray tracer project. 

For each ray emitting from the camera, we can add an additional structure to the ray object as:

    ray {
      ...
      struct textureParameter {
        ...       // other parameters needed generating texture
        double x, // example parameter: coordinates on the screen
        double y,
        ...       // other control parameters
      };
      ...
    }

Since the approach we adopt in the ray tracer is a recursive approach, we also add other control parameters to the ray object to make sure that the texture parameters are consistent with the recursive depth.

By this method, upon every intersection, we compute the texture on that intersection and store it in the data structure of `TextureMap` and then follow the ray tracing routine and render the final image.

# Texture Mapping Artifacts

In this part, we show the artifact rendered by our texture mapping approach.

<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_dragon.bmp" width="500">

_Figure 1. Marble Dragon_






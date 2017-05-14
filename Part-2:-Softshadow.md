# Layered Attenuation Maps
In this part, we implemented the Layered Attenuation Maps method proposed by Agrawala, et al  for soft shadow rendering. This method renders soft shadow by approximating the effect of area light. It can be divided into two stages: precomputation and rendering.

## Precomputation
When the scene is loaded, we select sample a set of point light from the area light(usually at boundaries or vertices) and render a depth map from each selected sample.  For each rendered depth image, we warp it to the view from the area light's center. After this finishes, each pixel in the center's view has a number of depths, and we construct the layer map as follows:

We initialize the layer map at a pixel to be empty. For each depth, if it already exists in the map(with tolerance to small error), we increment its count, otherwise we add it to the map with a count of one. 

## Rendering
When rendering a scene, we run raytracing as normal to obtain a color for every pixel. After raytracing has been completed, for each pixel, we warp it onto the view from the center of area's light just like before. Then we count the ratio of depths at this pixel's layer map that matches the depth returned from raytracing, and multiply the color with this ratio to obtain the final color.

# Illustrative Examples
Below is a picture rendered with a single point light.

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/hardshadow)

This is the same scene rendered using the Layered Attenuation Maps method to approximate Area Lights. It's obvious that the results now look much more realistic.

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/softshadow)


# Discussion
This method has a few advantages. First of all, it induces little time cost at rendering and is independent of the scene structure complexity, thus allowing interactive rendering rate. Also, since area lights are far away from the scene being rendered in most cases, the depth and visibility of the same point in the scene changes very little between neighboring light samples. Hence the size of layered attenuation map grows less than linearly with the number of light samples in practice. 

One disadvantage of this method is that the same sample of lights are used for all the rendering, which can lead to aliasing effect. 




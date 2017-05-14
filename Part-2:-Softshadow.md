# Layered Attenuation Maps
In this part, we implemented the Layered Attenuation Maps method for soft shadow rendering. This method renders soft shadow by approximating the effect of area light. It can be divided into two stages: precomputation and rendering.

## Precomputation
When the scene is loaded, we select sample a set of point light from the area light(usually at boundaries or vertices) and render a depth map from each selected sample.  For each rendered depth image, we warp it to the view from the area light's center. After this finishes, each pixel in the center's view has a number of depths, and we construct the attenuation map
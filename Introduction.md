# A More Realistic Ray Tracer with Distribution Ray Tracing and Texture Mapping

By Dongguang You and Yiming Pang

In the course project of ray tracer, we implemented a basic version of ray tracing based on the Phong shading model. Although viable, it is still far away from realistic. Hence, in this project, we add more extensions for the original ray tracer to make a more realistic rendering result. The extensions are essentially 2 parts: the first one is a new model of bidirectional reflectance distribution function (BRDF) based on the paper "Measuring and Modeling Anisotropic Reflection" by Gregory Ward, we also try to do distribution ray tracing on area light to simulate soft shadows; the second extension is to add texture mapping to several geometry primitives and procedurally generate textures based on the paper of "An Image Synthesizer" by Ken Perlin.

We also show several artifacts to show the rendering results based on these extensions.
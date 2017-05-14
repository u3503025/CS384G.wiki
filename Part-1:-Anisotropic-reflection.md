# Ward's BRDF

In this part, we implemented Ward's anisotropic Bidirectional Reflectance Distribution function(BRDF). As compared to Phong's BRDF, this model is much more physically valid. It has two additional advantages. First of all, this method is simple and very easy to implement. Second of all, all of the adjustable parameters have physical meanings, such that users can estimate the appropriate parameter values for a given material instead of having to measure them. 

Below is the coordinate system included in Ward' s paper. This system specifies a set of symbols used in their BRDF such as half vector and azimuthal angle.

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/coordinates1.png)
![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/coordinates2.png)

Below is the approximation of Ward's BRDF from Ward's paper that we implemented.

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/BRDF.png)

# Illustrative Examples
We present two examples of Ward's model, simulating Brushed Aluminum surface and Rolled Brass surface respectively. We also show the results rendered using Phong's BRDF for comparison.

## Brushed Aluminum
Our implementation(Ward's model):

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/BrushedAluminum)

Phong's model:

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/Phong_BrushedAluminum)

## Rolled Brass
Our implementation(Ward's model):

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/RolledBrass)

Phong's model:

![](https://github.com/u3503025/CS384G/blob/master/384P1/artifact_folder/Phong_rolledBrass)



As can be observed in the examples above, our implementation of Ward's model can better simulate the material property of metals and hence looks more realistic.

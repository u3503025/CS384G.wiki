# Perlin Noise

It is quite intuitive for us to consider using some random noise to simulate all kinds of textures. However, most random functions provided in the math libraries cannot satisfy this requirement very well. The reason behind this is that all those random results are not "smooth" enough, so our goal here is to find a function to generate some noise, which changes smoothly in some dimension and use it to simulate the texture. In this project, we adopted Perlin's method in 1985, which is also called the "Perlin Noise".

We will not dive into the technical details of Perlin noise since the underlying math is not the focus of this project. The basic idea of Perlin noise is to first create a seeded random number series and then apply an interpolation on these number series between the terms. The way of "filling in" the gap depends on your own choice of function. Once nice property of Perlin noise is that it can be scaled to any number of dimensions. In this project, we mainly use it in a 2-d space since we are generating 2-d texture. In such a setting, the function takes a 2-d vector (usually a position vector) as the input and output a random number in the range of (0, 1). 

# Marble Texture: An Example of a Solid Texture

A good application for Perlin noise is to generate the marble texture. We observe that marble texture usually consists of heterogeneous layers. The intuitive thought would be to first generate some "layers" on the background and then add "turbulence" based on Perlin noise to simulate the texture properties of marble.

To generate the unperturbed layers, we can simply model is by a color-filtered sine wave:

    def function unperturbed_marble (vec2d position)
      x = position[0]
      return color * sin(x)

The result of "unperturbed" marble is shown in Figure 1.

![Unperturbed Marble](https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_no_turbulence.bmp | width = "100")
 
 _Figure 1: The rendering result for "unperturbed" marble_ 

# Other Examples

## Cloud

## Fire
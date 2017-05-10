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

<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_no_turbulence.bmp" width="250">
 
 _Figure 1: The rendering result for "unperturbed" marble_ 

This is definitely not the resulting marble texture we desire. To better simulate the marble, we have to add turbulence to those stripes. Therefore we define the turbulence function:

    def turbulence (vec2d position, float pixelSize)
      x = 0.0, scale = pixelSize
      while (scale > 1.0) {
        x += abs (PerlinNoise2d(pos / scale) * scale)
        scale /= 2
      }
      return x

To add this turbulence to the original function, we have:
    x = sin((pos[1] + turbulencePower * turbulence(pos, pixelSize)) * freq * PI);

By changing the parameter of `turbulencePower` and `freq` we can adjust the level of turbulence and the density of those stripes. Here we fix the `freq` parameter and increase the level of turbulence and we have the results in Figure 2.


|<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_1_turbulence.bmp" width = "250">|<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_2_turbulence.bmp" width="250">|<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_3_turbulence.bmp" width = "250">|<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_5_turbulence.bmp" width = "250">|
|:---:|:---:|:---:|:---:|
|`turbulencePower=1`|`turbulencePower=2`|`turbulencePower=4`|`turbulencePower=8`|


_Figure 2: The rendering result for different levels of turbulence_

As we can see, setting `turbulencePower` as 4 can generate the most realistic marble texture, at least from our point of view. We can apply map this texture to the dragon and we can get a fine looking of a realistic marble dragon.

<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/marble_dragon.bmp" width = "250">

_Figure 3: Marble Dragon_

# Other Examples

## Cloud

Once we have the noise function, we have the key to many other fabulous visual effects. For instance, in HSL color, we can fix the hue to be the color blue and saturation to a certain scale, then adjust the lightness with Perlin noise so the final result varies from light blue to white. Now we can have the visual effect of cloud in the sky. We map this cloud texture to a sphere which is shown in Figure 4.

<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/sphere_cloud.bmp" width = "250">

_Figure 4: Cloud on a Sphere_

## Fire

Another more realistic visual effect is fire. This one is similar with the marble texture. To generate marble texture, we generate the color stripes by the `sin` function. Here, instead of stripes, we generate dots, which means that the value inside the `sin` function contain both x dimension and y dimension. Then we add turbulence to these dots and apply the result to the hue value in HSL to make it vary from bright yellow to red.

A fire ball makes more sense now.

<img src="https://github.com/u3503025/CS384G/blob/master/384P1/texture_mapping/fire_ball.bmp" width = "250">

_Figure 5: Fire Ball_
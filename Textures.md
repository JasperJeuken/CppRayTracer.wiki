This page contains information regarding the various textures supported by the ray tracing engine.

Textures are used to create materials, which are used to define the properties of a surface. For more information about materials, see the page on [materials](https://github.com/JasperJeuken/CppRayTracer/wiki/Materials).

Here are links to sections for the different texture types:
- [Solid Color](#solid-color)
- [Image](#image)
- [Checker](#checker)
- [Noise](#noise)
- [Gradient](#gradient)

# Solid Color

| Red | Green | Blue |
|:---:|:---:|:---:|
| <img src="https://i.imgur.com/wGicT1r.jpg" width=100%> | <img src="https://i.imgur.com/loPeK1E.jpg" width=100%> | <img src="https://i.imgur.com/YJVc09S.jpg" width=100%> |

A solid color texture is a texture that returns a single color. This is the most basic texture type, and is used to represent a solid color.

Create a solid color texture using the `create_solid_color_texture` function. This function takes a single parameter, which is the color of the texture.

```cpp
auto texture = create_solid_color_texture(color(0.5, 0.5, 0.5));
```

# Image

| Earth | Wood |
|:---:|:---:|
| <img src="https://i.imgur.com/xtU1yJ7.jpg" width=100%> | <img src="https://i.imgur.com/CMhjJ5g.jpg" width=100%> |

An image texture is a texture that returns a color based on the color of a pixel in an image. This texture type is used to represent images.

Create an image texture using the `create_image_texture` function. This function takes a single parameter, which is the path to the image file.

```cpp
auto texture = create_image_texture("earth.jpg");

auto texture = create_image_texture("wood.jpg");
```

# Checker

| Colors | Resized |
|:---:|:---:|
| <img src="https://i.imgur.com/Heb4g7l.jpg" width=100%> | <img src="https://i.imgur.com/AKQWGcR.jpg" width=100%> |

A checker texture is a texture that returns a color based on the position of a point in space. This texture type is used to represent a checker pattern.

Create a checker texture using the `create_checker_texture` function. This function takes two parameters, which are either two colors, or two textures. A third optional parameter is the size of the squares in the checker pattern.

```cpp
// Using two colors
auto texture = create_checker_texture(color(0.5, 0.5, 0.5), color(0.2, 0.2, 0.2));

// Using two images
auto even = create_image_texture("wood.jpg");
auto odd = create_image_texture("earth.jpg");
auto texture = create_checker_texture(even, odd);

// Using two colors, with a size of 5.0
auto texture = create_checker_texture(color(0.5, 0.5, 0.5), color(0.2, 0.2, 0.2), 5.0);
```

# Noise

| Noise | Large Noise |
|:---:|:---:|
| <img src="https://i.imgur.com/HUwvLbH.jpg" width=100%> | <img src="https://i.imgur.com/7dBaFJi.jpg" width=100%> |

A noise texture is a texture that returns a color based on the position of a point in space, using Perlin noise. This texture type is used to represent a noise pattern.

Create a noise texture using the `create_noise_texture` function. This function takes one optional parameter, which is the scale of the noise.

```cpp
auto texture = create_noise_texture(0.1);
```

# Gradient

| Gradient | Different direction | Different limits |
|:---:|:---:|:---:|
| <img src="https://i.imgur.com/AXXexeH.jpg" width=100%> | <img src="https://i.imgur.com/ivvRP69.jpg" width=100%> | <img src="https://i.imgur.com/yKI2tZg.jpg" width=100%> |

A gradient texture is a texture that returns a color based on the position of a point in space, using a linear gradient. This texture type is used to represent a gradient.

Create a gradient texture using the `create_gradient_texture` function. This function takes two parameters, which are the start and end colors of the gradient. Additionally, you can optionally specify the origin, and direction of the gradient, and the limit (falloff) of the gradient.

```cpp
auto texture = create_gradient_texture(color(0.5, 0.5, 0.5), color(0.2, 0.2, 0.2));

auto texture = create_gradient_texture(color(0.5, 0.5, 0.5), color(0.2, 0.2, 0.2), point3(0, 0, 0), vec3(0, 1, 0), 0.5);
```
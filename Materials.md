This page contains information regarding the various materials supported by the ray tracing engine.

Here are links to sections for the different material types:
- [Lambertian](#lambertian)
- [Metal](#metal)
- [Dielectric](#dielectric)
- [Diffuse Light](#diffuse-light)
- [Isotropic](#isotropic)

Some materials can use textures to define their properties. Learn more about textures [here](https://github.com/JasperJeuken/CppRayTracer/wiki/Textures).

# Lambertian
| Solid color | Perlin noise | Image |
|:---:|:---:|:---:|
| <img src="https://i.imgur.com/4ZTIIkU.jpg" width=100%> | <img src="https://i.imgur.com/521umj1.jpg" width=100%> | <img src="https://i.imgur.com/v78Ufwq.jpg" width=100%> |

A Lambertian material is a material that reflects light equally in all directions. This is the most basic material type, and is used to represent a diffuse surface.

Create a Lambertian material using the `create_lambertian_material` function. This function takes a single parameter, which is either a color (will be converted to a `solid_color` texture), or a texture.

```cpp
// Create a Lambertian material with a solid color
auto material = sc.create_lambertian_material(color(0.5, 0.5, 0.5));

// Create a Lambertian material with a perlin noise texture
auto material = sc.create_lambertian_material(sc.create_perlin_noise_texture());

// Create a Lambertian material with an image texture
auto material = sc.create_lambertian_material(sc.create_image_texture("path/to/image.jpg"));
```

# Metal

| Perfectly shiny | Fuzziness = 0.5 | Roughness map |
|:---:|:---:|:---:|
| <img src="https://i.imgur.com/WDdlDVr.jpg" width=100%> | <img src="https://i.imgur.com/A2tBaCY.jpg" width=100%> | <img src="https://i.imgur.com/MuyGXKW.jpg" width=100%> |

A metal material is a material that reflects light in a specific direction. This is used to represent a shiny surface.

Create a metal material using the `create_metal_material` function. This function takes two parameters, the first is the color of the material, and the second is the fuzziness of the material. The fuzziness is a value between 0 and 1, where 0 is a perfectly shiny surface, and 1 is a completely diffuse surface.

```cpp
// Create a metal material
auto material = sc.create_metal_material(color(0.5, 0.5, 0.5), 0.5);
```

A roughness map can be used to define the fuzziness of the material based on an image. This is done by supplying a filename to the `create_metal_material` function instead of a fuzziness value.

```cpp
// Create a metal material with a roughness map
auto material = sc.create_metal_material(color(0.5, 0.5, 0.5), "path/to/roughness_map.jpg");
```

# Dielectric

| Refraction index = 1.5 | Refraction index = 1.33 | Refraction index = 1.1 |
|:---:|:---:|:---:|
| <img src="https://i.imgur.com/kltzvuI.jpg" width=100%> | <img src="https://i.imgur.com/uvpwp5N.jpg" width=100%> | <img src="https://i.imgur.com/InF2mfC.jpg" width=100%> |

A dielectric material is a material that refracts light. This is used to represent a transparent surface.

Create a dielectric material using the `create_dielectric_material` function. This function takes a single parameter, which is the refraction index of the material.

```cpp
// Create a dielectric material
auto material = sc.create_dielectric_material(1.5);
```

# Diffuse Light

| Solid color | Image | Image, strength = 4 |
|:---:|:---:|:---:|
| <img src="https://i.imgur.com/WLQbyXz.jpg" width=100%> | <img src="https://i.imgur.com/Cp6p2Zh.jpg" width=100%> | <img src="https://i.imgur.com/AjlPccf.jpg" width=100%> |

A diffuse light material is a material that emits light. This is used to represent a light source.

Create a diffuse light material using the `create_diffuse_light_material` function. This function takes a single parameter, which is either a color (will be converted to a `solid_color` texture), or a texture.

```cpp
// Create a diffuse light material with a solid color
auto material = sc.create_diffuse_light_material(color(0.5, 0.5, 0.5));

// Create a diffuse light material with an image texture
auto material = sc.create_diffuse_light_material(sc.create_image_texture("path/to/image.jpg"));
```

The strength of the light can be adjusting using an optional second parameter. This parameter is a multiplier for the light emitted by the material.

```cpp
// Create a diffuse light material with a solid color, strength of 4
auto material = sc.create_diffuse_light_material(color(0.5, 0.5, 0.5), 4);

// Create a diffuse light material with an image texture, strength of 4
auto material = sc.create_diffuse_light_material(sc.create_image_texture("path/to/image.jpg"), 4);
```

Note that the strength of the light can also be adjusted by changing the brightness of the color of the light. The values in the color vector can exceed 1, which will make the light brighter.

# Isotropic

| Solid color | Image |
|:---:|:---:|
| <img src="https://i.imgur.com/Efs3pXT.jpg" width=100%> | <img src="https://i.imgur.com/nneweSb.jpg" width=100%> |

An isotropic material is a material that reflects light equally in all directions, and also scatters light in all directions. This is used to represent a diffuse surface that also scatters light.

Create an isotropic material using the `create_isotropic_material` function. This function takes a single parameter, which is a texture.

```cpp
// Create an isotropic material with a solid color
auto material = sc.create_isotropic_material(sc.create_solid_color_texture(color(0.5, 0.5, 0.5)));

// Create an isotropic material with an image texture
auto material = sc.create_isotropic_material(sc.create_image_texture("path/to/image.jpg"));
```

Note that the material is used in the context of a volume, and not a surface. This means that the material will be used to scatter light in the volume, and not on the surface of the volume. This is useful for simulating fog, or smoke, and is therefore used inside of the `constant_medium` object.

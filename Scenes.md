This page contains information regarding the creation of a scene using the `scene` object.

This object holds information about the scene, such as camera type and placement, the environment, render settings, and the objects in the scene. This makes rendering convenient, since, once a scene is created, it can be rendered to an image buffer using the `render` function.

# Starting a scene
To start a scene, create an instance of the `scene` object. This object takes an aspect ratio (double) as an argument, which is used to calculate the image width and height. The aspect ratio is the ratio between the width and height of the image. For example, an aspect ratio of 16:9 means that the width is 16 times the height.

If not provided, the aspect ratio is 1.0 by default, which means that the image is square.

```c++
scene sc(); // Create a scene with an aspect ratio of 1.0 (square)
    or
scene sc(16.0 / 9.0); // Create a scene with an aspect ratio of 16:9
```

# Creating the camera
The camera is used to render the scene. There are two types of cameras: `perspective` and `orthographic`. The `perspective` camera is the default camera, and is used to render a scene as if it was seen through a camera lens. The `orthographic` camera is used to render a scene as if it was seen from a bird's eye view.

## Perspective camera
To create a perspective camera, use the `set_camera` function. This function takes three arguments: `lookfrom`, `lookat`, and `vfov`. The `lookfrom` argument specifies the position of the camera, and the `lookat` argument specifies the target of the camera. The `vfov` argument specifies the vertical field-of-view of the camera, in degrees.

```c++
// Create a perspective camera
point3 lookfrom(0, 0, -5); // Camera position (x, y, z)
point3 lookat(0, 0, 0); // Camera target (x, y, z)
double vfov = 30.0; // Vertical field-of-view (degrees)
sc.set_camera(lookfrom, lookat, vfov);
```

There are also some additional parameters that can be set for the camera. These are:

 - **Aperture (double)**: The aperture of the camera. This is used to create a depth-of-field effect. The default value is 0.0, which means that the camera has no aperture.
 - **Focus distance (double)**: The distance between the camera and the plane that should be in focus. The default value is 1.0 (world units).
 - **Time 0 (double)**: The start time of the camera. This is used to create a motion blur effect. The default value is 0.0.
 - **Time 1 (double)**: The end time of the camera. This is used to create a motion blur effect. The default value is 0.0.
 - **Up vector (vec3)**: The up vector of the camera. The default value is `vec3(0, 1, 0)`. This is used to rotate the camera.

## Orthographic camera
To create an orthographic camera, use the `set_orthographic_camera` function. This function takes three arguments: `lookfrom`, `lookat`, and `size`. The `lookfrom` argument specifies the position of the camera, and the `lookat` argument specifies the target of the camera. The `size` argument specifies the size of the camera, in world units.

```c++
// Create an orthographic camera
point3 lookfrom(0, 0, -5); // Camera position (x, y, z)
point3 lookat(0, 0, 0); // Camera target (x, y, z)
double size = 1.0; // Size of the camera (world units)
sc.set_orthographic_camera(lookfrom, lookat, size);
```

There are also some additional parameters that can be set for the camera. These are:

 - **Time 0 (double)**: The start time of the camera. This is used to create a motion blur effect. The default value is 0.0.
 - **Time 1 (double)**: The end time of the camera. This is used to create a motion blur effect. The default value is 0.0.
 - **Up vector (vec3)**: The up vector of the camera. The default value is `vec3(0, 1, 0)`. This is used to rotate the camera.

# Creating the environment
The environment is used to create a background for the scene. Any texture can be used as an environment. The environment is rendered behind all objects in the scene. There are several options for setting the environment. 

## Solid color
The first option is to set the environment to a solid color. To set the environment to a solid color, use the `set_environment` function. This function takes a `color` as an argument.

```c++
// Create a solid color environment
sc.set_environment(color(0.5, 0.5, 0.5)); // Set the environment to a solid color (r, g, b)
```

## Sky gradient
The second option is to set the environment to a white-blue gradient that resembles a blue sky. To set the environment to a sky gradient, use the `set_sky_environment` function.

```c++
// Create a sky environment
sc.set_sky_environment(); // Set the environment to a sky gradient
```

## Any texture
The final option is to supply a texture to the environment (learn more about how to create a texture [here](https://github.com/JasperJeuken/CppRayTracer/wiki/Textures)).

```c++
// Create a texture
auto texture = sc.create_image_texture("your_image.png"); // Create a texture from an image

// Set the environment
sc.set_environment(texture); // Use the texture as the environment
```

# Creating the objects
There are a number of objects that can be added to the scene. First is a short showcase of the available objects. Afterwards, a more detailed explanation of each object is given, and how to add them to the scene. Note that any rotation and translation of these objects is also possible.

Note that in this section, we are assuming that you have already created a material for the object. If you haven't, you can learn how to create a material [here](https://github.com/JasperJeuken/CppRayTracer/wiki/Materials).

## Showcase

| Sphere | Plane | Triangle |
|:------:|:-----:|:--------:|
| Defined by center point and radius | Axis-aligned plane, defined by min. and max. coordinates | Defined by three points |
| <img src="https://i.imgur.com/b52mXZx.jpg" style="width=30%"> | <img src="https://i.imgur.com/KhyFFTX.jpg" style="width=30%"> | <img src="https://i.imgur.com/CwikdFi.jpg" style="width=30%"> |

| Box | Cylinder | Torus |
|:---:|:--------:|:-----:|
| Defined by two corner points | Defined by radius and height | Defined by major radius and tube radius |
| <img src="https://i.imgur.com/fnaNa8v.jpg" style="width=30%"> | <img src="https://i.imgur.com/KzD1zJf.jpg" style="width=30%"> | <img src="https://i.imgur.com/djv97so.jpg" style="width=30%"> |

| Disk | Constant medium | Model |
|:----:|:---------------:|:-----:|
| Defined by center point, normal, and radius | Defined by a bounding object and density | Defined by a model file |
| <img src="https://i.imgur.com/aJBq1L1.jpg" style="width=30%"> | <img src="https://i.imgur.com/i2w34WJ.jpg" style="width=30%"> | <img src="https://i.imgur.com/33sboYg.jpg" style="width=30%"> |

## Adding an object to the scene
To add an object to the scene, use the `add_<object_name>` function. This function takes a number of arguments, depending on the object. 

For example, to add a sphere to the scene, use the `add_sphere` function. This function takes three arguments: `center`, `radius`, and `material`. The first two arguments are the center point and radius of the sphere. The third argument is the material of the sphere.

The last argument is always the material of the object. The arguments before the material are specific to the object. The following `object_name` values are supported, and their arguments are listed below:

<table>
    <tbody>
        <tr>
            <th>Object name</th>
            <th>Arguments</th>
        </tr>
        <tr>
            <td><code>sphere</code></td>
            <td><ul><li><code>center</code></li><li><code>radius</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>xy_rect</code></td>
            <td><ul><li><code>x_min</code></li><li><code>x_max</code></li><li><code>y_min</code></li><li><code>y_max</code></li><li><code>z</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>xz_rect</code></td>
            <td><ul><li><code>x_min</code></li><li><code>x_max</code></li><li><code>z_min</code></li><li><code>z_max</code></li><li><code>y</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>yz_rect</code></td>
            <td><ul><li><code>y_min</code></li><li><code>y_max</code></li><li><code>z_min</code></li><li><code>z_max</code></li><li><code>x</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>triangle</code></td>
            <td><ul><li><code>point0</code></li><li><code>point1</code></li><li><code>point2</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>box</code></td>
            <td><ul><li><code>point0</code></li><li><code>point1</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>cylinder</code></td>
            <td><ul><li><code>radius</code></li><li><code>length</code></li><li><code>center</code> (optional)</li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>torus</code></td>
            <td><ul><li><code>major_radius</code></li><li><code>minor_radius</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>disk</code></td>
            <td><ul><li><code>center</code></li><li><code>normal</code></li><li><code>right</code> (optional)</li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>constant_medium</code></td>
            <td><ul><li><code>boundary_object</code></li><li><code>density</code></li><li><code>material</code></li></ul></td>
        </tr>
        <tr>
            <td><code>model</code></td>
            <td><ul><li><code>filename</code></li><li><code>material</code></li><li><code>scale</code> (optional)</li></ul></td>
        </tr>
    </tbody>
</table>

An example of adding a sphere and a box to the scene is:

```c++
    ...
    // Add a sphere at (-1, 2, 0) with a radius of 1.0
    sc.add_sphere(point3(-1, 2, 0), 1.0, material);

    // Add a box with a size of 2x2x2
    sc.add_box(point3(0, 0, 0), point3(2, 2, 2), material);
```

## Creating an object without adding it to the scene
By using the `add_<object_name>` function, an object is created and immediately added to the scene. If you want to create an object, but not add it to the scene, use the `create_<object_name>` function. This function takes the same arguments as the `add_<object_name>` function, but returns a pointer to the object. This pointer can be used to create or modify different objects, which can still be added to the scene later on.


```c++
    ...
    // Create a sphere at (-1, 2, 0) with a radius of 1.0
    auto s = sc.create_sphere(point3(-1, 2, 0), 1.0, material);

    // Create a box with a size of 2x2x2
    auto b = sc.create_box(point3(0, 0, 0), point3(2, 2, 2), material);
```

To add an object to the scene by pointer, use the `add` function, supplying as the only argument the object pointer.
    
```c++
    ...
    // Add the sphere to the scene
    sc.add(s);

    // Add the box to the scene
    sc.add(b);
```

A example use case for this is when you want to create a constant medium, which needs a bounding object. This can be done by creating an object pointer first, then supplying it for the constant medium. Note that in this case, the material of the sphere does not matter, as it will be replaced by the constant medium material.

```c++
    ...
    // Create a sphere at (-1, 2, 0) with a radius of 1.0
    auto s = sc.create_sphere(point3(-1, 2, 0), 1.0, material);

    // Add a constant medium with a density of 0.5
    sc.add_constant_medium(s, 0.5, material);
```

## Transforming an object
Another notable use for creating objects by pointer is when you want to rotate or translate an object. This can be done by using the `rotate` and `translate` functions. You first create the object of interest, and then use these functions to transform it.

These functions take a pointer to an object as an argument, and either a rotation angle or a translation vector. They return a new pointer to a transformed object. Below is a table of all the functions that can be used to transform an object.

<table>
    <tbody>
        <tr>
            <th>Function</th>
            <th>Arguments</th>
        </tr>
        <tr>
            <td><code>translate_object</code></td>
            <td>Translate in world space:<ul><li><code>object</code>: pointer to object</li><li><code>displacement</code>: 3D vector</li></ul></td>
        </tr>
        <tr>
            <td><code>rotate_object_x</code></td>
            <td>Rotate around the x-axis:<ul><li><code>object</code>: pointer to object</li><li><code>angle</code>: angle in degrees</li></ul></td>
        </tr>
        <tr>
            <td><code>rotate_object_y</code></td>
            <td>Rotate around the y-axis:<ul><li><code>object</code>: pointer to object</li><li><code>angle</code>: angle in degrees</li></ul></td>
        </tr>
        <tr>
            <td><code>rotate_object_z</code></td>
            <td>Rotate around the z-axis:<ul><li><code>object</code>: pointer to object</li><li><code>angle</code>: angle in degrees</li></ul></td>
        </tr>
        <tr>
            <td><code>rotate_object</code></td>
            <td>Rotate around x-, y-, and z-axis (in that order):<ul><li><code>object</code>: pointer to object</li><li><code>angles</code>: vector with 3 angles (x, y, z)</li></ul></td>
        </tr>
    </tbody>
</table>

The following example shows how to create a box, rotate it around the y-axis, translate it, and add it to the scene.
    
```c++
    ...
    // Create a box with a size of 2x2x2
    auto b = sc.create_box(point3(0, 0, 0), point3(2, 2, 2), material);

    // Rotate the box 45 degrees around the y-axis
    b = sc.rotate_object_y(b, 45);

    // Translate the box 2 units in the x-direction
    b = sc.translate_object(b, vec3(2, 0, 0));

    // Add the box to the scene
    sc.add(b);
```
Note that here, we are 'overwriting' the pointer to the box. This is because the `rotate_object_y` and `translate_object` functions return a new pointer to the transformed box. In case we want to keep the original box, we could use a different variable name for the transformed object.

# Normal maps
Normal maps are a way to add more detail to an object. They are a texture that contains the normal vector for each pixel. This means that the normal vector is not calculated from the surface geometry, but from the texture. This can be used to add more detail to an object, such as wrinkles or bumps.

A normal map can be added to any object. To do this, create an object pointer as described above. Then, you can either load a normal map directly from a file:

```c++
    ...
    // Create a sphere at (-1, 2, 0) with a radius of 1.0
    auto s = sc.create_sphere(point3(-1, 2, 0), 1.0, material);

    // Add the normal map to the sphere
    s->load_normal_map("path/to/image.png", 0.5);
```

Or you can create a normal map from any texture:
    
```c++
    ...
    // Create a sphere at (-1, 2, 0) with a radius of 1.0
    auto s = sc.create_sphere(point3(-1, 2, 0), 1.0, material);

    // Create a normal map from a texture
    auto normal_map = sc.create_noise_texture();
    s->set_normal_map(normal_map, 0.5);
```

Note that the second argument in either the `load_normal_map` or `set_normal_map` function is the strength of the normal map. This is a value between 0 and 1, where 0 means that the normal map has no effect, and 1 means that the normal map is used as is. This value can also be negative, which means that the normal map is inverted.

# Wrapping up
In this post, we have seen how to create a scene using the `scene` class, set up the camera, as well as the environment. We have seen how to add objects to the scene, and how to create objects without adding them to the scene. We have also seen how to transform objects.

To make it easy to create multiple scenes and switch between them, it is recommended to wrap all of this code into a function. This function can then be called from the `main` function, which can be used to switch between different scenes.

For example, the following code creates a scene with a sphere and a box:

```c++
scene my_scene() {
    // Create the scene
    scene sc(16.0 / 9.0);

    // Create a perspective camera
    point3 lookfrom(0, 0, -5); // Camera position (x, y, z)
    point3 lookat(0, 0, 0); // Camera target (x, y, z)
    double vfov = 30.0; // Vertical field-of-view (degrees)
    sc.set_camera(lookfrom, lookat, vfov);

    // Create the environment
    sc.set_environment(color(0, 0, 0));

    // Add objects to the scene
    // Note: omitting the material creation for clarity
    sc.add_sphere(point3(-1, 2, 0), 1.0, material);
    sc.add_box(point3(0, 0, 0), point3(2, 2, 2), material);

    return sc;
}
```

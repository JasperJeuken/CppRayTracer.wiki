This page contains information regarding the rendering of a scene.

All rendering is encapsulated by a single function, `render()`. This function takes a scene to render, an image buffer to render it to, and the name of the render pass as input. The pass name can be one of the following:

| Pass name | Description |
|-----------|-------------|
| `color`   | The color pass. This is the default pass. Recursive ray tracing to produce a realistic image. |
| `normal`  | The normal pass. Represents the normal of the first object a ray hits. |
| `albedo`  | The albedo pass. The color of the first object a ray hits (if applicable). |
| `depth`   | The depth pass. The distance from the camera to the first object a ray hits (grayscale). |
| `opacity` | The opacity pass. Black where no object are hit, white otherwise. |
| `emission`| The emission pass. The emissive color of the first object a ray hits. |

The `render()` function will start a render, and open a window with the live preview. The program automatically detects the number of available threads, and starts workers on each of them.

The rendering is performed in a single pass, and the image is updated in real time. This means that the image will be progressively refined as the render progresses. The render will continue until the maximum number of samples per pixel is reached.

# Loading the scene
The first step is to load a scene. For this, look at the page on how to [create scenes](https://github.com/JasperJeuken/CppRayTracer/wiki/Scenes). 

```c++
// Load the scene that you created
scene sc = your_scene();
```

With the scene loaded, we can set the render settings. The following code sets the image width to 1000 pixels, the number of samples per pixel to 100, and the maximum number of ray bounces to 50:

```c++
// Set render settings
sc.settings.set_image_width(1000);
sc.settings.set_samples_per_pixel(100);
sc.settings.set_max_ray_bounces(50);
```

The render settings can be changed at any time, and the render will be updated accordingly. This includes changing the render settings between render passes (for example, reducing the number of samples for a depth pass).

Note that the aspect ratio of the image was set while creating the scene. This means that only the image width is needed, and the image height will be automatically calculated. The reverse can also be used:

```c++
sc.settings.set_image_height(1000);
```

As a final option, you can set the image size directly, overwriting the aspect ratio as defined by the scene:

```c++
sc.settings.set_image_size(1000, 1000);
```


# Creating an image buffer
The `render()` function expects an image buffer, which is simply an array of colors with the same size as the image. The buffer is created using the `create_buffer()` function. This function expects the scene that is to be rendered, which contains the image width and height. The buffer is created as follows:

```c++
auto buffer = create_buffer(sc);
```

# Performing a render pass
Now that we have a scene and a buffer, we can perform a render pass. This is done by calling the `render()` function, which takes the scene, the buffer, and the name of the render pass as input. The following code performs a color render pass:

```c++
render(sc, buffer, "color");
```

The `render()` function will start a render, and open a window with the live preview. The program automatically detects the number of available threads, and starts workers on each of them.

# Saving the image
After the render is finished, the image can be saved to disk. This is done using the `save_image_to_file()` function. This function takes as input the scene (for image settings) and the buffer. The following code saves the image to a file:

```c++
save_image_to_file(sc, buffer);
```

The code automatically generates a unique filename, based on the current date and time. The image is saved as a JPG file by default.

There are two optional parameters for the `save_image_to_file()` function:
- `suffix` (string): A string that is appended to the end of the generated filename.
- `format` (string): The image format. Can be one of the following: `"jpg"`, `"png"`, `"ppm"`.

For example, the following code saves the image to a PNG file with the suffix `"color_pass"`:

```c++
save_image_to_file(sc, buffer, "color_pass", "png");
```

# Multiple render passes
The `render()` function can be called multiple times, with different render passes. This makes it possible to render the same scene (or different scenes) multiple times with different passes. The following code renders the scene twice, once with the color pass, and once with the depth pass:

```c++
// Create two buffers (one for each pass)
auto color_buffer = create_buffer(sc);
auto depth_buffer = create_buffer(sc);

// Render the two passes
render(sc, color_buffer, "color");
render(sc, depth_buffer, "depth");

// Save the images
save_image_to_file(sc, color_buffer, "color_pass");
save_image_to_file(sc, depth_buffer, "depth_pass");
```

# Wrapping up
To summarize, the following code renders a scene to an image, and saves it to disk:

```c++
// Load the scene that you created
scene sc = your_scene();

// Set render settings
sc.settings.set_image_width(1000);
sc.settings.set_samples_per_pixel(100);
sc.settings.set_max_ray_bounces(50);

// Create a buffer
auto buffer = create_buffer(sc);

// Render the scene
render(sc, buffer);

// Save the image
save_image_to_file(sc, buffer);
```

To improve the result, look at the page on [denoising](https://github.com/JasperJeuken/CppRayTracer/wiki/Denoising).
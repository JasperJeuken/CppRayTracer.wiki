This page contains information regarding the denoising of a rendered scene, using [Intel® Open Image Denoise](https://www.openimagedenoise.org/).

After rendering a scene, we can denoise the image using the `denoise` function. This function expects at least the scene, an output buffer, and a color pass render. Optionally, we can also supply an albedo and normal pass render, which will improve the final result. The function will then denoise the image, and write the result to the output buffer.

| Parameter | Description |
| --- | --- |
| `sc` | The scene. |
| `output_buffer` | The output buffer to which the denoised image is written to. |
| `color_buffer` | The color pass render. |
| `albedo_buffer` | (optional) The albedo pass render. |
| `normal_buffer` | (optional) The normal pass render. |

## Example

The following example shows how to render a scene, and denoise the result.

```c++
... // Load scene and set render settings
auto color_buffer = create_buffer(sc);
auto albedo_buffer = create_buffer(sc);
auto normal_buffer = create_buffer(sc);

// Render three passes (color, normal, albedo)
render(sc, color_buffer, "color");
render(sc, albedo_buffer, "albedo");
render(sc, normal_buffer, "normal");

// Denoise the image
auto denoised_buffer = create_buffer(sc);
denoise(sc, denoised_buffer, color_buffer, albedo_buffer, normal_buffer);

// Save to JPG
save_image_to_file(sc, denoised_buffer, "denoised");
```

Note that it is not necessary to render the albedo and normal passes. However, the results will be better if we do so.

In some cases it could also be useful to reduce the number of samples for the albedo and normal passes, since these do not benefit from a high number of samples. This can be done by setting the `samples_per_pixel` render setting to a lower value after rendering the color pass:

```c++
...
// Render color pass
sc.settings.set_samples_per_pixel(100);
render(sc, color_buffer, "color");

// Reduce samples per pixel for albedo and normal passes
sc.settings.set_samples_per_pixel(10);
render(sc, albedo_buffer, "albedo");
render(sc, normal_buffer, "normal");
...
```

# Saving to file
Saving the resulting denoised image to a file is exactly the same as for rendered passes. We simply call the `save_image_to_file` function, and specify the buffer to save:

```c++
save_image_to_file(sc, denoised_buffer, "denoised");
```
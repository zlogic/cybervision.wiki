# Improvement ideas

Some ideas for future improvement, which may or may not be implemented in the future.

## Matching FAST corners

Use dual-side matching:

* first, search for matches from image A to image B
* then, search for matches from image B to image A

## Reduce errors

The current process works best if an image is primarily moved vertically (rotated around the X-axis).

For images rotated primarily around the Y-axis, the process should detect this and automatically transpose the image.

## GPU acceleration

Depending on the target platform, try to use Vulkan or Metal/MoltenVK on Apple systems.

* https://github.com/baldand/py-metal-compute
* https://github.com/pygfx/wgpu-py
* Or call Metal/Vulkan directly from C code
* Or use a wrapper library like glfw

To use Metal 🤘, perhaps the `objc_msgSend()` call can be used to call Objective C code from C - that's how Apple's [C++ wrapper](https://developer.apple.com/metal/cpp/) works internally.

## 3D viewer

* Export .obj files and use an [online viewer](https://3dviewer.net) or any other compatible viewer.

Look into existing viewers:

* https://github.com/pygfx/wgpu-py
* https://github.com/gabdube/python-vulkan-triangle or https://github.com/gabdube/panic-panda
* https://github.com/ikalevatykh/panda3d_viewer
* imgui or wxwidgets with a 3D viewer widget
* https://github.com/Rad-hi/3D-Rendering-Desktop-App

### UI elements

* Rotating/dragging with the mouse in the Qt version turned out to be unintuitive, perhaps a slider would be a better approach.
* A 3D image looks interesting, but might not be truly useful. For example, a 2D heat map (z-buffer) could be easier to view and analyze.
* Allow to adjust the scale and angles after reconstruction.

## pip distrubution

Allow one-command installation of Cybervision with its dependencies from PyPI.

## Remove extra libraries

Some libraries, like NumPy, SciPy or Matplotlib are only used for rapid prototyping and can be replaced with something more basic, for example:

* [pyhull](https://github.com/materialsvirtuallab/pyhull) or [Qhull](http://www.qhull.org) to build the final surface

## Use a scale pyramid

A [scale pyramid](https://en.wikipedia.org/wiki/Pyramid_(image_processing)) can be used to rapidly get a rough approximation on a small scale image, and prefill values for larger scales.

For example, a small-scale image can be used to limit search areas on larger images.

## C improvements

Use goto to [clean up memory](https://stackoverflow.com/questions/788903/valid-use-of-goto-for-error-management-in-c).
C doesn't have exceptions or destructors, and goto can be used to keep all cleanup code at the end of a function.

Also, the code quality could be improved by adding comments and restructuring.

## Other references

Some of these projects can be used for reference:

* [Open3D](http://www.open3d.org) - a set of 3D visialisation tools

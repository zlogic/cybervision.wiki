# Improvement ideas

Some ideas for future improvement, which may or may not be implemented in the future.

## Matching FAST corners

Use dual-side matching:

* first, search for matches from image A to image B
* then, search for matches from image B to image A

## 3D output

Provide color information (same as PNG).

## Performance improvements

Backport GPU improvements to the CPU version.

## Interpolation

Instead of building a Delaunay triangulation with qhull and converting it into a mesh, use
[grid interpolation](https://en.wikipedia.org/wiki/Multivariate_interpolation#Irregular_grid_(scattered_data))
such as [IDW](https://en.wikipedia.org/wiki/Inverse_distance_weighting).
Effectively, this will create a grid instead of using polygons.

## 3D viewer

* Export .obj files and use an [online viewer](https://3dviewer.net), [three.js](https://threejs.org) or any other compatible viewer.
* macOS can natively view obj files, with no extra tools required.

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

## C improvements

Use goto to [clean up memory](https://stackoverflow.com/questions/788903/valid-use-of-goto-for-error-management-in-c).
C doesn't have exceptions or destructors, and goto can be used to keep all cleanup code at the end of a function.

Set an error message when returning with an error (provide context through `__FILE__` and `__LINE__`).

Also, the code quality could be improved by adding comments and restructuring.

## Other references

Some of these projects can be used for reference:

* [Open3D](http://www.open3d.org) - a set of 3D visialisation tools

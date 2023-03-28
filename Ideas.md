# Improvement ideas

Some ideas for future improvement, which may or may not be implemented in the future.

## Matching FAST corners

Use dual-side matching:

* first, search for matches from image A to image B
* then, search for matches from image B to image A

## 3D output

Provide color information (same as PNG) and texture coordinates in the mesh details.

## 3D viewer

* Export .obj files and use an [online viewer](https://3dviewer.net), [three.js](https://threejs.org) or any other compatible viewer.
* macOS can natively view obj files, with no extra tools required.

Look into existing viewers:

* https://github.com/pygfx/wgpu-py
* https://github.com/gabdube/python-vulkan-triangle or https://github.com/gabdube/panic-panda
* https://github.com/ikalevatykh/panda3d_viewer
* imgui or wxwidgets with a 3D viewer widget
* https://github.com/Rad-hi/3D-Rendering-Desktop-App
* https://marketplace.visualstudio.com/items?itemName=obarads.vscode-pc-viewer

### UI elements

* Rotating/dragging with the mouse in the Qt version turned out to be unintuitive, perhaps a slider would be a better approach.
* A 3D image looks interesting, but might not be truly useful. For example, a 2D heat map (z-buffer) could be easier to view and analyze.
* Allow to adjust the scale and angles after reconstruction.

## Reconstruction improvements

For color images, use color information instead of converting image to grayscale.

Try an alternative point cloud --> surface reconstruction, such as the Poisson method.

Try one more attempt at filtering peaks/noise - perhaps averaging minumims/maximums in a triangle/polygon. Another solution could be to ensure that points are in the same order in both images.

Extract depth scale and focal distance from EXIF data.

Reconstruct more than one image (structure from motion).

## Other 

Collect benchmark results to compare CPU/GPU performance between different systems.

# External references

Some of these projects can be used for reference:

* [Open3D](http://www.open3d.org) - a set of 3D visialisation tools
* [Vulkan hardware database](https://vulkan.gpuinfo.org) - an excellent source of knowledge about GPU capabilities and features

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

## C improvements

Use goto to [clean up memory](https://stackoverflow.com/questions/788903/valid-use-of-goto-for-error-management-in-c).
C doesn't have exceptions or destructors, and goto can be used to keep all cleanup code at the end of a function.

Set an error message when returning with an error (provide context through `__FILE__` and `__LINE__`).

Use the `restrict` keyword to hint the compiler that vectorization is possible.

Also, the code quality could be improved by adding comments and restructuring.

## Reconstruction improvements

Try an alternative point cloud --> surface reconstruction, such as the Poisson method.

Switch from CLAPACK to LAPACKE - since it appears to be faster and better maintained.

## Other references

Some of these projects can be used for reference:

* [Open3D](http://www.open3d.org) - a set of 3D visialisation tools

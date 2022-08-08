<img src="Cybervision.svg" width="100"/>

# Cybervision documentation

This wiki will explain how Cybervision works and how to use it.

![reconstructed mesh](Explanation/03_mesh.png)

When two images are taken from slightly different positions, the [parallax effect](https://en.wikipedia.org/wiki/Parallax) will cause objects to move a different distance - depending on ther position relative to the camera.

This process is called [photogrammetry](https://en.wikipedia.org/wiki/Photogrammetry), and Cybervision is a domain-specific photogrammetry tool.

[How it works](How-it-works) explains the steps executed to reconstruct an image.

[Ideas for future improvement](Ideas)

## Domain model

Cybervision was only tested with images from a Scanning Electron Microscrope and requires the following:

* High contrast images with a lot of detail (corners);
* Parallel projection;

  * Typical cameras have perspective projection - in addition to moving, objects also change their dimensions depending on the distance to the camera;
  * But if the distance to the object is large enough, perspective projection becomes parallel.

It is possible (although not tested) that Cybervision could work with [aerial photography](https://en.wikipedia.org/wiki/Aerial_photography).

### Test images

Some demo (test) source images can be dowloaded [from here](Testimages.zip).
These images can be used as input data for Cybervision.

Image filenames contain the angle and series:

* 01+4.5 was collected with the tilt angle +4.5 degrees;
* 01-4.6 was collected with the tilt angle -4.6 degrees.

Some data is stored in the TIFF metadata: a more precise angle, scale and other details.

Only images with a matching number can be matched (e.g. 01 cannot be matched with 02).

#### Examples

Example 3D models can be downloaded from here:

* 01 [download](Examples/01.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/01.zip)
* 02 [download](Examples/02.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/02.zip)
* 02a [download](Examples/02a.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/02a.zip)
* 03 [download](Examples/03.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/03.zip)
* 04 [download](Examples/04.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/04.zip)
* 06 [download](Examples/06.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/06.zip)
* 1 [download](Examples/1.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/1.zip)
* 2 [download](Examples/2.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/2.zip)
* 3 [download](Examples/3.zip) [view](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/3.zip)

* macOS can view *.obj files natively in the [Finder Quick Look](https://support.apple.com/en-gb/guide/mac-help/mh14119/mac)
* Windows can view *.obj files in the [3D Viewer](https://apps.microsoft.com/store/detail/3d-viewer/9NBLGGH42THS) app

Other platforms can use the [https://3dviewer.net](https://3dviewer.net) online 3D viewer.

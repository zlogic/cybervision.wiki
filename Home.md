<img src="https://user-images.githubusercontent.com/815726/164094302-2b961f86-035d-42f9-822c-4d5a1662b5b0.svg" width="100"/>

# Cybervision documentation

This wiki will explain how the Cybervision works and how to use it.

When two images are taken from slightly different positions, the [parallax effect](https://en.wikipedia.org/wiki/Parallax) will cause objects to move a different distance - depending on ther position relative to the camera.

This process is called [photogrammetry](https://en.wikipedia.org/wiki/Photogrammetry), and Cybervision is a domain-specific photogrammetry tool.

[How it works](HowItWorks.md) explains the steps executed to reconstruct an image.

[How to set up a development environment](Development.md)

[Ideas for future improvement](Ideas.md)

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

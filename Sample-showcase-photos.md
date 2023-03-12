# Sample showcase (photos)

## Photos

Recontructing photos is possible, but requires some additional effort:
* Minimize the number of uniform areas (e.g. sky, flat uniform surfaces), as they do not provide enought details to match images
* Water and foliage are constantly changing, making it impossible to match images.
* Any moving objects will cause distortions.
* Use the perspective mode projection.
* Distortion such as roll rotation, scaling (resizing) is tolerated, but only by a small amount:
  * Try to move the camera in a parallel motion, or if not possible use yaw/pitch rotation.
  * Keep the camera at a distance from the object.
* Image noise can result giant "peaks" or "spikes", needs to be cleaned up manually.
* Without texture data, images are a lot more difficult to cross-correlate.
* EXIF metadata or a manually provided focus length is required for reconstruction to work correctly.
* Any objects that are too far away from the camera are "at infinity" and produce a lot of noise, so they're removed from the final image.

A few items to consider:
* Avoid distortion - try to get a parallax effect without changing the objects' shape.
* Try both parallel and perspective projections to see which one provides better results.
* Manually remove peaks, noise and other unnecessary data. Using a 3D editor like Blender is highly recommended.
* Since there's a bit of randomness in detection of images' relative position, there's a chance that the end result will look too distorted or incorrect.
  Re-running with the same paramaters can help in some cases.

⚠️ Self-calibration (estimating the fundamental matrix) is the most time-consuming process, especially if there are too many invalid point matches.
Since RANSAC method is selecting random points, sometimes the process can fail or produce invalid results.
Retrying to reconstruct the same image can sometimes help.

The best way to achieve good results is to center on one object/point, then move left or right keeping the object centered.

Cybervision uses the simplest method to implement, and applying a method such as the Levenberg-Marquardt algorithm would provide better results.

### Example results

A few example meshes:

Photo 3:

![Example photo 3](Examples/Photos/photo3.mov)

Photo 6:

![Example photo 6](Examples/Photos/photo6.mov)

#### Example photo 1

![Example photo1 preview](Examples/Photos/photo1.png)

[Download](Examples/Photos/photo1.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo1.zip)

[Photo 1-1](Examples/Photos/photo1_1.jpg)
[Photo 1-2](Examples/Photos/photo1_2.jpg)

#### Example photo 2

![Example photo2 preview](Examples/Photos/photo2.png)

[Download](Examples/Photos/photo2.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo2.zip)

[Photo 2-1](Examples/Photos/photo2_1.jpg)
[Photo 2-2](Examples/Photos/photo2_2.jpg)

#### Example photo 3

![Example photo3 preview](Examples/Photos/photo3.png)

[Download](Examples/Photos/photo3.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo3.zip)

[Photo 3-1](Examples/Photos/photo3_1.jpg)
[Photo 3-2](Examples/Photos/photo3_2.jpg)

#### Example photo 4

![Example photo4 preview](Examples/Photos/photo4.png)

[Download](Examples/Photos/photo4.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo4.zip)

[Photo 4-1](Examples/Photos/photo4_1.jpg)
[Photo 4-2](Examples/Photos/photo4_2.jpg)

#### Example photo 5

![Example photo5 preview](Examples/Photos/photo5.png)

[Download](Examples/Photos/photo5.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo5.zip)

[Photo 5-1](Examples/Photos/photo5_1.jpg)
[Photo 5-2](Examples/Photos/photo5_2.jpg)

#### Example photo 6

![Example photo6 preview](Examples/Photos/photo6.png)

[Download](Examples/Photos/photo6.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo6.zip)

[Photo 6-1](Examples/Photos/photo6_1.jpg)
[Photo 6-2](Examples/Photos/photo6_2.jpg)

#### Example photo 7

![Example photo7 preview](Examples/Photos/photo7.png)

[Download](Examples/Photos/photo7.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo7.zip)

[Photo 7-1](Examples/Photos/photo7_1.jpg)
[Photo 7-2](Examples/Photos/photo7_2.jpg)

#### Example river 3

![Example river3 preview](Examples/Photos/river3.png)

[Download](Examples/Photos/river3.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/river3.zip)

[River 3-1](Examples/Photos/river3_1.jpg)
[River 3-3](Examples/Photos/river3_3.jpg)
[River 3-4](Examples/Photos/river3_4.jpg)

#### Example photo 11

![Example photo11 preview](Examples/Photos/photo11.png)

[Download](Examples/Photos/photo11.zip)
[3D preview](https://3dviewer.net/#model=https://raw.githubusercontent.com/wiki/zlogic/cybervision/Examples/Photos/photo11.zip)

[Photo 11-1](Examples/Photos/photo11_1.jpg)
[Photo 11-2](Examples/Photos/photo11_2.jpg)
[Photo 11-3](Examples/Photos/photo11_3.jpg)


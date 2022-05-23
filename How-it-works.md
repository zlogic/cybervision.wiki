# How it works

The parallax effect requires two images.

Here's an intuitive demonstration of the parallax effect on an image (looking like a sad Australia):

![parallax effect](Explanation/03_animated.gif)

In case images have parallel projection and rotate around a rotation point, the distance each point would move is proportional to the distance from that point to the rotation center.

## Step 1: Find feature points

To determine the rotation axis, points are detected with the [FAST](https://www.edwardrosten.com/work/fast.html) keypoint detector.

This image illustrates points detected by FAST (highlighted with red):

![fast points](Explanation/03_fast.png)

## Step 2: Match feature points

Feature points are matched by comparing each feature point on image A with every feature point on image B.

Only point matches that have a high correlation rate are kept.

Here's an example with lines connecting all point matches from image A to image B:

![point matches](Explanation/03_matches_unfiltered.png)

## Step 3: Calculate direction

Using the [RANSAC](https://en.wikipedia.org/wiki/Random_sample_consensus) method, find the set of points that all move in the same direction.
In some cases, there's no clear consensus set (or multiple different sets) - which might cause the algorithm to either fail, or produce garbage results.

The previous step will give some false positives, which should be filtered out.

Here's an example with lines connecting all filtered FAST points from image A to image B (note the difference with the image from Step 2):

![point matches](Explanation/03_matches_filtered.png)

or the same matches, but drawing lines in the image coordinates:

![point matches](Explanation/03_matches_composite.png)

The rotation direction/angle will significantly on the next step, improving both performance and reliability of the reconstruction process.

## Step 4: Cross-correlation

Now that the rotation direction has been established, it's time to start the most time-consuming process:
for every pixel on image A, find a matching pixel on image B.

This is done by using image cross-correlation for areas in image A and image B.

To limit the seach and reduce the possibility of false positives, each pixel from image A is only searched in a narrow "corridor" in Image B.
This "corridor" is only a few pixels wide, and matches the direction calculalated on the previous step.

## Step 5: Filtering peaks

The previous step can generate some false positives.
They can be detected and deleted by using statistical methods - these false positives look as "peaks" on a 3D plot. White/transparent pixels indicate there's no reliable data in that area:

![unfiltered surface](Explanation/03_unfiltered.png)

The peak filter is fairly simple:

1. Apply Gaussian blur to the 3D depth points map.
2. Calculate the difference between the blurred image and the current depth value for each pixel.
   If there's a significant difference between the blurred and regular images, this means that the pixel is an outlier and should be removed.

## Step 6: Triangulation

Using the [qhull](http://www.qhull.org) library, convert points into a 3D mesh.

Finally, save the resulting mesh into a [Wavefront OBJ file](https://en.wikipedia.org/wiki/Wavefront_.obj_file).

Surface without applying the peak filter:

![unfiltered mesh](Explanation/03_mesh_unfiltered.png)

Surface after the peak filter is applied:

![filtered mesh](Explanation/03_mesh_filtered.png)


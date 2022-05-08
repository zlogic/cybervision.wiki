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

By using a method similar to [Quads](https://github.com/fogleman/Quads), the image is split into blocks - until the block has a low standard deviation.

Then, all outliers in that blocks are deleted.

After applying the peak filter, the surface will look like this:

![filtered surface](Explanation/03_filtered.png)

## Step 6: Interpolation

Using a linear interpolation method, any missing areas can be filled in using data from other pixels.

![interpolated surface](Explanation/03_interpolated.png)

Here are a few illustrations how this surface looks like on a 3D plot:

![mesh 1](Explanation/03_mesh1.png)

![plot 1](Explanation/03_plot1.png)

![mesh 2](Explanation/03_mesh2.png)

![plot 2](Explanation/03_plot2.png)

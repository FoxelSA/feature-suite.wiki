## Overview

The _feature-key-SIFT_ software provides a front-end to the SIFT implementation offered by the [OpenCV](opencv.org) library. Taking an image as input, it generates a list of keypoints that are the exported in an output file.

Grayscale images are expected by the software. If color images are given as input, the OpenCV image reader convert it automatically into grayscale images.

## Usage

The _feature-key-SIFT_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

	--input -i

	Path of the input image.

	--output -o

	Path of the output keypoints file.

OpenCV SIFT implementation arguments and parameters : 

	--maximum -m (OpenCV : nfeatures)
	--octave -a (OpenCV : nOctaveLayers)
	--contrast -c (OpenCV : contrastThreshold)
	--edge -e (OpenCV : edgeThreshold)
	--sigma -s (OpenCV : sigma)

	OpenCV SIFT parameters. Please see OpenCV documentation for
	more information.

Prefiltering arguments and parameters : 

	--edge-x -x, --edge-y -y

	Size, in pixels, of the image edges. Keypoints that are detected
	outside of those edges are not exported in the output file.

## Demonstration

Considering the following image taken with an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera in Geneva : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-key-SIFT/rectilinear-1.jpg?raw=true"height="256" width="256">
</p>

and the standard OpenCV SIFT parameters, the following keypoints are generated after grayscale conversion : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-key-SIFT/keypoint-1.jpg?raw=true"height="256" width="256">
</p>

Changing the value of the gaussian parameter, the number of generated keypoint can be augmented or reduced : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-key-SIFT/keypoint-2.jpg?raw=true"height="256" width="256">
</p>

The two last images are generated using the [feature-key-view](feature-key-view) software.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	$ make clean && make

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	$ make documentation

When documentation is generated, the previous one is preliminary removed.
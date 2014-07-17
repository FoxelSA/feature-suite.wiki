## Overview

The _feature-key-SIFT_ software provides a front-end to the SIFT implementation in OpenCV. Taking an image as input, it generate a list of keypoints that are the exported in a keypoints file.

## Usage

The _feature-key-SIFT_ software expect the following parameters. Starting with the stream parameters : 

	--input -i

	Path of the input image.

	--output -o

	Path of the output keypoints file.

OpenCV SIFT implementation parameters : 

	--maximum -m (OpenCV : nfeatures)
	--octave -a (OpenCV : nOctaveLayers)
	--contrast -c (OpenCV : contrastThreshold)
	--edge -e (OpenCV : edgeThreshold)
	--sigma -s (OpenCV : sigma)

	OpenCV SIFT parameters. Please see OpenCV documentation for more information.

Prefiltering parameters : 

	--edge-x -x, --edge-y -y

	Size, in pixels, of the image edges. Keypoints that are detected outside of 
	those edge are not exported in the keypoints file.


If the weights are not in [0,1] with sum equal to one, capacity overflow are handled by OpenCV.

## Demonstration



## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
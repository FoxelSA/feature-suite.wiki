## Overview

The _feature-key-SURF_ offers a front-end to the [OpenCV](opencv.org) SURF algorithm implementation. Given a input image, the software generates a list of keypoints. The list is then exported in a keypoints file.

Grayscale images are expected by the software. If color images are given as input, the OpenCV image reader convert it automatically into grayscale images.

## Usage

The _feature-key-SURF_ software expect the following stream parameters : 

	--input -i

	Path of the input image.

	--output -o

	Path of the output keypoints file.

## Demonstration

Taking the following image extracted from a panorama taken using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) in Geneva : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/img/feature-key-SURF/rectilinear-1.jpg?raw=true"height="256" width="256">
</p>

and after grayscale conversion, the image is send to the software. The generated keypoints list is overimposed on the grayscale image : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/img/feature-key-SURF/keypoint-1.jpg?raw=true"height="256" width="256">
</p>

Changing the value of the hessian parameter, the number of generated keypoints can be augmented or reduced : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/img/feature-key-SURF/keypoint-2.jpg?raw=true"height="256" width="256">
</p>

The two last images are generated using the [feature-key-view](feature-key-view) software.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
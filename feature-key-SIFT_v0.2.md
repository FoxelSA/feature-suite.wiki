## Overview

<p align="justify">
The <i>feature-key-SIFT</i> software provides a front-end to the SIFT implementation offered by the <a href="http://www.opencv.org">OpenCV</a> library. Taking an image as input, it generates a list of keypoints that are the exported in an output file.
</p>

<p align="justify">
Grayscale images are expected by the software. If color images are given as input, the OpenCV image reader convert it automatically into grayscale images.
</p>

## Usage

<p align="justify">
The <i>feature-key-SIFT</i> software expect the following parameters. Starting with the stream parameters : 
</p>

    --input -i

    Path of the input image.

    --output -o

    Path of the output keypoints file.

<p align="justify">
OpenCV SIFT implementation parameters : 
</p>

    --maximum -m (OpenCV : nfeatures)
    --octave -a (OpenCV : nOctaveLayers)
    --contrast -c (OpenCV : contrastThreshold)
    --edge -e (OpenCV : edgeThreshold)
    --sigma -s (OpenCV : sigma)

    OpenCV SIFT parameters. Please see OpenCV documentation for more
    information.

<p align="justify">
Prefiltering parameters : 
</p>

    --edge-x -x, --edge-y -y

    Size, in pixels, of the image edges. Keypoints that are detected
    outside of those edges are not exported in the output file.

## Demonstration

<p align="justify">
Considering the following image taken with an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> camera in Geneva : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-key-SIFT/rectilinear-1.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
and the standard OpenCV SIFT parameters, the following keypoints are generated after grayscale conversion : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-key-SIFT/keypoint-1.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Changing the value of the Gaussian parameter, the number of generated keypoint can be augmented or reduced : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-key-SIFT/keypoint-2.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
The two last images are generated using the <a href="https://github.com/FoxelSA/feature-suite/wiki/feature-key-view_v0.2">feature-key-view</a> software.
</p>

## Compilation

<p align="justify">
The software binary can be build using its specific makefile by simply typing in its base directory :
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
The binary is placed in the local bin directory and is not copied in the main bin directory. To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands :
</p>

    # make install
    # make uninstall
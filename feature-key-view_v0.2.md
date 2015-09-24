## Overview

<p align="justify">
The <i>feature-key-view</i> software is used to superimpose the generated keypoints on the image on which keypoints have been generated. It provides a simple way of analysing algorithms results like SIFT and SURF.
</p>

<p align="justify">
Grayscale images are expected by the software. If color images are given as input, the <a href="http://www.opencv.org">OpenCV</a> image reader convert it automatically into grayscale images.
</p>

## Usage

<p align="justify">
The <i>feature-key-view</i> software expect the following parameters : 
</p>

    --input -i

    Path of the input image.

    --output -o

    Path of the output output image.

    --keyfile -k

    Path of the keypoints file.

## Demonstration

<p align="justify">
Demonstration of the <i>feature-key-view</i> results can be found on <a href="https://github.com/FoxelSA/feature-suite/wiki/feature-key-SIFT_v0.2">feature-key-SIFT</a> and <a href="https://github.com/FoxelSA/feature-suite/wiki/feature-key-SURF_v0.2">feature-key-SURF</a> pages.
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
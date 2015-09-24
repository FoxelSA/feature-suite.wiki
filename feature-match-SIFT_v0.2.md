## Overview

<p align="justify">
The <i>feature-match-SIFT</i> software is a front-end for <a href="http://www.opencv.org">OpenCV</a> implemented Flann matcher adapted to OpenCV SIFT implementation descriptors. It takes two input images and the keypoints files associated with the two images and generates the matches file as output.
</p>

<p align="justify">
Grayscale images are expected by the software. If color images are given as input, the OpenCV image reader convert it automatically into grayscale images.
</p>

## Usage

<p align="justify">
The <i>feature-match-SIFT</i> software expect the following stream parameters : 
</p>

    --input-a -i, --input-b -j

    Paths of the input images.

    --keyfile-a -k, --keyfile-b -l

    Paths of the input keypoint files.

    --output -o

    Path of the output matches file.

## Demonstration

<p align="justify">
Demonstration of typical results and mandatory filtering process of keypoints matcher can be found on the <a href="https://github.com/FoxelSA/feature-suite/wiki/feature%20match%20sieve_v0.2">feature-match-sieve</a> page.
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
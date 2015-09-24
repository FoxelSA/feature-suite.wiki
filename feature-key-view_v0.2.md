## Overview

The _feature-key-view_ software is used to overimpose the generated keypoints on the image on which keypoints have been generated. It provides a simple way of analyzing algorithms results like SIFT and SURF.

Grayscale images are expected by the software. If color images are given as input, the OpenCV image reader convert it automatically into grayscale images.

## Usage

The _feature-key-view_ software expect the following parameters : 

	--input -i

	Path of the input image.

	--output -o

	Path of the output output image.

	--keyfile -k

	Path of the keypoints file.

## Demonstration

Demonstration of the _feature-key-view_ results can be found on [feature-key-SIFT](feature-key-SIFT) and [feature-key-SURF](feature-key-SURF) pages.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
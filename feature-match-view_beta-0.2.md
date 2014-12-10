## Overview

The _feature-match-view_ software provides a way of visualizing matches between two images. The two images are then considered as a chromatic layer of the created output image. The matches are drawn using simple lines.

Grayscale images are expected by the software. If color images are given as input, the OpenCV image reader convert it automatically into grayscale images.

## Usage

The _feature-match-view_ software expect the following parameters : 

	--input-a -i, --input-b -j

	Paths of the two input images.

	--output -o

	Path of the output image.

	--matchfile -m

	Path of the matches file.

## Demonstration

Demonstration of _feature-match-view_ can be found on the [feature-match-sieve](feature-match-sieve) and [feature-match-ff](feature-match-ff) pages.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
## Overview

<p align="justify">
The <i>feature-match-view</i> software provides a way of visualising matches between two images. The two images are then considered as a chromatic layer of the created output image. The matches are drawn using simple lines.
</p>

<p align="justify">
Grayscale images are expected by the software. If color images are given as input, the OpenCV image reader convert it automatically into grayscale images.
</p>

## Usage

<p align="justify">
The <i>feature-match-view</i> software expect the following parameters : 
</p>

    --input-a -i, --input-b -j

    Paths of the two input images.

    --output -o

    Path of the output image.

    --matchfile -m

    Path of the matches file.

## Demonstration

<p align="justify">
Demonstration of <i>feature-match-view</i> can be found on the <a href="https://github.com/FoxelSA/feature-suite/wiki/feature%20match%20ff_v0.2">feature-match-ff</a> and <a href="https://github.com/FoxelSA/feature-suite/wiki/feature%20match%20sieve_v0.2">feature-match-sieve</a> pages.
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
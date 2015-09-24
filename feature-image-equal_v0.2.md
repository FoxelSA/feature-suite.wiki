## Overview

The _feature-image-equal_ takes two images as input. According to parameters, its role is to fit both image exposition. It can align both image on the lowest exposure or the contrary. As output, both images are exported.

Grayscale images are expected by the software. If color images are given as input, the [OpenCV](opencv.org) image reader convert it automatically into grayscale images.

## Usage

The _feature-image-equal_ software expect the following parameters. Starting with the stream parameters : 

	--input-a -a, --input-b -b

	Path of the two input images.

	--output-a -c, --output-b -d

	Path of the two output images. Output image a correspond to input
	image a.

Exposure alignement mode parameter : 

	--mode -m

	Mode of exposure alignment. If the mode is set to one, both output
	images will fit the highest exposure. Any other value will align
	both image to the lowest exposure.

## Demonstration

Considering the two following grayscale images taken using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera in Geneva that shows different exposures : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-a.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-b.jpg?raw=true"height="256" width="256">
</p>

the exported images using highest exposure alignment mode are given by the following images : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-c.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-d.jpg?raw=true"height="256" width="256">
</p>

and becomes as follow when using lowest exposure alignment mode : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-e.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-f.jpg?raw=true"height="256" width="256">
</p>

One easily observe that highest exposure alignement mode can be extremely dangerous in case of high exposure differencies between the two input images.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
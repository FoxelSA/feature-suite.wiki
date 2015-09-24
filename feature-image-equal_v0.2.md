## Overview

<p align="justify">
The <i>feature-image-equal</i> takes two images as input. According to parameters, its role is to fit both image exposition. It can align both image on the lowest exposure or the contrary. As output, both images are exported.
</p>

<p align="justify">
Grayscale images are expected by the software. If color images are given as input, the <a href="http://www.opencv.org">OpenCV</a> image reader convert it automatically into grayscale images.
</p>

## Usage

<p align="justify">
The <i>feature-image-equal</i> software expect the following parameters. Starting with the stream parameters : 
</p>

    --input-a -a, --input-b -b

    Path of the two input images.

    --output-a -c, --output-b -d

    Path of the two output images. Output image a correspond to
    input image a.

<p align="justify">
Exposure alignement mode parameter : 
</p>

    --mode -m

    Mode of exposure alignment. If the mode is set to one, both
    output images will fit the highest exposure. Any other value
    will align both image to the lowest exposure.

## Demonstration

<p align="justify">
Considering the two following grayscale images taken using an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> camera in Geneva that shows different exposures : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-a.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-b.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
the exported images using highest exposure alignment mode are given by the following images : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-c.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-d.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
and becomes as follow when using lowest exposure alignment mode : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-e.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-equal/rectilinear-f.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
One easily observe that highest exposure alignment mode can be extremely dangerous in case of high exposure differences between the two input images.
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
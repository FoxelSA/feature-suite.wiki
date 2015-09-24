## Overview

<p align="justify">
The <i>feature-image-gray</i> is devoted to RGB image grayscale conversion. The greyscale image is created using weighted linear combination of the three chromatic layers of the RGB image.
</p>

## Usage

<p align="justify">
The <i>feature-image-gray</i> software expect the following parameters. Starting with the stream parameters : 
</p>

    --input -i

    Path of the input RGB image.

    --output -o

    Path of the output grayscale image.

<p align="justify">
Linear combination parameters : 
</p>

    --red -r, --green -g, --blue -b

    Weights of the chromatic layer. The sum of the three values
    should be one.

<p align="justify">
If the weights are not in [0,1] with sum equal to one, capacity overflow are handled by <a href="http://www.opencv.org">OpenCV</a>.
</p>

## Demonstration

<p align="justify">
Considering the following image taken at Geneva using an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> camera : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-gray/rectilinear-1.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
and considering the usual luminance weights for the layers combination, the following result is obtained : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-gray/gray-1.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Considering zero as red and green weights and one for the blue layer, the result is given by : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-gray/gray-2.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Setting to zero the weights of the red and blue channels gives the following image : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-gray/gray-3.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
The linear combination weights can have any value. This allow to go a bit further than simple grayscale conversion when the process is well understood.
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
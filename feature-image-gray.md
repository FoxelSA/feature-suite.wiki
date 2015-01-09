## Overview

The _feature-image-gray_ is devoted to RGB image grayscale conversion. The greyscale image is created using weighted linear combination of the three chromatic layers of the RGB image.

## Usage

The _feature-image-gray_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

	--input -i

	Path of the input RGB image.

	--output -o

	Path of the output grayscale image.

Linear combination arguments and parameters : 

	--red -r, --green -g, --blue -b

	Weights of the chromatic layer. The sum of the three values
	should be one.

If the weights are not in [0,1] with sum equal to one, capacity overflow are handled by [OpenCV](opencv.org).

## Demonstration

Considering the following image taken at Geneva using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-image-gray/rectilinear-1.jpg?raw=true"height="256" width="256">
</p>

and considering the usual luminance weights for the layers combination, the following result is obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-image-gray/gray-1.jpg?raw=true"height="256" width="256">
</p>

Considering zero as red and green weights and one for the blue layer, the result is given by : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-image-gray/gray-2.jpg?raw=true"height="256" width="256">
</p>

Setting to zero the weights of the red and blue channels gives the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-image-gray/gray-3.jpg?raw=true"height="256" width="256">
</p>

The linear combination weights can have any value. This allow to go a bit further than simple grayscale conversion when the process is well understood.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	$ make clean && make

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	$ make documentation

When documentation is generated, the previous one is preliminary removed.
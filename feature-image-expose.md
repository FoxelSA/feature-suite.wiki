## Overview

The _feature-image-expose_ software is dedicated to image exposure correction. The exposure correction is performed through statistical quantities of pixel components. The process simply fit the statistical quantities of the chromatic values according to parameters.

## Usage

The _feature-image-expose_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

	--input -i

	Path of the input image.

	--output -o

	Path of the output image.

Exposure correction arguments and parameters : 

	--mean -m

	Mean of the chromatic values of the desired output image.

	--stdd -s

	Standard deviation of the chromatic values of the desired output
	image.

## Demonstration

Considering the following rectilinear image extracted from a panorama taken using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera in Geneva : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-image-expose/rectilinear-1.jpg?raw=true"height="256" width="256">
</p>

exposure correction using respectively 192 and 96 as mean and standard deviation gives the following results : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-image-expose/exposure-1.jpg?raw=true"height="256" width="256">
</p>

Using 128 and 64 for respectively mean and standard deviation gives the following results : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_1/feature-image-expose/exposure-2.jpg?raw=true"height="256" width="256">
</p>

One understand easily that exposure correction can lead to strong image deterioration. Both mean and standard deviation used should not differ to much from the original image statistical quantities.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	$ make clean && make

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	$ make documentation

When documentation is generated, the previous one is preliminary removed.
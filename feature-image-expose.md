## Overview

The _feature-image-expose software is dedicated to image exposure correction. The exposure correction is performed through global chromatic statistical quantities. The process simply fit the statistical quantities of the chromatic information according to parameters.

## Usage

The _feature-image-expose_ software expect the following parameters. Starting with the stream parameters : 

	--input-a -a, --input-b -b

	Path of the two input images.

	--output-a -c, --output-b -d

	Path of the two output images. Output image a correspond to input image a.

	--input -i

	Path of the input image.

	--output -o

	Path of the output image.

Exposure correction parameters : 

	--mean -m

	Mean of the chromatic information of the desired output image.

	--stdd -s

	Standard deviation of the chromatic information of the desired output image.

## Demonstration


## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
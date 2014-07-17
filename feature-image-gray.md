## Overview

The _feature-image-gray_ is devoted to RGB image grayscale conversion. The greyscale image is created using weighted linear combination of the three chromatic layers of the RGB image.

## Usage

The _feature-image-gray_ software expect the following parameters. Starting with the stream parameters : 

	--input -i

	Path of the input RGB image.

	--output -o

	Path of the output grayscale image.

Linear combination parameters : 

	--red -r, --green -g, --blue -b

	Weight of the chromatic layer. The sum of the three values should be one.

## Demonstration

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
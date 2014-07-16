## Overview

The _feature-image-equal_ takes two image as input. According to parameters, its role is to fit both image exposition. It can align both image on the lowest exposure or the contrary. As output, both images are exported.

## Usage

The _feature-image-equal_ software expect the following parameters. Starting with the stream parameters : 

	--input-a -a, --input-b -b

	Path of the two input images.

	--output-a -c, --output-b -d

	Path of the two output images. Output image _a_ correspond to input image _a_.

Equalization mode parameter : 

	--mode -m

	Mode of equalization. If the mode is set to one, both output images will fit 
	the highest exposure. Any other value will align both image to the lowest 
	exposure.

## Demonstration


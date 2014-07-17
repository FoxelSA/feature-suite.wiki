## Overview

The _feature-key-scale_ software is a very simple tool that takes a list of keypoints stored in a keypoints file and apply a scale factor on the keypoints coordinates.

## Usage

The _feature-key-scale_ software expect the following parameters. Starting with the stream parameters : 

	--input -i

	Path of the input keypoints file.

	--output -o

	Path of the output keypoints file.

Scaling parameter : 

	--scale -s

	Factor applied to the keypoints coordinates.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
## Overview

The _feature-match-view_ software provides a way of visualizing matches between two images. The two image are converted into grayscale and are then considered as a chromatic layer of the created output image. The matches are the drawn using simple lines.

## Usage

The _feature-match-view_ software expect the following parameters. The parameters are : 

	--input-a -i, --input-b -j

	Paths of the two input images.

	--output -o

	Path of the output output image.

	--matchfile -m

	Path of the matches file.

## Demonstration

Demonstration of _feature-match-view_ can be found on the [feature-match-SIFT](feature-match-SIFT), [feature-match-SURF](feature-match-SURF) and [feature-match-sieve](feature-match-sieve) pages.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
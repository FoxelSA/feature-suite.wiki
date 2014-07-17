## Overview

The _feature-match-SURF_ software is a front-end for [OpenCV](opencv.org) implemented Flann matcher adapted to OpenCV SURF implementation. As [feature-match-SIFT], it expect two input images and the keypoints files associated as input and generates the matches file as output.

## Usage

The _feature-match-SURF_ software expect the following parameters. Starting with the stream parameters : 

	--input-a -i, --input-b -j

	Paths of the input images.

	--keyfile-a -k, --keyfile-b -l

	Paths of the input keypoint files.

	--output -o

	Path of the output matches file.

OpenCV SURF implementation parameters : 

	--extended -t (OpenCV : extended)
	--upright -u (OpenCV : upright)
	--layer -l (OpenCV : nOctaveLayers)
	--octave -a (OpenCV : nOctaves)
	--hessian -s (OpenCV : hessianThreshold)

	OpenCV SURF parameters. Please see OpenCV documentation for more information.

## Demonstration

Demonstration of typical results and mandatory filtering process of keypoint matcher can be found on the [feature-match-sieve](feature-match-sieve) page.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
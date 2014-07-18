## Overview

The _feature-match-ff_ software 

## Usage

The _feature-match-ff_ software expect the following parameters. Starting with the stream parameters : 

	--strict -s

	Path to the matches file containing matches that assumed to be good.

	--input -i

	Path to the matches file containing matches on which filtering is applied.

	--output -o

	Path to the output filtered matches file.

Fundamental condition parameter : 

	--tolerence -t

	Maximum distance, in pixels, to the epipolar line.

## Demonstration

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
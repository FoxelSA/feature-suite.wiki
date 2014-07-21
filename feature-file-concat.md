## Overview

The _feature-file-concat_ software is a simple tool that concatenates the two given input files. The input files can be keypoints file or matches file but have to be the same type. This tool is typically used to combine different keypoints and matches alogrithms results.

## Usage

The _feature-file-concat_ software expect the following parameters : 

	--input-a -a, --input-b -b

	Paths of the two files to concatenate.

	--output -o

	Path of the output file.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
## Overview

<p align="justify">
The <i>feature-file-concat</i> software is a simple tool that concatenates the two given input files. The input files can be keypoints file or matches file but have to be the same type. This tool is typically used to combine different keypoints and matches algorithms results.
</p>

## Usage

<p align="justify">
The <i>feature-file-concat</i> software expects the following stream arguments and parameters : 
</p>

    --input-a -a, --input-b -b

    Paths of the two files to concatenate.

    --output -o

    Path of the output file.

## Demonstration

<p align="justify">
Considering the following content of the first keypoints file : 
</p>

	3
	172.646 2.71111 1.92201 40.4318 0.0137208 4915711
	70.7391 5.29715 2.01567 335.587 0.0136282 8323583
	70.7391 5.29715 2.01567 280.746 0.0136282 8323583

<p align="justify">
and the following content of the second keypoints file : 
</p>

	9
	120.728 6.59877 1.95241 269.546 0.0204936 6029823
	120.728 6.59877 1.95241 101.316 0.0204936 6029823
	99.0134 6.81437 1.81285 228.797 0.0154569 655871
	10.9495 37.7511 2.0764 111.671 0.0137807 10486271
	13.1993 43.4409 2.10558 288.733 0.0360341 11534847
	27.2862 43.7533 1.91857 102.334 0.0349045 4784639
	37.4426 47.6083 1.84038 111.934 0.0400098 1769983
	32.4173 48.4595 1.90109 280.814 0.0212032 4129279
	252.464 51.9644 2.25392 345.838 0.0645392 16450047

<p align="justify">
the <i>feature-file-concat</i> software produce the following keypoints file : 
</p>

	12
	172.646 2.71111 1.92201 40.4318 0.0137208 4915711
	70.7391 5.29715 2.01567 335.587 0.0136282 8323583
	70.7391 5.29715 2.01567 280.746 0.0136282 8323583
	120.728 6.59877 1.95241 269.546 0.0204936 6029823
	120.728 6.59877 1.95241 101.316 0.0204936 6029823
	99.0134 6.81437 1.81285 228.797 0.0154569 655871
	10.9495 37.7511 2.0764 111.671 0.0137807 10486271
	13.1993 43.4409 2.10558 288.733 0.0360341 11534847
	27.2862 43.7533 1.91857 102.334 0.0349045 4784639
	37.4426 47.6083 1.84038 111.934 0.0400098 1769983
	32.4173 48.4595 1.90109 280.814 0.0212032 4129279
	252.464 51.9644 2.25392 345.838 0.0645392 16450047

<p align="justify">
The software imposes no limit on keypoints and matches content size.
</p>

## Compilation

<p align="justify">
The software binary can be build using its specific makefile by simply typing in its base directory :
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
The binary is placed in the local bin directory and is not copied in the main bin directory. To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands :
</p>

    # make install
    # make uninstall
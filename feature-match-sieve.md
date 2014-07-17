## Overview

The _feature-match-sieve_ software 

## Usage

The _feature-match-sieve_ software expect the following parameters. Starting with the stream parameters : 

	--input -i

	Path of the input matches file.

	--output -o

	Path of the output matches file.

Sieve parameters : 

	--strenght -s, --minimum -m, --maximum -a

	Sieve parameters. See below their usage.

Software switch : 

	--stat-dist -r

	Performs statistical filtering based on matches disparity value. Matches that have
	a disparity bigger the the standard deviation times --strenght are removed.


## Demonstration

The two last image are generated using the [feature-match-view](feature-match-view) software.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the feature-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
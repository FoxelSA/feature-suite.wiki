## Overview

The _feature-match-ff_ software applies a sieve on matches based on the fundamental matrix estimation. The sieve itself is based on a threshold condition depending on epipolar line distance. In order to compute the fundamental matrix estimation, a set of good matches have to be given.

This software is designed to be used when information on camera poses are completely unknown. The strategy is to obtain a first set of matches that are strongly filtered, typically using successive sieves implemented in [feature-match-seive](feature-match-seive). The estimation is the made considering the remaining matches. As the estimation is known, a second large set of matches are injected through the fundamental matrix sieve.

## Usage

The _feature-match-ff_ software expect the following parameters. Starting with the stream parameters : 

	--strict -s

	Path to the matches file containing matches that are assumed
	to be good.

	--input -i

	Path to the matches file containing matches on which filtering
	is applied.

	--output -o

	Path to the output filtered matches file.

Fundamental condition parameter : 

	--tolerance -t

	Maximum distance, in pixels, to the epipolar line.

## Demonstration

Considering the following couple of images taken using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera in Montpellier city center : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/rectilinear-3.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/rectilinear-4.jpg?raw=true"height="256" width="256">
</p>

and after grayscale conversion and exposure correction, a first set of keypoints are generated using SIFT algorithm on both images. SIFT parameters are set to obtain a small number of keypoints. The following images show the generated keypoints : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-1-1.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-2-1.jpg?raw=true"height="256" width="256">
</p>

Using Flann matcher algorithm, a small amount of matches is generated. Applying two successive statistical sieves on disparities length and three successive sieves on disparities direction, we obtain the small set of good matches needed for fundamental matrix estimation. The two images below show the raw and filtered matches obtain through this process : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-1.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-3.jpg?raw=true"height="256" width="256">
</p>

Having good matches to perform fundamental matrix estimation, a second set of keypoints is generated on both images using SIFT with parameters ensuring a large collection of keypoints. The second set of keypoints is shown for both image on the following images : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-1-2.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-2-2.jpg?raw=true"height="256" width="256">
</p>

Flann algorithm is then used to extract matches from the second set of keypoints. The sieve implemented in _feature-match-ff_ is then applied on this second set of matches using the filtered first set of matches for fundamental matrix estimation. The two images below show the raw matches obtained through the second set of keypoints and the result of the fundamental matrix filter : 

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-2.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-4.jpg?raw=true"height="256" width="256">
</p>

One can see how it is possible to extract reasonable amount of good matches using this process. Missmatches will of course always remains and lead to outliers. Complementary statistical sieves can also be applied after fundamental matrix filtering to remove the remaining outliers.

The images that show matches are obtained using [feature-match-view](feature-match-view) software.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
## Overview

<p align="justify">
The <i>feature-match-ff</i> software applies a sieve on matches based on the fundamental matrix estimation. The sieve itself is based on a threshold condition depending on epipolar line distance. In order to compute the fundamental matrix estimation, a set of good matches have to be given.
</p>

<p align="justify">
This software is designed to be used when information on camera poses are completely unknown. The strategy is to obtain a first set of matches that are strongly filtered, typically using successive sieves implemented in <a href="https://github.com/FoxelSA/feature-suite/wiki/feature%20match%20sieve_v0.2">feature-match-seive</a>. The estimation is the made considering the remaining matches. As the estimation is known, a second large set of matches are injected through the fundamental matrix sieve.
</p>

## Usage

<p align="justify">
The <i>feature-match-ff</i> software expect the following parameters. Starting with the stream parameters : 
</p>

    --strict -s

    Path to the matches file containing matches that are assumed to
    be good.

    --input -i

    Path to the matches file containing matches on which filtering
    is applied.

    --output -o

    Path to the output filtered matches file.

<p align="justify">
Fundamental condition parameter :
</p> 

    --tolerance -t

    Maximum distance, in pixels, to the epipolar line.

## Demonstration

<p align="justify">
Considering the following couple of images taken using an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> camera in Montpellier city center : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/rectilinear-3.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/rectilinear-4.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
and after grayscale conversion and exposure correction, a first set of keypoints are generated using SIFT algorithm on both images. SIFT parameters are set to obtain a small number of keypoints. The following images show the generated keypoints : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-1-1.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-2-1.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Using Flann matcher algorithm, a small amount of matches is generated. Applying two successive statistical sieves on disparities length and three successive sieves on disparities direction, we obtain the small set of good matches needed for fundamental matrix estimation. The two images below show the raw and filtered matches obtain through this process : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-1.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-3.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Having good matches to perform fundamental matrix estimation, a second set of keypoints is generated on both images using SIFT with parameters ensuring a large collection of keypoints. The second set of keypoints is shown for both image on the following images : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-1-2.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/key-2-2.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Flann algorithm is then used to extract matches from the second set of keypoints. The sieve implemented in <i>feature-match-ff</i> is then applied on this second set of matches using the filtered first set of matches for fundamental matrix estimation. The two images below show the raw matches obtained through the second set of keypoints and the result of the fundamental matrix filter : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-2.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-match-ff/match-4.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
One can see how it is possible to extract reasonable amount of good matches using this process. Mismatches will of course always remains and lead to outliers. Complementary statistical sieves can also be applied after fundamental matrix filtering to remove the remaining outliers.
</p>

<p align="justify">
The images that show matches are obtained using <a href="https://github.com/FoxelSA/feature-suite/wiki/feature-match-view_v0.2">feature-match-view</a> software.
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
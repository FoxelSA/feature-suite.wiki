## Overview

<p align="justify">
The <i>feature-image-expose</i> software is used for image exposure correction. The exposure correction is performed through statistical quantities modification of the image histogram. The process simply fit the statistical quantities of the chromatic values according on the provided parameters.
</p>

<p align="justify">
In addition, this software allows also to display the histogram statistical quantities on the standard output for analysis purpose.
</p>

## Usage

<p align="justify">
The <i>feature-image-expose</i> software expect the following parameters. Starting with the execution switches : 
</p>

    --set -e

    If this execution switch is provided, the software performs the
    histogram correction and write the result on the specified
    output image file.

    --get -g

    If this switch is provided, the software analysis the image
    histogram value and display them on the standard output. The
    image is then left unchanged.

<p align="justify">
The stream arguments and parameters are : 
</p>

    --input -i

    Path of the input image.

    --output -o

    Path of the output image if the '--set' is provided.

<p align="justify">
Exposure correction arguments and parameters are : 
</p>

    --mean -m

    Mean of the chromatic values of the desired output image.

    --stdd -s

    Standard deviation of the chromatic values of the desired output
    image.

## Demonstration

<p align="justify">
Considering m<sub>img</sub> as the input image histogram mean and s<sub>img</sub> as the histogram standard deviation, the exposure correction proceed to the following correction : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;H' = ( ( H - m<sub>img</sub> ) s<sub>img</sub><sup>-1</sup> ) s<sub>cor</sub> + m<sub>cor</sub>

<p align="justify">
where m<sub>cor</sub> and s<sub>cor</sub> are the provided mean and standard deviation, respectively, H being the image histogram. In other word, the correction transform the histogram in order to align its mean and standard deviation to the provided values.
</p>

<p align="justify">
Considering the following rectilinear image extracted from a panorama taken using an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> camera in Geneva : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-expose/rectilinear-1.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
and asking the histogram statistical quantities leads the the following output : 
</p>

    172.829
    70.3792

<p align="justify">
Asking for an exposure correction using respectively 192 and 96 as mean and standard deviation produce the following image result : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-expose/exposure-1.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Using 128 and 70 for respectively mean and standard deviation gives the following results : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-expose/exposure-2.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Setting the standard deviation to 256 without modifying the mean value leads to the following result : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-expose/exposure-3.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Changing the histogram mean value to 128 without touching the standard deviation has the following results : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/feature-suite/blob/master/doc/image/release-v0_2/feature-image-expose/exposure-4.jpg?raw=true"height="256" width="256">
</p>

<p align="justify">
Modifying only the mean value has constituencies on the color balance because some value are shifted out of the component range, leading to range clamping.
</p>

<p align="justify">
One understand easily that exposure correction can lead to strong image deterioration. Both mean and standard deviation used should not differ to much from the original image statistical quantities.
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
## Overview - feature-suite 0.2

<p align="justify">
The <i>feature-suite</i> provides tools in the context of automatic image matching. The suite is separated into small softwares that solve a specific part of the problem. It is designed so in order to perform research using each software as a brick of the overall solver.
</p>

## Presentation

<p align="justify">
The presentation of the <i>feature-suite</i> is made through the small softwares it provides. Each software is presented through a dedicated page that gives an overview of the task it solve, the details of parameters and a small demonstration of its results. The following pages give access to documentation on image transformation features : 
</p>

* [feature-image-equal](feature-image-equal_v0.2) <br>
* [feature-image-expose](feature-image-expose_v0.2) <br>
* [feature-image-gray](feature-image-gray_v0.2)

<p align="justify">
The following pages are related to the keypoints extraction softwares implemented in the suite : 
</p>

* [feature-key-SIFT](feature-key-SIFT_v0.2) <br>
* [feature-key-SURF](feature-key-SURF_v0.2) <br>
* [feature-key-view](feature-key-view_v0.2)

<p align="justify">
The following pages document the softwares of the suite that are related to features matching : 
</p>

* [feature-match-sieve](feature-match-sieve_v0.2) <br>
* [feature-match-ff](feature-match-ff_v0.2) <br>
* [feature-match-SIFT](feature-match-SIFT_v0.2) <br>
* [feature-match-SURF](feature-match-SURF_v0.2) <br>
* [feature-match-view](feature-match-view_v0.2)

<p align="justify">
The following page gives access to the documentation of the standard output files manipulation tool : 
</p>

* [feature-file-concat](feature-file-concat_v0.2)

<p align="justify">
Because keypoints generator and matcher are separate softwares, <i>ASCII</i> files are use for communication between them. The following page gives the file format standards : 
</p>

* [Feature file standard](Feature file standard_v0.2)

## Development

<p align="justify">
The <i>feature-suite</i> current release is 0.2 (v0.2). The master branch contains the current beta version. Read the <a href="https://github.com/FoxelSA/feature-suite/wiki/Development">development logs</a> for more information and documentation about the current state of the master branch.
</p>

## Dependencies

<p align="justify">
The <i>feature-suite</i> comes with the following package (Ubuntu 14.04 LTS) dependencies : 
</p>

* __libgtk2.0-dev__

<p align="justify">
the following external dependencies : 
</p>

* __OpenCV 2.4.9__ <[OpenCV repository](http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/)>

<p align="justify">
Documentation is built using doxygen.
</p>

## Compilation

<p align="justify">
To clone the repository, use the command : 
</p>

    $ git clone https://github.com/FoxelSA/feature-suite.git
    $ cd feature-suite
    $ git checkout v0.2

<p align="justify">
To build sub-modules and binaries with make, use the command : 
</p>

    $ make clean-all && make [OPENMP=false]

<p align="justify">
To rebuild the binaries without rebuilding sub-modules : 
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
To rebuild sub-modules only, use the command : 
</p>

    $ make clean-modules && make modules [OPENMP=false]

<p align="justify">
To generate the documentation, use the command : 
</p>
    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall
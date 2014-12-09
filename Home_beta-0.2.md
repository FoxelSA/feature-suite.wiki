## Overview - feature-suite 0.2

The _feature-suite_ provides tools in the context of automatic image matching. The suite is separated into small softwares that solve a specific part of the problem. It is designed so in order to perform research using each software as a brick of the overall solver.

## Presentation

The presentation of the _feature-suite_ is made through the small softwares it provides. Each software is presented through a dedicated page that gives an overview of the task it solve, the details of parameters and a small demonstration of its results. The following pages give access to documentation on image transformation features : 

* [feature-image-equal](feature-image-equal_beta 0.2) <br>
* [feature-image-expose](feature-image-expose_beta 0.2) <br>
* [feature-image-gray](feature-image-gray_beta 0.2)

The following pages are related to the keypoints extraction softwares implemented in the suite : 

* [feature-key-SIFT](feature-key-SIFT_beta 0.2) <br>
* [feature-key-SURF](feature-key-SURF_beta 0.2) <br>
* [feature-key-view](feature-key-view_beta 0.2)

The following pages document the softwares of the suite that are related to features matching : 

* [feature-match-sieve](feature-match-sieve_beta 0.2) <br>
* [feature-match-ff](feature-match-ff_beta 0.2) <br>
* [feature-match-SIFT](feature-match-SIFT_beta 0.2) <br>
* [feature-match-SURF](feature-match-SURF_beta 0.2) <br>
* [feature-match-view](feature-match-view_beta 0.2)

The following page gives access to the documentation of the standard output files manipulation tool : 

* [feature-file-concat](feature-file-concat)

Because keypoints generator and matcher are separate softwares, ASCII files are use for communication between them. The following page gives the file format standards : 

* [Feature file standard](Feature file standard)

## Development

The _feature-suite_ current release is 0.2 (v0.2). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _feature-suite_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __libgtk2.0-dev__

the following external dependencies : 

* __OpenCV 2.4.9__ <[OpenCV repository](http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/feature-suite.git
    $ cd feature-suite
    $ git checkout v0.2

To build sub-modules and binaries with make, use the command : 

    $ make clean-all && make [OPENMP=false]

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build [OPENMP=false]

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules [OPENMP=false]

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall
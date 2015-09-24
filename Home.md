## Overview - feature-suite 0.1

The _feature-suite_ provides tools in the context of automatic image matching. The suite is separated into small softwares that solve a specific part of the problem. It is designed so in order to perform research using each software as a brick of the overall solver.

## Presentation

The presentation of the _feature-suite_ is made through the small softwares it provides. Each software is presented through a dedicated page that gives an overview of the task it solve, the details of parameters and a small demonstration of its results. The following pages give access to documentation on image transformation features : 

* [feature-image-equal](feature-image-equal_v0.1) <br>
* [feature-image-expose](feature-image-expose_v0.1) <br>
* [feature-image-gray](feature-image-gray_v0.1)

The following pages are related to the keypoints extraction softwares implemented in the suite : 

* [feature-key-SIFT](feature-key-SIFT_v0.1) <br>
* [feature-key-SURF](feature-key-SURF_v0.1) <br>
* [feature-key-view](feature-key-view_v0.1)

The following pages document the softwares of the suite that are related to features matching : 

* [feature-match-sieve](feature-match-sieve_v0.1) <br>
* [feature-match-ff](feature-match-ff_v0.1) <br>
* [feature-match-SIFT](feature-match-SIFT_v0.1) <br>
* [feature-match-SURF](feature-match-SURF_v0.1) <br>
* [feature-match-view](feature-match-view_v0.1)

The following page gives access to the documentation of the standard output files manipulation tool : 

* [feature-file-concat](feature-file-concat_v0.1)

Because keypoints generator and matcher are separate softwares, ASCII files are use for communication between them. The following page gives the file format standards : 

* [Feature file standard](Feature file standard_v0.1)

## Development

The _feature-suite_ current release is 0.1 (v0.1). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _feature-suite_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__
* __libgtk2.0-dev__

and the following external dependencies : 

* __OpenCV 2.4.9__ <[OpenCV repository](http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/feature-suite.git
    $ cd feature-suite
    $ git checkout v0.1

To build the binaries using make, use the command : 

    $ make clean && make

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.
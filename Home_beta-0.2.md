## Overview - feature-suite beta 0.2 (master)

The _feature-suite_ provides tools in the context of automatic image matching. The suite is separated into small softwares that solve a specific part of the problem. It is designed so in order to perform research using each software as a brick of the overall solver.

## Presentation

The presentation of the _feature-suite_ is made through the small softwares it provides. Each software is presented through a dedicated page that gives an overview of the task it solve, the detail of parameters and a small demonstration of its results.

Presentation : image transformation

* [feature-image-equal](feature-image-equal) <br>
* [feature-image-expose](feature-image-expose) <br>
* [feature-image-gray](feature-image-gray)

Presentation : image keypoints

* [feature-key-SIFT](feature-key-SIFT) <br>
* [feature-key-SURF](feature-key-SURF) <br>
* [feature-key-view](feature-key-view)

Presentation : image matches

* [feature-match-sieve](feature match sieve_beta 0.2) <br>
* [feature-match-ff](feature match ff_beta 0.2) <br>
* [feature-match-SIFT](feature-match-SIFT) <br>
* [feature-match-SURF](feature-match-SURF) <br>
* [feature-match-view](feature-match-view)

Presentation : file operations

* [feature-file-concat](feature-file-concat)

Because keypoints generator and matcher are separate softwares, ASCII files are use for communication between them. The following page gives the file format standards : 

* [Feature file standard](Feature file standard)

## Development

The _feature-suite_ current release is 0.1 (v0.1). The master branch contains the beta 0.2 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _feature-suite_ comes with the following dependencies : 

* __OpenCV 2.4.6__ <[opencv repository](https://github.com/Itseez/opencv/tree/2.4.6)>

Documentation is build using doxygen : 

* __doxygen__ <[doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/feature-suite.git
    $ cd feature-suite

To build the binaries using make, use the command : 

    $ make clean && make all

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.
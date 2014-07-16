## Overview

The feature-suite provides tools in the context of automatic image matching. The suite is separated into small softwares that solve a specific part of the problem. It is designed so in order to perform research using each software as a brick of the overall solver.

## Presentation



## Dependencies and compilation

The feature-suite require the GNU g++ compiler and make to build the binaries. Library dependencies can be found in the [copyright](https://github.com/FoxelSA/norama-suite/blob/master/COPYRIGHT.md) file. The documentation is generate using doxygen through make.

To build the binaries using make, use the command : 

	make clean && make all

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.

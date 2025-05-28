# Pre-requisites

**UBF2D** uses [TECIO](https://tecplot.com/2021/06/10/what-is-tecio-2/) libraries for CFD data I/O.

You must have a TECIO library installation before compiling **UBF2D** on your machine.

Please download and install your TECIO library from the following [page](https://tecplot.com/products/tecio-library/).


For some (no more used) features, MTL4 libraries are also linked to **UFB2D**.

They can be downloaded from the following [page](https://github.com/simunova/mtl4).

# Configuration (manual)
No auto-config tool is provided. You must manually modify include paths to external libraries in all *.cpp* and *.h* files.

In particular, the default paths to TECIO library header (*/usr/local/apps/tecplot2022r1/360ex_2022r1/include/TECIO.h*) and to MTL4 headers (*/u1/mima619/MTL4_GITHUB/trunk/boost/numeric/mtl/mtl.hpp* and */u1/mima619/MTL4_GITHUB/trunk/boost/numeric/itl/itl.hpp*) must be adapted to your current libraries installation, according to [pre-requisites](#pre-requisites).

Similarly, paths to TECIO and MTL4 libraries must be also modified in the supplied Makefile (*TECIOLIBS* and *MTL4LIBS* variables), before [compilation](#compilation).

# Compilation
Compilation steps can be accomplished through the standard make tool on Linux-based platforms.

A sample *Makefile* is provided in the repository, including standard options to build the **UBF2D** executable, as well as its debug version **UBF2D_dgb** which include flags to perform bounds checking on memory arrays (execution is much slower in this case).

The standard compiler specified in the Makefile is *Intel icc version 19.1.3.304*. Compilation using *GNU gcc* was also tested successfully (although the Makefile should be slightly modified in this case).

Insallation occurs by default in the build directory, with the provided settings.
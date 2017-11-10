# Installation

The AllScale runtime uses CMAKE as underlying build tool,
being familiar with the basic usage CMAKE is recommended.

The AllScale runtime is built on HPX. 
In order to build HPX as the necessary requirement, please refer to either
 
***

**HPX Wiki:**
https://github.com/STEllAR-GROUP/hpx/wiki/HPX-Resource-Guide

**HPX Documentation:**
https://stellar-group.github.io/hpx/docs/html/hpx.html

***

The AllScale runtime is using the AllScale API as well, please refer to it's wiki:

https://github.com/allscale/allscale_api/wiki



### Build instructions for AllScale Runtime (MacOS, Linux)

Once HPX has been built, you need to checkout the current master of the AllScale runtime:

`git clone https://github.com/allscale/allscale_runtime.git`


Then, create a build directory

`cd allscale_runtime`

`mkdir build`

`cd build`

Let CMAKE handle configuration of the build:








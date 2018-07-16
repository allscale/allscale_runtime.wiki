*  GCC cross-compiler for ARM:
Charles Gillan prepared the script for compiling GCC 6.4.0 and a number of prerequisites. They are available here:

https://gist.github.com/KADichev/ff510fc1431556b725c9f00a274d9faa

*  Cross compile HPX requirements:
 * *  Download Boost (1.67.0 used), and compile it as follows:
`sudo ./b2 install -a toolset=gcc-arm architecture=arm abi=aapcs address-model=64 -j20 --prefix=/opt/cross/boost`
 * * Download hwloc 1.11.3 (later hwloc is not binary compatible and will fail with HPX!) and cross-compile it for ARM:
  `CC=/opt/cross/bin/aarch64-linux-gcc CXX=/opt/cross/bin/aarch64-linux-g++  ./configure --prefix=/opt/cross/hwloc --host=aarch64-unknown-linux-gnu`
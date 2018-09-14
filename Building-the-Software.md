This is a parallel fast sweeping Eikonal solver based largely on the work of Noble, Gesret, and Belayouni (2014) and Detrixhe (2016).  The gist is that Noble et al. made a really nice finite difference stencil, particularly near the source, and Detrixhe developed some really nice parallelization strategies.  Being completely unoriginal I decided to slam the two things together with the hope being that a high-accuracy coarse grid and parallelization can both reduce the actual time required to perform a sweep.  

# Prerequisites
This is a fairly minimal library in terms of additional software requirements.  For visualization I save results to HDF5 archives and contextualize the archives with lightweight XML wrappers.  To perform the level-set reordering I use Boost's topoological sort (header file implementation only - no library required).  After that, everything is self-contained to C, C++, and Fortran 2008.  The core algorithms were written in Fortran because I find commercial Fortran compilers can generate pretty efficient code and Fortran is completely supported by MPI. To summarize, the required packages are:

 - A Fortran 2008 compliant Fortran compiler.
 - A C 2011 compliant C compiler.
 - [CMake](https://cmake.org/) v2.8 or greater.

Optionally, one should have 

 - A C++ 2011 compliant compiler and [Boost](https://www.boost.org/) for the graph reordering unit test.
 - MPI to build the MPI interface.
 - [HDF5](https://support.hdfgroup.org/HDF5/) and [libxml2](http://xmlsoft.org/) for file IO.
 - [Intel's Performance Primitives](https://software.intel.com/en-us/intel-ipp) for improved sorting.  

# Configuring CMake
 
Some example scripts are presented for configuring the CMake.

## Configuring With GCC

The MPI code isn't yet finished.  The best bet is to make a configuration script 

    #!/bin/sh
    if [ -f Makefile ]; then
       make clean
    fi
    if [ -f CMakeCache.txt ]; then
       echo "Removing CMakeCache.txt"
       rm CMakeCache.txt
    fi
    if [ -d CMakeFiles ]; then
       echo "Removing CMakeFiles"
       rm -rf CMakeFiles
    fi
    cmake ./ -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=./ \
    -DCMAKE_C_FLAGS="-O2 -g3 -Wall -std=c11" \
    -DCMAKE_CXX_FLAGS="-O2 -g3 -Wall" \
    -DCMAKE_Fortran_FLAGS="-g3 -O -Wall -fbounds-check" \
    -DBOOST_INCLUDE_DIR=/home/bakerb25/cpp/boost_1_64_0 \
    -DFTEIK_USE_H5=TRUE \
    -DFTEIK_USE_INTEL=TRUE \
    -DH5_C_INCLUDE_DIR=/home/bakerb25/C/hdf5-1.10.1_intel/include \
    -DIPP_LIBRARY="/opt/intel/ipp/lib/intel64_lin/libipps.so;/opt/intel/ipp/lib/intel64_lin/libippvm.so;/opt/intel/ipp/lib/intel64_lin/libippcore.so" \
    -DIPP_INCLUDE_DIR=/opt/intel/ipp/include \
    -DH5_LIBRARY=/home/bakerb25/C/hdf5-1.10.1_intel/lib/libhdf5.so \
    -DXML2_INCLUDE_DIR=/usr/include/libxml2 \
    -DXML2_LIBRARY=/usr/lib/x86_64-linux-gnu/libxml2.so

then run it in the root source directory

    myCMakeConfigScript.sh

## Configuring With GCC and MPI
It is now possible to build the library with GCC.  To do this, someone might make a script like

    #!/bin/sh
    if [ -f Makefile ]; then
       make clean
    fi
    if [ -f CMakeCache.txt ]; then
       echo "Removing CMakeCache.txt"
       rm CMakeCache.txt
    fi
    if [ -d CMakeFiles ]; then
       echo "Removing CMakeFiles"
       rm -rf CMakeFiles
    fi
    cmake ./ -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=./ \
    -DFTEIK_USE_MPI=FALSE \
    -DMPI_C_COMPILER=/path/to/mpi/mpicc \
    -DMPI_C_INCLUDE_PATH=/path/to/mpi/include \
    -DMPI_C_LIBRARIES=/path/to/mpi/libmpi.so \
    -DMPI_Fortran_COMPILER=/home/path/to/mpi/mpif90 \
    -DMPI_Fortran_INCLUDE_PATH=/path/to/mpi/include \
    -DMPI_Fortran_LIBRARIES=/path/to/mpi/libmpi.so \
    -DCMAKE_C_FLAGS="-O2 -g3 -Wall -std=gnu99" \
    -DCMAKE_CXX_FLAGS="-O2 -g3 -Wall" \
    -DCMAKE_Fortran_FLAGS="-g3 -O -Wall -fbounds-check" \
    -DBOOST_INCLUDE_DIR=/usr/include/boost/ \
    -DFTEIK_USE_H5=TRUE \
    -DFTEIK_USE_INTEL=FALSE \
    -DH5_C_INCLUDE_DIR=/usr/include \
    -DIPP_LIBRARY="/opt/intel/ipp/lib/intel64_lin/libipps.so;/opt/intel/ipp/lib/intel64_lin/libippvm.so;/opt/intel/ipp/lib/intel64_lin/libippcore.so" \
    -DIPP_INCLUDE_DIR=/opt/intel/ipp/include \
    -DH5_LIBRARY=/path/to/hdf5/libhdf5.so \
    -DXML2_INCLUDE_DIR=/path/to/xml2/include \
    -DXML2_LIBRARY=/path/to/xml2/libxml2.so \
    -DINIPARSER_INCLUDE_DIR=/path/to/iniparser/include \
    -DINIPARSER_LIBRARY=/path/to/iniparser/libiniparser.a

## Configuring With the Intel compiler
To compile with the Intel compiler suite one could modify the following script

    #!/bin/sh
    export CC=icc
    export CXX=icpc
    export FC=ifort
    export F90=ifort
    if [ -f Makefile ]; then
       make clean
    fi
    if [ -f CMakeCache.txt ]; then
       echo "Removing CMakeCache.txt"
       rm CMakeCache.txt
    fi
    if [ -d CMakeFiles ]; then
       echo "Removing CMakeFiles"
       rm -rf CMakeFiles
    fi
    cmake ./ -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=./ \
    -DCMAKE_C_COMPILER=/opt/intel/bin/icc \
    -DCMAKE_CXX_COMPILER=/opt/intel/bin/icpc \
    -DCMAKE_Fortran_COMPILER=/opt/intel/bin/ifort \
    -DFTEIK_USE_MPI=TRUE \
    -DMPI_C_COMPILER=/opt/intel/impi/2017.1.132/bin64/mpiicc \
    -DMPI_C_INCLUDE_PATH=/opt/intel/impi/2017.1.132/include64 \
    -DMPI_C_LIBRARIES=/opt/intel/impi/2017.1.132/lib64/libmpi.so \
    -DMPI_Fortran_COMPILER=/opt/intel/impi/2017.1.132/bin64/mpiifort \
    -DMPI_Fortran_INCLUDE_PATH=/opt/intel/impi/2017.1.132/include64 \
    -DMPI_Fortran_LIBRARIES=/opt/intel/impi/2017.1.132/lib64/libmpifort.so \
    -DCMAKE_C_FLAGS="-O2 -g3 -qopenmp -Wall" \
    -DCMAKE_CXX_FLAGS="-O2 -g3 -qopenmp -Wall" \
    -DCMAKE_Fortran_FLAGS="-g2 -O3 -qopenmp -xHOST -ipo -warn unused -W 1 -align array64byte" \
    -DBOOST_INCLUDE_DIR=/home/bakerb25/cpp/boost_1_64_0 \
    -DFTEIK_USE_H5=TRUE \
    -DFTEIK_USE_INTEL=TRUE \
    -DH5_C_INCLUDE_DIR=/home/bakerb25/C/hdf5-1.10.1_intel/include \
    -DIPP_LIBRARY="/opt/intel/ipp/lib/intel64_lin/libipps.so;/opt/intel/ipp/lib/intel64_lin/libippvm.so;/opt/intel/ipp/lib/intel64_lin/libippcore.so" \
    -DIPP_INCLUDE_DIR=/opt/intel/ipp/include \
    -DH5_LIBRARY=/home/bakerb25/C/hdf5-1.10.1_intel/lib/libhdf5.so \
    -DXML2_INCLUDE_DIR=/usr/include/libxml2 \
    -DXML2_LIBRARY=/usr/lib/x86_64-linux-gnu/libxml2.so

# Compiling the Software

After cmake has been successfully configured one would type

    make

in the root source directory to compile the software.

# Doxygen

The developer-level documentation can be made by typing

     doxygen Doxyfile

in the root source directory.
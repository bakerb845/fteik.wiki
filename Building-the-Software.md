This is a parallel fast sweeping Eikonal solver based largely on the work of Noble, Gesret, and Belayouni (2014) and Detrixhe (2016).  The gist is that Noble et al. made a really nice finite difference stencil, particularly near the source, and Detrixhe developed some really nice parallelization strategies.  Being completely unoriginal I decided to slam the two things together with the hope being that a high-accuracy coarse grid and parallelization can both reduce the actual time required to perform a sweep.  

# Prerequisites
This is a fairly minimal library in terms of additional software requirements.  For visualization I save results to HDF5 archives and contextualize the archives with lightweight XML wrappers.  To perform the level-set reordering I use Boost's topoological sort (header file implementation only - no library required).  After that, everything is self-contained to C, C++, and Fortran 2008.  The core algorithms were written in Fortran because I find commercial Fortran compilers can generate pretty efficient code and Fortran is completely supported by MPI. To summarize, the required packages are:

 - Fortran 2008
 - C 2011
 - C++ 2014
 - MPI
 - CMake
 - HDF5 1.10.1
 - libxml2
 - Boost

Optionally, one can potentially improve sorting with Intel's Performance Primitives.  

# Building 
I'm not a huge fan of CMake.  But I've descended on a strategy that can yield Makefiles that work with the effort of editing a Makefile.inc.  To do this I configure CMake with a configuration script:

    #!/bin/sh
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
    -DCMAKE_C_FLAGS="-O2 -g3 -qopenmp -Wall -qopt-report=5" \
    -DCMAKE_CXX_FLAGS="-O2 -g3 -qopenmp -Wall" \
    -DCMAKE_Fortran_FLAGS="-g2 -O3 -qopenmp -xHOST -ipo -warn unused -WB -W 1 -align array64byte -qopt-report=4" \
    -DBOOST_INCLUDE_DIR=/home/bakerb25/cpp/boost_1_64_0 \
    -DFTEIK_USE_H5=TRUE \
    -DFTEIK_USE_INTEL=TRUE \
    -DH5_C_INCLUDE_DIR=/home/bakerb25/C/hdf5-1.10.1_intel/include \
    -DIPP_LIBRARY="/opt/intel/ipp/lib/intel64_lin/libipps.so;/opt/intel/ipp/lib/intel64_lin/libippvm.so;/opt/intel/ipp/lib/intel64_lin/libippcore.so" \
    -DIPP_INCLUDE_DIR=/opt/intel/ipp/include \
    -DH5_LIBRARY=/home/bakerb25/C/hdf5-1.10.1_intel/lib/libhdf5.so \
    -DXML2_INCLUDE_DIR=/usr/include/libxml2 \
    -DXML2_LIBRARY=/usr/lib/x86_64-linux-gnu/libxml2.so

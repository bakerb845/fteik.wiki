This is a parallel fast sweeping Eikonal solver based largely on the work of Noble, Gesret, and Belayouni (2014) and Detrixhe (2016).  The gist is that Noble et al. made a really nice finite difference stencil, particularly near the source, and Detrixhe developed some really nice parallelization strategies.  Being completely unoriginal I decided to slam the two things together with the hope being that a high-accuracy coarse grid and parallelization can both reduce the actual time required to perform a sweep.  

# Prerequisites
This is a fairly minimal library in terms of additional software requirements.  For visualization I save results to HDF5 archives and contextualize the archives with lightweight XML wrappers.  To perform the level-set reordering I use Boost's topoological sort (header file implementation only - no library required).  After that, everything is self-contained to C, C++, and Fortran 2008.  The core algorithms were written in Fortran because I find commercial Fortran compilers can generate pretty efficient code and Fortran is completely supported by MPI. To summarize, the required packages are:

 - Fortran 2008
 - C 2011
 - C++ 2014
 - HDF5 1.10.1
 - MPI


# Building 


# Thinking Object Oriented

A large departure from the original fteik code is that we can no longer solver the Eikonal equation on-the-fly.  The main reason is that to achieve vectorization and shared memory parallelism a finite-difference graph must be created and reordered with a level scheduling method (e.g., Saad 2003 pg 397 and Detrixhe et. al. 2014).  The consequence is that the user agrees that the cost of initialization will be amortized by the solution phase; thus if you are solving Eikonal equation only once then you should consider using the legacy solver.  The other motivation for obfuscation is that there are things that the user will find confusing.  For example, the distribution of MPI processes or the memory alignment of certain arrays; both things that can be subtle, mind-numbing, and result in catastrophic failures.  Consequently, I tend to prefer object oriented programming for this application because the alternative yields code that is minimally faster and maximally more difficult to use.

This being said, the user must now perform a few tasks to use the Fortran solver.  The C pseudo-code would look as follows:

    #include <fteik_fortran.h>
    // Initialize the solver with the grid-size, origin, grid spacing, number of FSM iterations,
    // and spherical to Cartesian cutoff.  This should be done only at the beginning of the program.
    fteik_solver_initializeF(&nz, &nx, &ny, 
                             &z0, &x0, &y0,
                             &dz, &dx, &dy,
                             &nsweep, &eps, &ierr);
    // Set the velocity model (this can be done as many times as desired).
    fteik_solver_setVelocityModel64fF(&ncell, vel, &ierr);
    // Set the source location in the velocity model (this can be done as many times as desired)
    fteik_solver_setSources64fF(1, &zs, &xs, &ys, &ierr);
    // Solve the Eikonal equation for source 1 using the level-set method
    fteik_solver_solveSourceLSMF(1, &ierr);
    // Extract the solution for the given source / velocity model pair
    fteik_solver_getTravelTimes64fF(&ngrd, tt, &ierr);
    // Finalize the solver.  This should be done at the end of the application.
    fteik_solver_finalizeF();

Things to keep in mind, the initialization and finalization should only be performed once; at the beginning and end of the program respectively.  Conversely, many sources and velocity models can be set.  However, when a source or velocity model is set it overwrites the sources or velocity model in memory.


# Thinking Object Oriented

A large departure from the original fteik code is that we can no longer solver the Eikonal equation on-the-fly.  The main reason is that to achieve vectorization and shared memory parallelism a finite-difference graph must be created and reordered with a level scheduling method (e.g., Saad 2003 pg 397 and Detrixhe et. al. 2014).  The consequence is that the user agrees that the cost of initialization with be amortized by the solution phase; thus if you are solving one Eikonal problem only then you should use the legacy solver.  Additionally, there are things that the user will find confusing.  For example, the distribution of MPI processes or the memory alignment of certain arrays; both things that can be subtle, mind-numbing, and result in catastrophic failures.  Consequently, I tend to prefer obfuscation through object oriented programming because the alternative yields code that is minimally faster and maximally more difficult to use.

The user must perform a few tasks to use the Fortran solver.  The C pseudo-code would look as follows:

    #include <fteik_fortran.h>
    // Initialize the solver with the grid-size, origin, grid spacing, number of FSM iterations,
    // and spherical to Cartesian cutoff.  This should be done only at the beginning of the program.
    fteik_initializeF(&nz, &nx, &ny, 
                      &z0, &x0, &y0,
                      &dz, &dx, &dy,
                      &nsweep, &eps, &ierr);
    // Set the velocity model (this can be done as many times as desired).
    fteik_setVelocityModel64fF(&ncell, vel, &ierr);
    // Set the source locations in the velocity model (this can be done as many times as desired)
    fteik_setSourceLocationF(&zs, &xs, &ys, &ierr);
    // Solve the Eikonal equation
    fteik_solveEikonalLSMF(&ierr);
    // Extract the solution for the given source / velocity model pair
    fteik_getTravelTimes64fF(&ngrd, tt, &ierr);
    // Finalize the solver.  This should be done at the end of the application.
    fteik_finalizeF();

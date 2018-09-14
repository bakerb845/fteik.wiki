# Python

Python3 bindings are available to interface to the xcloc library.  Unless the library path is explicitly specified then it is important to understand that Python will scrape the system's load library path, LD\_LIBRARY\_PATH, in attempt to find the xcloc shared library.  After the library is obtained a [ctypes](https://docs.python.org/3/library/ctypes.html) interface is used to directly call xcloc. 

## Prerequisites

The following items are required to use the Python interface.

1. [Python 3.x](https://www.python.org/downloads/)
2. [ctypes](https://docs.python.org/3/library/ctypes.html)
3. [SciPy](https://www.scipy.org/) with a fully functioning [NumPy](http://www.numpy.org/).

The following libraries are recommended but not required

1. [matplotlib](https://matplotlib.org/) for plotting in Python.

## Setting Up Your Environment

After installing xcloc and setting the LD\_LIBRARY\_PATH in the bashrc, e.g,.

    LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/path/to/fteik/lib
    export LD_LIBRARY_PATH

At the moment there is no setup.py.  To use the Python modules from any directory it will also be necessary to update the PYTHONPATH by adding 

    PYTHONPATH=${PYTHONPATH}:/path/to/fteik/python
    export PYTHONPATH

to the bashrc.  At this point one should now be ready to use the Python bindings.

TODO: There is currently no setup.py! 

## A 2D Example

Python is by far the easiest way to learn how to use fteik.  Here, a 2D simulation is considered and key steps highlighted.  TODO link to code

### Initialize fteik

The first task is to initialize the fteik Python class.  This can be done by 

     from fteik2d import fteik2d
     fteik2d = fteik2d()
     xcloc.initialize(dt, npts, ngrd, nsignals=nsignals)

### Creating a Physical Model

The next task is to define the physical model.  This is done once on startup.  This is a relatively expensive task as there is some graph reordering happening behind the scenes to define the level-set method sweep orderings.

     nx = 101
     nz = 101
     dx = 10.0
     dy = 1.0
     dz = 10.0
     fteik2d.initialize(nx, nz, dx, dz, verbose=3)

### Creating a Velocity Model

fteik is designed so that many velocity models can be input without re-initializing the class.  The 2D model increases +x to the right and +z down.  For simplicity, the velocity model is made homogeneous.

     vconst = 5000.0 # Constant velocity in m/s.
     vel = zeros([nz,nx]) + vconst
     fteik2d.setVelocityModel(vel) 

### Setting the Source List

fteik can set sources on-the-fly which can be useful in tomography.  Setting sources is required otherwise the solver will have no initial condition.  A list can be set as follows

     xsrc = 0 + (nx - 1)*dx/4.0 # source position in meters; 0 indicates x0=0
     zsrc = 0 + (nz - 1)*dz/4.0 # source position in meters; 0 indicates z0=0
     fteik2d.setSources(xsrc, zsrc)

### Setting the Receiver List

fteik can also can set receivers on-the-fly.  Setting receivers is optional.  A list of receivers distributed along the free surface can be specified as follows.

     nrec = 11
     xrec = linspace((nx-1)*dx*0.2, (nx-1)*dx*0.8, nrec)
     zrec = zeros(nrec)
     fteik2d.setReceivers(xrec, zrec)

### Solving the Eikonal Equation

Now that the velocity model and source is set the eikonal equation is solved with the level-set fast marching method 

     fteik2d.solveLSM() 

### Getting the Travel Times at Receivers

Typically, one will want the travel times at receivers.  If the receiver list has been set and then after the solution phase one can obtain the travel times with

     ttrec = fteik2d.getTravelTimes()

### Getting the Travel Time Field

For other applications, like in computing reciprocity travel time fields, the travel time field is desired.  It can be obtained with 

     ttfield = fteik2d.getTravelTimeField()

### Finalizing the Solver

When finished using the solver the memory can be released by specifying

    fteik2d.free()


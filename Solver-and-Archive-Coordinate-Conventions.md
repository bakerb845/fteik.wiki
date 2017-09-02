# Getting Oriented in the Solver

The internal solver uses a right-handed system where z increases downward from the surface.  In this case 
 - +x is from west to east
 - +y is from north to south
 - +z is downward from the surface

In time conversion routines will be made available so that the user can simply drop models into the solver.  

# Getting Oriented in the HDF5 Output

The HDF5 file is used an archive for velocity models and travel-time fields.  A corresponding [XDMF](http://www.xdmf.org/index.php/Main_Page) file is created to contextualize the data and allow the HDF5 file contents to be plotted via [ParaView](https://www.paraview.org/).  This file is plotted in the __same__ coordinate system as the solver.  However, XDMF requires that the HDF5 archive be stored in row-major (z,y,x) format where 

  - z is the slowest changing direction
  - y is the intermediate direction
  - x is the fastest direction

This is distinctly different than the internal solver storage scheme which, in row-major ordering, uses a (z, x, y) convention.  For this reason is recommended to use the Fortran90 accessors when specifying a velocity model or extracting a travel-time model.

 


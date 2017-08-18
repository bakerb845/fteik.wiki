# Algorithmic Details

This section is an overview of algorithmic details that produce parallel code in the solver.

## Level Scheduling

There are three levels of parallelism.  The lowest level is vectorization (register level), the intermediate is shared memory parallelism (computer node level), and the highest level is distributed memory parallelism (network level).  Level scheduling is interested in expediting the solution at the vector and shared memory level by removing graph dependencies.  Understanding that each fast sweeping direction is a Gauss-Seidel iteration (e.g., Zhao 2004) the goal is to parallelize the forward solve phase Lx = y where L is a lower-triangular matrix.  Because all nodes updated in each level are independent of one another the solve for each level can be performed concurrently.  In terms of sparse matrix-algebra the solution phase looks like

More intuitively, one can think of the level scheduling geometrically.  Detrixhe et al. (2014) reorder the 2D  finite-difference graph with a Cuthill Mckee ordering so that the levels are given by 

![Natural and Cuthill McKee ordering.  Figure from Detrixhe, 2013]
(https://github.com/bakerb845/fteik/blob/master/doxygen/sweeping12.png)
!Natural and Cuthill McKee ordering.  Figure from Detrixhe, 2013.](https://github.com/bakerb845/fteik/blob/master/doxygen/sweeping12.png)


[Natural sweep ordering from left to right and bottom to top and level-scheduling sweep ordering.  This ordering is the result of a Cuthill-McKee ordering.  Figure from Detrixhe et al. 2013.]

To make the point clear, recall that each sweep fundamentally seeks to perform a forward solution phase (though the solve is non-linear).  The equivalent mechanics of the level-scehduling fast sweeping method can be visualized in matrix notation by  considering
![Natural and level-scheduling order.  Figure from Saad, 2003.](https://github.com/bakerb845/fteik/blob/master/doxygen/levelOrdering.png)
[Natural and level-scheduling order.  Notice with that in the level-scheduling order there are 8 levels.  The elimination proceeds such that all elements in the first level can be solved for concurrently.  The coefficients for the first level can then be used to concurrently solve for the coefficients in the second level.  The coefficients from the first and second level can then be used to concurrently solve for the coefficients in the third level and so forth.  Figure form Saad, 2002.]

where each diagonal blue line is a level with travel times that can be updated independently.  

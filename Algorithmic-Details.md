# Algorithmic Details

This section is an overview of algorithmic details that produce parallel code in the solver.

## Level Scheduling

There are three levels of parallelism.  The lowest level is vectorization (register level), the intermediate is shared memory parallelism (computer node level), and the highest level is distributed memory parallelism (network level).  Level scheduling is interested in expediting the solution at the vector and shared memory level by removing graph dependencies.  Understanding that the fast sweeping method is a Gauss-Seidel iteration the goal is to parallelize the speed of Lx = y where L is a lower-triangular matrix.  Because all nodes updated in each level are independent of one another the solve for each level can be performed concurrently.  In terms of sparse matrix-algebra the solution phase looks like

More intuitively, one can think of the level scheduling geometrically.  Detrixhe et al. (2014) reorder the 2D  finite-difference graph with a Cuthill Mckee ordering so that the levels are given by 

![](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwi5nfOw_NTVAhUns1QKHUy7BXsQjRwIBw&url=http%3A%2F%2Fwww.sciencedirect.com%2Fscience%2Farticle%2Fpii%2FS002199911200722X&psig=AFQjCNGLSVK1tE4n_EOfDo8WSq1Lzw4goA&ust=1502739864795015)

where each diagonal blue line is a level with travel times that can be updated independently.  

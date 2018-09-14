This is a parallel fast sweeping Eikonal solver based largely on the work of Noble, Gesret, and Belayouni (2014) and Detrixhe (2016).  The gist is that Noble et al. made a really nice finite difference stencil, particularly near the source, and Detrixhe developed some really nice parallelization strategies.  Being completely unoriginal I decided to slam the two things together with the hope being that a high-accuracy coarse grid and parallelization can both reduce the actual time required to perform a sweep as in Zhao, 2007.  


Here you can find information on
  - An overview of building the software package is described [here](https://github.com/bakerb845/fteik/wiki/Building-the-Software).
  - The underlying algorithms are described [here](https://github.com/bakerb845/fteik/wiki/Algorithmic-Details).
  - A typical usage pattern is described [here](https://github.com/bakerb845/fteik/wiki/Flow-of-Control)

# References

1. M. Noble, A. Gesret, and N. Belayouni, 2014.  Accurate 3-D finite difference computation of traveltimes in strongly heterogeneous media.  _Geophysical Journal International_, **199**, 1572-1585.
2. M. Detrixhe, F Gibou, and C Min, 2013.  A parallel fast sweeping method for the Eikonal equation. _Journal of Computational Physics_, __237__, 46-55.
3. H. Zhao, 2007.  Parallel implementations of the fast sweeping method, _Journal of Computational and Mathematics_, __25__, 421-429.


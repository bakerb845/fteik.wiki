# Event Location

Source location is an important facet of seismological applications.  Traditionally, this activity has been by a Geiger-like optimization method.  However, uncertainty analysis of linearized inversions can be dubious and the posterior probability distribution functions can quit complicated depending on the acquisition geometry and acquired picks (e.g., Tarantola pg. 255).  To ameliorate this deficiency global search methods (grid-search and Monte Carlo) have been devised.  Examples include Anthony Lomax's NonLinLoc and Myers' BayesLoc.  Because it is easy to implement and demonstrates excellent scaling properties the grid-search location technique is chosen.

# Decomposing the Communicator

![Example of decomposing a 12 process global communicator into 3 source group communicators.  Each source group communicator contains four processes.](https://github.com/bakerb845/fteik/blob/master/doxygen/locationCommunicationManagement.jpg)

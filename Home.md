The purpose of this project is to use **MPI parallel solver** that is accessible to user and which calls matlab in a single process setting.

The Matlab script is invoked using a single process. It calls mex function which spawns child processes and merges their communicator into new intracommunicator with them (which is equivalent to MPI_COMM_WORLD in the scenario that all processes would be started by mpirun at the very beginning). _However, even if we are launching a single process at the beginning we still need to launch matlab under mpirun (-np 1) so that proper infrastructure for later spawn is created._

Diagonal blocks are distributed to child processes that compute local contribution to Schur complement. These are reduced to master process that forms Schur complement and computes its part of solution, that is sent to child processes that finalize computation by computing solution of their part of the system.

There are couple of restriction and additional settings required in order to run the solver. For more info see README.txt

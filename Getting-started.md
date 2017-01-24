### Compiling
* Ensure that you have the right compiler [command for this?]
* Put the C++ files and makefile in the same folder
* Type make
* This should generate the executable called MSA-KMC.x

### Running
* Put the .qs file and the input file in the same folder
* Go into the .qs file and choose the number of processors
* Also in the input file, put the directory of the executable
* Run by typing qsub mpi_cpp.qs
* If you are not on Farber, configure your parallel environment and use the command mpiexec -n MSA-KMC.x
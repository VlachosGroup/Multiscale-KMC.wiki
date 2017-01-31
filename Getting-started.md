### Compiling
* Go into the folder with the C++ files and makefile.
* Type ```make```
* This should generate the executable called MSA-KMC.x

### Running with mpiexec
* Define your system in the input.txt file.
* Run accross n processors using ```mpiexec -n MSA-KMC.x```

### Running on Squidward
* Go into the .qs file and choose the number of processors
* Run by typing ```qsub mpi_cpp.qs```
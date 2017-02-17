* Download or clone the repository.
* Navigate to the folder with the version you want to run. Serial_run has the serial version while MPI_run has the parallel version.
* Type ```make``` to compile. This will generate an executable called MSA-KMC.x
* Open the input file network.in and modify it to the system you want to run. See the [input file format](https://github.com/VlachosGroup/MSA-KMC/wiki/Input-file-format) page for this.
* Run the executable. The parallel version must be run with ```mpiexec -n MSA-KMC.x```, where ```n``` is the number of processors.
* On squidward.che.udel.edu, it can be submitted as a batch job using ```qsub submit_serial.qs``` for the serial version or ```qsub mpi_cpp.qs``` for the parallel version.
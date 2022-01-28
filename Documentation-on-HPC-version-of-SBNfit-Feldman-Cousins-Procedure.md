# How to run the HPC Feldman Cousins Procedure with Docker Container  

In order to run the docker container, you will have to download and install a `Docker Desktop` in your local machine/laptop. To do this, please follow the Download and Install instruction at https://docs.docker.com/desktop/


Fermilab does not support Docker container as it exposes root access which leads to security issues. There is a possibility to use a FermiCloud node, as on this node, users have root access. They are usable only from FNAL network or through VPN, and user will be able to install the software needed to build docker containers and test them. This could be something to be pursued later, but in the example below, it is assumed that users have the `Docker Desktop` installed on their local machines.

1. Download the SBNfit framework from the forked branch: `git clone https://github.com/mayawos/whipping_star.git`
2. `cd whipping_star`
3. Checkout the hpc branch: `git checkout holger`
4. `cd hdf5examples`
In this directory, you will find a Dockerfile that can be used to build a docker image to perform the NuMU Disappearance fit, and the example tar.gz files that holds the numu disappearance CV, background, covariance matrices and oscillated spectrums as well as the example small.xml file to feed into the executable.
5. Copy the build root package tarball **root-6.14.06.tar.gz** into the same directory 
6. To build the docker image: `docker build . -t <docker_username>/<image_name>`
7. Assuming there’s no error when building the docker image, the docker image can be run as follow: `docker run -it -v $PWD:$PWD -w $PWD <docker_username>/<image_name> pureeigen -t NuMuDis -x /data/small.xml --core /data/NuMuDis_CV.SBNspec.root -b /data/NuMuDis_BKG_ONLY.SBNspec.root -c /data/NuMuDis.SBNcovar.root -i /data --mode 1 --xmin -1.0 --xmax 1.08 --xwidth 0.04 --ymin -2 --ymax 0.001 --ywidth 0.039 -u 1 --msg 100 -o test.h5`
```
Note about arguments:
-x	--xml			Input configuration .xml file for running the oscillation mode
-t	--tag			A unique tag to identify the oscillation mode (nue apperance/numu disappearance, both app/dis, etc )
	--core			rootfile containing the central value spectrum
-b	--background		rootfile containing the background spectrum
-c	--covmat		rootfile containing the covariance matrix
-i	--indir			path to the directory which contain the pre-oscillated spectrum rootfiles
	--mode    		What osc mode you want to run in (default to 0)
	--xmin			minimum value of the delta m^2 in the grid (fixed by input root files)
	--xmax			maximum value of the delta m^2 in the grid (fixed by input rootfiles)
	--xwidth		width of the grid in delta m^2 (fixed by input rootfiles)
	--ymin			minimum value of the sin^22theta in the grid
	--ymax			maximum value of the sin^22theta in the grid
	--ywidth		width of the grid in sin^22theta
-u	--nuniverse		number of toy-experiments
	--msg 			print a progress message every m gridpoints on rank 0 to stderr
-o	--output       		Output filename formatted as hdf5 file (.h5)
```

9. Once the docker image has been completed, an hdf5 file containing the results of the FC procedure. A preliminary python script to run the read output file can be found in **whipping_star/hdf5examples/Prototype/sbnPlotMod.py**. To run:  `python ProtoType/sbnPlotMod.py test.h5 out_test 90`
```
Note on arguments:
- first argument: input files
- second argument: output filename (png image)
- third argument: percentile to be applied to the contour plot.
```

## Enabling Parallel Run Using OpenMPI
1. Download `OpenMPI` (if it’s not installed yet on laptop): https://www.open-mpi.org/software/ompi/v4.1/
2. Add mpirun -np ${number of rank/thread} to the docker command above. For example, to enable the code to run on 4 ranks in parallel:
```
docker run -it -v $PWD:$PWD -w $PWD <docker_username>/<image_name> mpirun -np 4 pureeigen -t NuMuDis -x /data/small.xml --core /data/NuMuDis_CV.SBNspec.root -b /data/NuMuDis_BKG_ONLY.SBNspec.root -c /data/NuMuDis.SBNcovar.root -i /data --mode 1 --xmin -1.0 --xmax 1.0 --xwidth 0.04 --ymin -2 --ymax 0.04 --ywidth 0.04 -u 1 --msg 100 -o test.h5
```
If it’s running correctly, then you should see this message, when executing the docker container
`FC will be done on 4 blocks, distributed over 4 ranks`


Instructions to build MSI on the SCOREC RHEL7 machines:

## Install SCOREC/core ##
Currently the develop and master branches of MSI depend on the install_apfField branch of SCOREC/core. 
Work is in-progress to make MSI instead depend on the develop/master branches of SCOREC/core, but in the meantime follow [these](https://github.com/SCOREC/core/wiki/Building-on-NERSC-Cori) instructions to build core, but be sure to ```git checkout install_apfField``` prior to configuring/compiling/installing core.

## Load PETSc Module ##

Load the appropriate PETSc modules to set the ```PETSC_DIR``` and ```PETSC_ARCH``` environment variables. At the moment MSI uses ```int``` for all matrix and vector indices which requires that we use a 32-bit version of PETSc, so 

```
module load petsc/3.9.3-int32-hdf5+ftn-real-c-meo4jde
```
should suffice. If you are building MSI for us in ```SCOREC/xgc_scorec``` the above module includes a version of PETSc that has HDF5 as a dependency which can be used in ```xgc_scorec``` as an optional dependency. Otherwise you may prefer to load a version of PETSc without this library.

## Install MSI ## 

The development root directory for a SCOREC RHEL7 host should be (something like) ```/fasttmp/${USER}/dev``` or ```/lore/${USER}/dev```.

In the MSI project's root directory (should be something like ```/fasttmp/${USER}/dev/msi```):
```
mkdir build
cp example-config.sh build/config.sh
```
Edit the parameters at the top of the ```config.sh``` file:
```
DEVLOC=fasttmp
DEVDIR=dev
CC=mpicc
CXX=mpicxx
FTN=mpif90
```

Finally we should be able to ```./config.sh && make -j 8 install``` to configure, build, and install the MSI library.
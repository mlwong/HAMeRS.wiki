# Selection of Compilers
The compilers to be used to compile C, C++ and Fortran parts of HAMeRS can be chosen by setting the environment variables `CC`, `CXX` and `FC` respectively before running CMake. For example, to use the default MPI compilers, you can run:
```
export CC=mpicc
export CXX=mpicxx
export FC=mpif77
```
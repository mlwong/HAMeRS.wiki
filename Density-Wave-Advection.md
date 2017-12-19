# Density Wave Advection

## Tutorial Goal
In this tutorial, the setup of a simulation of advection of density/entropy wave in a two-dimensional domain is demonstrated. This is a single-species and fully periodic problem. The following capabilities of HAMeRS will be shown:
* Sixth-order shock capturing method WCNS-LD
* Third-order TVD-RK3 time integration method
* One level of adaptive mesh refinement using Jameson sensor on density field to identify regions for refinement
* Periodic boundary conditions 

## Initial conditions
The file containing the initial conditions of this problem (`DensityWaveAdvection2D.cpp`) can be found in `problems/Euler` and the initial conditions should be set up by `ln -sf <absolute path to DensityWaveAdvection2D.cpp> src/apps/Euler/EulerInitialConditions.cpp`. The code has to be re-compiled after the link to the actual initial condition file is set.
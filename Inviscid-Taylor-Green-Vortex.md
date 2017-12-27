# Tutorial 03: Inviscid Taylor-Green Vortex

## Tutorial Goal
In this tutorial, the setup of an unsteady simulation in a three-dimensional domain is demonstrated. This is an inviscid, single-species problem. The following capabilities of HAMeRS will be shown:
* Sixth-order shock capturing method WCNS6-LD
* Fourth-order SSP-RK54 time integration method
* Periodic boundary conditions

## Problem Description
This is a non-dimensional single-species problem of a decaying vortex named after G.I. Taylor and A.E. Green. The initial conditions of the problem is:
<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign*%7D%20%5Cbegin%7Bbmatrix%7D%20%5Crho%20%5C%5C%20u%20%5C%5C%20v%20%5C%5C%20w%20%5C%5C%20p%20%5C%5C%20%5Cend%7Bbmatrix%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%201%20%5C%5C%20%5Csin%7Bx%7D%20%5Ccos%7By%7D%20%5Ccos%7Bz%7D%20%5C%5C%20-%5Ccos%7Bx%7D%20%5Csin%7By%7D%20%5Ccos%7Bz%7D%20%5C%5C%200%20%5C%5C%20100%20&plus;%20%5Cfrac%7B%5Cleft%28%20%5Ccos%7B%282z%29%7D%20&plus;%202%20%5Cright%29%20%5Cleft%28%20%5Ccos%7B%282x%29%7D%20&plus;%20%5Ccos%7B%282y%29%7D%20%5Cright%29%20-%202%7D%7B16%7D%20%5Cend%7Bbmatrix%7D%20%5Cend%7Balign*%7D">
</p>
The ratio of specific heats is 5/3. The problem has a size of [0, 2π)<sup>3</sup>. This is an incompressible problem as the mean pressure is much larger than the speed of sound.

## Initial Conditions
The file containing the initial conditions of this problem (`TaylorGreenVortex3D.cpp`) can be found in `problems/Euler` and the initial conditions should be set up by `ln -sf <absolute path to TaylorGreenVortex3D.cpp> src/apps/Euler/EulerInitialConditions.cpp`. The code has to be re-compiled after the link to the actual initial condition file is set.

## Input File Configurations
The configurations of the input file are discussed in this section. Only settings of several important blocks are discussed. The first thing to choose in the input file is whether it is an Euler (inviscid) or Navier-Stokes (diffusive and viscous) application. Since our problem is inviscid, we first set the application type to be Euler:
```
Application = "Euler"
```
The next thing to set is the block `Euler`:
```
Euler
{
    // Name of project
    project_name = "3D Taylor-Green vortex"

    // Number of species
    num_species = 1

    // Flow model to use:
    // SINGLE_SPECIES, FOUR_EQN_CONSERVATIVE, FIVE_EQN_ALLAIRE
    flow_model = "SINGLE_SPECIES"

    Flow_model
    {
        // Equation of state provided:
        // IDEAL_GAS
        equation_of_state = "IDEAL_GAS"

        Equation_of_state_mixing_rules
        {
            species_gamma = 1.666666666666667
            species_R = 1.0
        }
    }

    // Convective flux reconstructor to use
    convective_flux_reconstructor = "WCNS6_LD_HLLC_HLL"

    Convective_flux_reconstructor{}

    Boundary_data{}
}
```
The settings for `Main` is very similar to those of tutorial 1 except that `dim` is set to 3 in the block.


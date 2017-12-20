# Density Wave Advection

## Tutorial Goal
In this tutorial, the setup of a simulation of advection of density/entropy wave in a two-dimensional domain is demonstrated. This is an inviscid, single-species and fully periodic problem. The following capabilities of HAMeRS will be shown:
* Sixth-order shock capturing method WCNS-LD
* Third-order TVD-RK3 time integration method
* One level of adaptive mesh refinement using Jameson sensor on density field to identify regions for refinement
* Periodic boundary conditions 

## Initial conditions
The file containing the initial conditions of this problem (`DensityWaveAdvection2D.cpp`) can be found in `problems/Euler` and the initial conditions should be set up by `ln -sf <absolute path to DensityWaveAdvection2D.cpp> src/apps/Euler/EulerInitialConditions.cpp`. The code has to be re-compiled after the link to the actual initial condition file is set.

## Input file configurations
The configurations of the input file is discussed in this section. The input file format is in the basic C-syntax. The first thing to choose in the input file is whether it is an Euler (inviscid) or Navier-Stokes (diffusive and viscous) application. Since our problem is inviscid, we first set the application type to be Euler:
```
Application = "Euler"
```

After that, configurations have to be done on the Euler application. Properties of the application such as the project name, the number of species, flow model, equation of state, method of inviscid flux derivative, etc. are all specified inside the block of `Euler`:
```
Euler
{
    // Name of project
    project_name = "2D advection of density wave"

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
            species_gamma = 1.4
            species_R = 296.802
        }
    }

    // Convective flux reconstructor to use
    convective_flux_reconstructor = "WCNS6_LD_HLLC_HLL"

    Convective_flux_reconstructor{}

    Boundary_data{}
    
    Gradient_tagger
    {
        gradient_sensors = "JAMESON_GRADIENT"

        JAMESON_GRADIENT
        {
            Jameson_gradient_variables = "DENSITY"

            Jameson_gradient_tol = 0.0001
        }
    }
}
```
The block for boundary conditions `Boundary_data` is empty since the problem is periodic in all directions. The periodicity of the problem is set in another block `CartesianGeometry`.
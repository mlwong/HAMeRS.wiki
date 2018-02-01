# Tutorial 05: Richtmyer-Meshkov Instability

## Tutorial Goal
In this tutorial, the setup of inviscid and viscous simulations of Richtmyer-Meshkov instability in a two-dimensional domain are demonstrated. The following capabilities of HAMeRS will be shown:
* Conservative four-equation multi-species flow model
* Sixth-order shock capturing method WCNS6-LD
* Multiple levels of adaptive mesh refinement using more than one type of sensors (value and gradient sensors) to identify regions for refinement
* Sixth-order conservative viscous flux methods
* Different models for mass diffusivity and viscosity

## Problem Description
Richtmyer-Meshkov instability (RMI) is a hydrodynamic instability that appears when a shock wave passes through a material interface between fluids of different densities. The instability is initiated from the misalignment in the pressure and density gradients across the shock wave and material interface.

## Initial Conditions
There are two separate initial condition files for the inviscid and viscous versions of this problem.
The file containing the initial conditions of the inviscid version of this problem (`RichtmyerMeshkovInstability2D.cpp`) can be found in `problems/Euler/initial_conditions` and the initial conditions should be set up by `ln -sf <absolute path to DoubleMachReflection2D.cpp> src/apps/Euler/ 	RichtmyerMeshkovInstability2D.cpp`. The file containing the initial conditions of the viscous version of this problem (`RichtmyerMeshkovInstability2D.cpp`) can be found in `problems/Navier-Stokes/initial_conditions`.

## Input File Configurations
The configurations of the input file are discussed in this section. Only settings of several important blocks are discussed. The first thing to choose in the input file is whether it is an Euler (inviscid) or Navier-Stokes (diffusive and viscous) application.
```
Application = "Euler"
```
or
```
Application = "Navier-Stokes"
```

Next, either the block `Euler` or `Navier-Stokes` is set depending on whether the problem is inviscid or viscous. Here we only consider the viscous case:
```
NavierStokes
{
    // Name of project
    project_name = "2D Richtmyer-Meshkov instability"

    // Number of species
    num_species = 2

    // Flow model to use
    flow_model = "FOUR_EQN_CONSERVATIVE"

    Flow_model
    {
        // Equation of state to use
        equation_of_state = "IDEAL_GAS"

        Equation_of_state_mixing_rules
        {
            species_gamma = 1.09312, 1.39909
            species_R = 56.927, 296.803
        }

        // Equation of mass diffusivity to use
        equation_of_mass_diffusivity = "REID"

        Equation_of_mass_diffusivity_mixing_rules
        {
            species_epsilon_by_k = 222.1, 78.6
            species_sigma        = 5.128, 3.711
            species_M            = 146.055, 28.0135
        }

        // Equation of shear viscosity to use
        equation_of_shear_viscosity = "CHAPMAN_ENSKOG"

        Equation_of_shear_viscosity_mixing_rules
        {
            species_epsilon_by_k = 222.1, 78.6
            species_sigma        = 5.128, 3.711
            species_M            = 146.055, 28.0135
        }

        // Equation of bulk viscosity to use
        equation_of_bulk_viscosity = "CRAMER"

        Equation_of_bulk_viscosity_mixing_rules
        {
            species_gamma = 1.09312, 1.39909

            species_A_r = 0.0, -3.15e-5
            species_B_r = 0.0, 1.58e-7

            species_c_v_v = 7.73937, 0.0
            species_A_v   = 0.2064e-5, 0.0
            species_B_v   = 121.0, 0.0
            species_C_v   = -339.0, 0.0

            species_M = 146.055, 28.0135
        }

        // Equation of thermal conductivity to use
        equation_of_thermal_conductivity = "PRANDTL"

        Equation_of_thermal_conductivity_mixing_rules
        {
            species_c_p          = 668.286, 1040.50
            species_Pr           = 0.79, 0.71
            species_epsilon_by_k = 222.1, 78.6
            species_sigma        = 5.128, 3.711
            species_M            = 146.055, 28.0135

            equation_of_shear_viscosity = "CHAPMAN_ENSKOG"
        }
    }

    // Convective flux reconstructor to use
    convective_flux_reconstructor = "WCNS6_LD_HLLC_HLL"

    Convective_flux_reconstructor{}

    // Diffusive flux reconstructor to use
    diffusive_flux_reconstructor = "SIXTH_ORDER"

    Diffusive_flux_reconstructor{}

    Boundary_data
    {
        boundary_edge_xlo
        {
            boundary_condition = "FLOW"
        }
        boundary_edge_xhi
        {
            boundary_condition = "FLOW"
        }

        boundary_node_xlo_ylo
        {
            boundary_condition = "XFLOW"
        }
        boundary_node_xhi_ylo
        {
            boundary_condition = "XFLOW"
        }
        boundary_node_xlo_yhi
        {
            boundary_condition = "XFLOW"
        }
        boundary_node_xhi_yhi
        {
            boundary_condition = "XFLOW"
        }
    }

    Value_tagger
    {
        variables = "MASS_FRACTION"

        uses_global_tol_up = FALSE
        uses_global_tol_lo = FALSE

        uses_local_tol_up = TRUE
        uses_local_tol_lo = TRUE

        local_tol_up = 0.999
        local_tol_lo = 0.001
    }

    Gradient_tagger
    {
        gradient_sensors = "JAMESON_GRADIENT"

        JAMESON_GRADIENT
        {
            Jameson_gradient_variables = "PRESSURE"

            Jameson_gradient_tol = 0.003
        }
    }
}
```




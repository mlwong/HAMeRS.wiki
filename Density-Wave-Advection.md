# Density Wave Advection

## Tutorial Goal
In this tutorial, the setup of a simulation of advection of density/entropy wave in a two-dimensional domain is demonstrated. This is an inviscid, single-species and fully periodic problem. The following capabilities of HAMeRS will be shown:
* Sixth-order shock capturing method WCNS-LD
* Third-order TVD-RK3 time integration method
* One level of adaptive mesh refinement using Jameson sensor on density field to identify regions for refinement
* Periodic boundary conditions 

## Initial Conditions
The file containing the initial conditions of this problem (`DensityWaveAdvection2D.cpp`) can be found in `problems/Euler` and the initial conditions should be set up by `ln -sf <absolute path to DensityWaveAdvection2D.cpp> src/apps/Euler/EulerInitialConditions.cpp`. The code has to be re-compiled after the link to the actual initial condition file is set.

## Input File Configurations
The configurations of the input file are discussed in this section. The input file format is in the basic C-syntax. The first thing to choose in the input file is whether it is an Euler (inviscid) or Navier-Stokes (diffusive and viscous) application. Since our problem is inviscid, we first set the application type to be Euler:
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
            species_R = 1.0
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

The next important block to set after `Euler` is `Main`. There are options to choose the dimension of the simulation, the log file settings, the visualization file settings and and the restart file settings. In this tutorial, the following options are chosen: 
```
Main
{
    // Dimension of problem
    dim = 2

    // Base name of log file
    base_name = "2D_density_wave_advection"

    // Whether all nodes log to individual files,
    // if false only node 0 will log
    log_all_nodes = TRUE

    // Visualization dump parameters
    // Setting to dump viz output: CONSTANT_TIME_INTERVAL, CONSTANT_TIMESTEP_INTERVAL
    viz_dump_setting = "CONSTANT_TIME_INTERVAL"
    // Frequency at which to dump viz output (0 to turn off)
    viz_dump_interval = 0.05
    // Name of directory in which to place viz output
    viz_dump_dirname = "viz_2D_density_wave_advection"
    // Number of processors which write to each viz file
    visit_number_procs_per_file = 1

    // restart dump parameters
    // frequency at which to dump restart output
    // (-1 to be as same as viz_dump_interval, 0 to turn off)
    restart_interval = -1
}
```
The computation domain is set in `CartesianGeometry`. The periodicity of the domain is also set in this block:
```
CartesianGeometry
{
   domain_boxes = [(0, 0), (127, 127)] // Lower and upper indices of compuation domain
   x_lo         = 0.0, 0.0             // Lower end of computational domain
   x_up         = 1.0, 1.0             // Upper end of computational domain

   // Periodic_dimension. A non-zero value indicates that the direction is periodic
   periodic_dimension = 1, 1
}
```
The tagging method to tag cells for mesh refinement is chosen in `ExtendedTagAndInitialize`:
```
ExtendedTagAndInitialize
{
    // Tagging method for refinement to use
    tagging_method = "GRADIENT_DETECTOR"
}
```
The parameters of adaptive mesh refinement are set in `PatcHierarchy`. In this tutorial, the maximum number of mesh levels is set to 2. This is equivalent to having one level of refinement.
```
PatchHierarchy
{
    // Maximum number of levels in hierarchy
    max_levels = 2

    ratio_to_coarser
    {
        // vector ratio to next coarser level
        level_1 = 2, 2
    }

    largest_patch_size
    {
        // Largest patch allowed in hierarchy
        level_0 =  1000, 1000
        // all finer levels will use same values as level_0...
    }

    smallest_patch_size
    {
       level_0 =  4, 4
       // all finer levels will use same values as level_0...
    }
}
```

```
GriddingAlgorithm{}
```

```
// Refer to RungeKuttaLevelIntegrator for input
RungeKuttaLevelIntegrator{
   cfl                       = 0.4e0   // Max cfl factor used in problem
   cfl_init                  = 0.4e0   // Initial cfl factor
   lag_dt_computation        = FALSE
   use_ghosts_to_compute_dt  = TRUE

   /*
   // SSPRK(5,4) Runge-Kutta scheme
   RungeKuttaWeights{
      number_steps   = 5

      alpha_0        = 1.0
      alpha_1        = 0.444370493651235, 0.555629506348765
      alpha_2        = 0.620101851488403, 0.0, 0.379898148511597
      alpha_3        = 0.178079954393132, 0.0, 0.0, 0.821920045606868
      alpha_4        = 0.0, 0.0, 0.517231671970585, 0.096059710526147, 0.386708617503269

      beta_0         = 0.391752226571890
      beta_1         = 0.0, 0.368410593050371
      beta_2         = 0.0, 0.0, 0.251891774271694
      beta_3         = 0.0, 0.0, 0.0, 0.544974750228521
      beta_4         = 0.0, 0.0, 0.0, 0.063692468666290, 0.226007483236906

      gamma_0        = 0.146811876084787
      gamma_1        = 0.0, 0.248482909444976
      gamma_2        = 0.0, 0.0, 0.104258830331981
      gamma_3        = 0.0, 0.0, 0.0, 0.210746432235061
      gamma_4        = 0.0, 0.0, 0.0, 0.063692468666290, 0.226007483236906
   }
   */
}
```

```
// Refer to algs::TimeRefinementIntegrator for input
TimeRefinementIntegrator
{
    start_time           = 0.0e0    // Initial simulation time
    end_time             = 1.0e0    // Final simulation time
    grow_dt              = 1.0e0    // Growth factor for timesteps
    max_integrator_steps = 10000    // Max number of simulation timesteps
}
```

```
// Load balancer to use. Default to use TreeLoadBalancer
LoadBalancer{}
```

```
// Refer to tbox::TimerManager for input
TimerManager{
   print_threshold = 0.01
   timer_list      = "apps::main::*",
                     "apps::Euler::*",
                     "algs::GriddingAlgorithm::*"
}
```



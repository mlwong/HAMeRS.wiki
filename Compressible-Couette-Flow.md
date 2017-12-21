# Compressible Couette Flow

## Tutorial Goal
In this tutorial, the setup of a simulation of compressible Couette flow in a two-dimensional domain is demonstrated. This is a viscous, single-species problem. The following capabilities of HAMeRS will be shown:
* Fifth-order shock capturing method WCNS5-JS
* Sixth-order conservative and non-conservative viscous flux methods
* Fourth-order SSP-RK54 time integration method
* No-slip boundary conditions

## Problem Description
Two parallel plates of infinite extent are separated by a distance h in the y-direction. Both plates are treated as no-slip isothermal walls at a temperature T<sub>w</sub>. The top plate moves at a velocity U<sub>w</sub> in the x-direction with respect to the bottom plate. In the case of ideal gas with constant ratio of specific heats γ, shear viscosity μ and thermal conductivity κ, there is an analytical solution for the Navier-Stokes equations:
<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign*%7D%20%5Crho%20%28y%29%20%26%3D%20%5Cfrac%7B%5Cgamma%7D%7B%5Cgamma%20-%201%7D%20%5Cfrac%7B2p%7D%7B2%20c_p%20T_w%20&plus;%20Pr%20U_w%5E2%20%5Cleft%28%20y/h%20-%20y%5E2/h%5E2%5Cright%29%7D%20%5C%5C%20u%28y%29%20%26%3D%20U_w%20%5Cfrac%7By%7D%7Bh%7D%20%5C%5C%20v%28y%29%20%26%3D%200%20%5C%5C%20w%28y%29%20%26%3D%200%20%5C%5C%20p%28y%29%20%26%3D%20p_c%20%5C%5C%20%5Cend%7Balign*%7D">
</p>

Taking γ=1.4, μ=0.417 kg/(s·m), Pr=0.72, c<sub>p</sub>=1005.0 J/(kg·K), h=1.0 m, T<sub>w</sub>=300.0 K, U<sub>w</sub>=69.445 m/s, we have p<sub>c</sub>=1.0x10<sup>5</sup> N/m<sup>2</sup>, Ma=0.2 and Re=200.0.

## Initial Conditions
The file containing the initial conditions of this problem (`CouetteFlow2D.cpp`) can be found in `problems/Navier-Stokes` and the initial conditions should be set up by `ln -sf <absolute path to CouetteFlow2D.cpp> src/apps/Navier-Stokes/NavierStokesInitialConditions.cpp`. The code has to be re-compiled after the link to the actual initial condition file is set.

## Input File Configurations
The configurations of the input file are discussed in this section. The first thing to choose in the input file is whether it is an Euler (inviscid) or Navier-Stokes (diffusive and viscous) application. Since our problem is viscous, we first set the application type to be Navier-Stokes:
```
Application = "Navier-Stokes"
```

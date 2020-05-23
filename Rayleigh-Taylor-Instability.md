# Tutorial 06: Rayleigh-Taylor Instability

## Tutorial Goal
In this tutorial, the setup of inviscid simulations of Rayleigh-Taylor instability in a two-dimensional domain are demonstrated. The following capabilities of HAMeRS will be shown:
* Conservative four-equation multi-species flow model
* Sixth-order shock capturing method WCNS6-LD
* Gravity as a source term

## Problem Description
Rayleigh-Taylor instability (RTI) is a hydrodynamic instability that happens on an interface between fluids with different densities when an acceleration is directed from the heavier fluid to the lighter fluid. This tutorial is a single-mode Rayleigh-Taylor instability problem with domain size [0, 1/4] x [0, 1]. The initial interface is at y = 1/2. The heavier fluid with density ρ<sub>0</sub> = 2 and specific heat capacity ratio γ<sub>0</sub> = 5/3 is below the interface and the lighter fluid with density ρ<sub>1</sub> = 1 and specific heat capacity ratio γ<sub>1</sub> = 1.4 is above the interface. The gravitational acceleration (and body force) is pointing in the positive y direction. Pressure p is continuous across the interface and a small perturbation is given to the y-component of velocity, v. The initial conditions of the problem is:

The initial perturbed interface is located at
<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?\begin{aligned}%20%20\left(%20\rho_0,%20\rho_1,%20u,%20v,%20p%20\right)%20%20%20%20%20=%20%20%20%20%20\begin{cases}%20%20%20%20%20%20\left(2,%200,%200,%20-0.025c_0\cos{\left(8\pi%20x\right)},2y%20+%201%20\right),%20&\mbox{$y%20<%20\frac{1}{2}$},%20\\%20%20%20%20%20%20\left(0,%201,%200,%20-0.025c_1\cos{\left(8\pi%20x\right)},y%20+%201.5%20\right),%20&\mbox{$x%20\geq%20\frac{1}{2}$},%20%20%20%20%20\end{cases}%20\end{aligned}">
</p>
where
<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?c_i=\sqrt{\frac{\gamma_i p}{\rho}">
</p>
is the speed of sound. Reflective boundary conditions are used for the left and right boundaries. Dirichlet boundary conditions are used at top and bottom boundaries, where ρ<sub>0</sub> = 0, ρ<sub>1</sub> = 1, p = 2.5, u = v = 0 is applied at the top boundary, and ρ<sub>0</sub> = 2, ρ<sub>1</sub> = 0, p = 1, u = v = 0 is applied at the bottom boundary. The final time of the simulation is t = 1.95.


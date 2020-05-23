# Tutorial 06: Rayleigh-Taylor Instability

## Tutorial Goal
In this tutorial, the setup of inviscid simulations of Rayleigh-Taylor instability in a two-dimensional domain are demonstrated. The following capabilities of HAMeRS will be shown:
* Conservative four-equation multi-species flow model
* Sixth-order shock capturing method WCNS6-LD
* Gravity as a source term

## Problem Description
Rayleigh-Taylor instability (RTI) is a hydrodynamic instability that happens on an interface between fluids with different densities when an acceleration is directed from the heavier fluid to the lighter fluid. This tutorial is a single-mode Richtmyer-Meshkov instability problem with domain size [0, 1/4] x [0, 1]. The initial interface is at y = 1/2.

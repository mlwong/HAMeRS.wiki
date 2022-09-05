Welcome to the HAMeRS wiki!

HAMeRS is a compressible Navier-Stokes/Euler solver with the patch-based adaptive mesh refinement (AMR) technique. The parallelization of the code and all the construction, management and storage of cells are facilitated by the [Structured Adaptive Mesh Refinement Application Infrastructure](https://computation.llnl.gov/project/SAMRAI/) (SAMRAI) from the [Lawrence Livermore National Laboratory](https://www.llnl.gov/) (LLNL).

The code consists of various explicit high-order finite difference shock-capturing WCNS's (Weighted Compact Nonlinear Schemes) for capturing shock waves, material interfaces, and turbulent features. The AMR algorithm implemented is based on the one developed by Berger et al.

Currently, following features have been implemented:

- Euler and compressible Navier-Stokes solvers
- High-order conservative shock- and interface-capturing WCNS family including the sixth-order localized dissipation WCNS

- Sixth-order finite difference schemes for diffusive/viscous flux in conservative or non-conservative form

- Value, gradient and multiresolution wavelet sensors for identifying regions for refinement

- Single-species, four-equation (assuming isothermal and isobaric equilibria between species) and five-equation (assuming isobaric equilibrium between species) multi-species flow models

- Multi-time stepping with Runge-Kutta schemes

- Characteristic non-reflecting boundary conditions

### Component graph of HAMeRS:

[[/images/HAMeRS_framework.png|width=800px]]

### 4.5 billion grid cells SF6-Air Richtmyer-Meshkov instability simulation

[[/images/examples/RMI_3D_Trinity.png|width=500px]]

### Another animation of shock-bubble interaction simulation using HAMeRS

[![SF6-Air](https://img.youtube.com/vi/HD-akSCD0uo/0.jpg)](https://www.youtube.com/watch?v=HD-akSCD0uo)

### Compressible 2D Rayleigh-Taylor instability simulation

[[/images/examples/RTI_2D_M06.png|width=500px]]

### Journal Articles:

Wong, M. L., Baltzer, J. R., Livescu, D., & Lele, S. K. (2022). Analysis of second moments and their budgets for Richtmyer-Meshkov instability and variable-density turbulence induced by reshock. Physical Review Fluids, 7(4), 044602. [[full text](https://doi.org/10.1103/PhysRevFluids.7.044602)]

Huang, D. Z., Wong, M. L., Lele, S. K., & Farhat, C. (2021). Homogenized Flux-Body Force Treatment of Compressible Viscous Porous Wall Boundary Conditions. AIAA Journal, 1-15. [[full text](https://doi.org/10.2514/1.J059945)]

Wong, M. L., Livescu, D., & Lele, S. K. (2019). High-resolution Navier-Stokes simulations of Richtmyer-Meshkov instability with reshock. Physical Review Fluids, 4(10), 104609. [[full text](https://doi.org/10.1103/PhysRevFluids.4.104609)]

Wong, M. L., & Lele, S. K. (2017). High-order localized dissipation weighted compact nonlinear scheme for shock-and interface-capturing in compressible flows. Journal of Computational Physics, 339, 179-209. [[full text](https://doi.org/10.1016/j.jcp.2017.03.008)]

### Posters:

Wong, M. L., Livescu, D., & Lele, S. K. (2018). Adaptive Mesh Refinement Simulations of Richtmyer-Meshkov Instability with Re-Shock. In Thermal & Fluid Sciences Affiliates and Sponsors Conference 2018. [[poster](https://web.stanford.edu/group/fpal-lele/figures/tools/TFSA_Poster_2018.pdf)]

Wong, M. L., & Lele, S. K. (2017). High-Order Adaptive Mesh Refinement Framework for Shock-Induced Mixing. In 57th Annual Meeting of the Affiliates of Stanford University in Aeronautics and Astronautics. [[poster](https://web.stanford.edu/group/fpal-lele/figures/tools/AeroAstro_Affiliates_Poster_2017.pdf)]

### Talks and Conferences:

Wong, M. L., & Lele, S. K. (2016). Multiresolution Feature Detection in Adaptive Mesh Refinement with High-Order Shock-and Interface-Capturing Scheme. In 46th AIAA Fluid Dynamics Conference. [[full text](https://arc.aiaa.org/doi/pdf/10.2514/6.2016-3810)]

Wong, M. L., & Lele, S. K. (2016). Improved weighted compact nonlinear scheme for flows with shocks and material interfaces: algorithm and assessment. In 54th AIAA Aerospace Sciences Meeting. [[full text](https://arc.aiaa.org/doi/pdf/10.2514/6.2016-1807)]

Aslangil, D., & Wong, M. L. (2022). Study of iso-thermal stratification strength on 2D multi-mode compressible Rayleigh-Taylor instability. In AIAA SCITECH 2022 Forum (p. 0456). [[full text](https://doi.org/10.2514/6.2022-0456)]

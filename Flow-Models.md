# Flow Models
Three different compressible flow models are implemented in HAMeRS. They are respectively:
1. [Single-species conservative model](#single-species)
2. [Multi-species conservative model with isothermal and isobaric equilibrium assumptions](#multi-species-conservative)
3. [Multi-species quasi-conservative model with isobaric equilibrium assumption by Allaire et al.](#multi-species-allaire)

In each of the models, there are respectively the Euler (inviscid) and Navier-Stokes (viscous) versions.

## 1. Single-Species Conservative Model <a id="single-species"></a>
### a. Euler Version
The governing equations are:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign*%7D%20%5Cfrac%7B%5Cpartial%20%5Crho%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Bu%7D%20%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20%5Crho%20%5Cpmb%7Bu%7D%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Buu%7D%20&plus;%20p%20%5Cpmb%7B%5Cdelta%7D%20%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20E%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cleft%28%20E%20&plus;%20p%20%5Cright%29%20%5Cpmb%7Bu%7D%20%5Cright%5D%20%3D%200%20%5C%5C%20%5Cend%7Balign*%7D">
</p>

### b. Navier-Stokes Version
The governing equations are:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign*%7D%20%5Cfrac%7B%5Cpartial%20%5Crho%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Bu%7D%20%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20%5Crho%20%5Cpmb%7Bu%7D%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Buu%7D%20&plus;%20p%20%5Cpmb%7B%5Cdelta%7D%20-%20%5Cpmb%7B%5Ctau%7D%20%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20E%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cleft%28%20E%20&plus;%20p%20%5Cright%29%20%5Cpmb%7Bu%7D%20-%20%5Cpmb%7B%5Ctau%7D%20%5Ccdot%20%5Cpmb%7Bu%7D%20&plus;%20%5Cpmb%7Bq_c%7D%20%5Cright%5D%20%3D%200%20%5C%5C%20%5Cend%7Balign*%7D">
</p>

The viscous stress tensor for Newtonian fluid is implemented:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cpmb%7B%5Ctau%7D%20%3D%202%20%5Cmu%20%5Cpmb%7BS%7D%20&plus;%20%5Cleft%28%20%5Cmu_v%20-%20%5Cfrac%7B2%7D%7B3%7D%20%5Cmu%20%5Cright%29%20%5Cpmb%7B%5Cdelta%7D%20%5Cleft%28%20%5Cnabla%20%5Ccdot%20%5Cmathbf%7Bu%7D%20%5Cright%29">
</p>

The conductive flux is implemented as:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cpmb%7Bq_c%7D%20%3D%20-%20%5Ckappa%20%5Cnabla%20T">
</p>

## 2. Multi-Species Conservative Model with Isothermal and Isobaric Equilibrium Assumptions <a id="multi-species-conservative"></a>
### a. Euler Version
The governing equations are:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign*%7D%20%5Cfrac%7B%5Cpartial%20%5Crho%20Y_i%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Bu%7D%20Y_i%20%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20%5Crho%20%5Cpmb%7Bu%7D%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Buu%7D%20&plus;%20p%20%5Cpmb%7B%5Cdelta%7D%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20E%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cleft%28%20E%20&plus;%20p%20%5Cright%29%20%5Cpmb%7Bu%7D%5Cright%5D%20%3D%200%20%5C%5C%20%5Cend%7Balign*%7D">
</p>

### b. Navier-Stokes Version
The governing equations are:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20%5Cfrac%7B%5Cpartial%20%5Crho%20Y_i%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Bu%7D%20Y_i%20&plus;%20%5Cpmb%7BJ_i%7D%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20%5Crho%20%5Cpmb%7Bu%7D%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Buu%7D%20&plus;%20p%20%5Cpmb%7B%5Cdelta%7D%20-%20%5Cpmb%7B%5Ctau%7D%20%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20E%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cleft%28%20E%20&plus;%20p%20%5Cright%29%20%5Cpmb%7Bu%7D%20-%20%5Cpmb%7B%5Ctau%7D%20%5Ccdot%20%5Cpmb%7Bu%7D%20&plus;%20%5Cpmb%7Bq_c%7D%20&plus;%20%5Cpmb%7Bq_d%7D%5Cright%5D%20%3D%200%20%5C%5C%20%5Cend%7Baligned%7D">
</p>

The diffusive mass flux of each species is given by the Fickian diffusion approximation:
<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cpmb%7BJ_i%7D%20%3D%20-%5Crho%20%5Cleft%28%20D_i%20%5Cnabla%20Y_i%20-%20Y_i%20%5Csum%5E%7BK%7D_%7Bj%3D1%7D%20D_j%20%5Cnabla%20Y_j%20%5Cright%29">
</p>

The viscous stress tensor for Newtonian fluid is implemented:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cpmb%7B%5Ctau%7D%20%3D%202%20%5Cmu%20%5Cpmb%7BS%7D%20&plus;%20%5Cleft%28%20%5Cmu_v%20-%20%5Cfrac%7B2%7D%7B3%7D%20%5Cmu%20%5Cright%29%20%5Cpmb%7B%5Cdelta%7D%20%5Cleft%28%20%5Cnabla%20%5Ccdot%20%5Cmathbf%7Bu%7D%20%5Cright%29">
</p>

The conductive flux is implemented as:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cpmb%7Bq_c%7D%20%3D%20-%20%5Ckappa%20%5Cnabla%20T">
</p>

The inter-species diffusional enthalpy flux suggested by Cook is given by:


<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cpmb%7Bq_d%7D%20%3D%20%5Csum%5E%7BN%7D_%7Bi%3D1%7D%20h_i%20%5Cpmb%7BJ_i%7D">
</p>

## 2. Multi-Species Quasi-Conservative Model with Isobaric Equilibrium Assumption by Allaire et al.  <a id="multi-species-allaire"></a>
### a. Euler Version
The governing equations are:


<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20%5Cfrac%7B%5Cpartial%20%5Crho%20Y_i%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Bu%7D%20Y_i%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20%5Crho%20%5Cpmb%7Bu%7D%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Buu%7D%20&plus;%20p%20%5Cpmb%7B%5Cdelta%7D%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20E%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cleft%28%20E%20&plus;%20p%20%5Cright%29%20%5Cpmb%7Bu%7D%5Cright%5D%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20Z_i%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cpmb%7Bu%7D%20%5Ccdot%20%5Cnabla%20%5Cleft%28%20Z_i%5Cright%29%20%3D%200%20%5C%5C%20%5Cend%7Baligned%7D">
</p>

### b. Navier-Stokes Version
The governing equations are:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cbegin%7Balign*%7D%20%5Cfrac%7B%5Cpartial%20%5Crho%20Y_i%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Bu%7D%20Y_i%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20%5Crho%20%5Cpmb%7Bu%7D%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%28%20%5Crho%20%5Cpmb%7Buu%7D%20&plus;%20p%20%5Cpmb%7B%5Cdelta%7D%20-%20%5Cpmb%7B%5Ctau%7D%20%5Cright%29%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20E%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cnabla%20%5Ccdot%20%5Cleft%5B%20%5Cleft%28%20E%20&plus;%20p%20%5Cright%29%20%5Cpmb%7Bu%7D%20-%20%5Cpmb%7B%5Ctau%7D%20%5Ccdot%20%5Cpmb%7Bu%7D%5Cright%5D%20%3D%200%20%5C%5C%20%5Cfrac%7B%5Cpartial%20Z_i%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cpmb%7Bu%7D%20%5Ccdot%20%5Cnabla%20%5Cleft%28%20Z_i%5Cright%29%20%3D%200%20%5C%5C%20%5Cend%7Balign*%7D">
</p>

The viscous stress tensor for Newtonian fluid is implemented:

<p align="center">
  <img src="https://latex.codecogs.com/gif.latex?%5Cpmb%7B%5Ctau%7D%20%3D%202%20%5Cmu%20%5Cpmb%7BS%7D%20&plus;%20%5Cleft%28%20%5Cmu_v%20-%20%5Cfrac%7B2%7D%7B3%7D%20%5Cmu%20%5Cright%29%20%5Cpmb%7B%5Cdelta%7D%20%5Cleft%28%20%5Cnabla%20%5Ccdot%20%5Cmathbf%7Bu%7D%20%5Cright%29">
</p>

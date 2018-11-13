## Installation

Both Bayesian approaches rely on Montblanc for modelling visibilities and chi squared computation.

**Montblanc** provides two versions: [tensorflow](https://github.com/ska-sa/montblanc/tree/master) and a previous pyCUDA version containing the gradient computation of the chi squared used in HMC [chi_sqrd_gradient branch](https://github.com/ska-sa/montblanc/tree/chi_sqrd_gradient). Please, refer to the Montblanc repository for instructions about its installation.

We use [pyMultiNest](https://github.com/JohannesBuchner/PyMultiNest) package for multimodal nested sampling implementation and [MCMC Performance Primitives (MPP)](https://github.com/tbs1980/MCMC-Performance-Primitives) for Hamiltonian Monte Carlo implementation. See the corresponding repositories for instructions about their installation.

## Usage
Run [GalNest](https://github.com/amalyali/RadioGalFit/wiki/GalNest) for galaxy detection e parameter measurement.

Run [HMC_shape](https://github.com/amalyali/RadioGalFit/wiki/HMC_shape) for star-forming galaxy shape measurement (using exponential profile, i.e. Sersic profile of index 1).
Measurements obtained from GalNest can be used as starting points for the HMC chain.
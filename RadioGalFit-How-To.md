## Installation

### Dependencies

1. Both _GalNest_ and _HMC_shape_ rely on [Montblanc](https://github.com/ska-sa/montblanc) for modelling visibilities and computing the chi squared. It provides two versions: **tensorflow** (_master branch_) and a previous **pyCUDA** version containing the gradient computation of the chi squared used in HMC (_chi_sqrd_gradient branch_). 
Currently both codes use the _chi_sqrd_gradient branch_ version. 
2. Install [pyMultiNest](https://github.com/JohannesBuchner/PyMultiNest) package for using _GalNest_.
3. Install [MCMC Performance Primitives (MPP)](https://github.com/tbs1980/MCMC-Performance-Primitives) for Hamiltonian Monte Carlo implementation to be used in _HMC_shape_. 

See the corresponding repositories for instructions about their installation. 

## Usage
Run [GalNest](https://github.com/amalyali/RadioGalFit/wiki/GalNest) for galaxy detection and parameter measurement.

Run [HMC_shape](https://github.com/amalyali/RadioGalFit/wiki/HMC_shape) for star-forming galaxy shape measurement.
Measurements obtained from GalNest can be used as starting points for the HMC chain.

Use _HMC_shape-v4.py_ for a single GPU.

Use _HMC_shape-v5.py_ for exploiting multiple GPUs contained in the same cluster node.
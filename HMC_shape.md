## Usage

1. Modify ```HMC_shape.py``` code for changing:
* the flux and scalelength prior range
* the filename of the source catalog,
* noise sigma computation
* chain starting points
* HMC parameters
* path to output files 

2. Run:  ```python HMC_shape.py <_MS_filename_> -ns <_num_galaxies_> -N <_chain_length_>``` 
3. To obtain the parameters measurement from the HMC chain, run:  
```python get_results.py <_chain_filename_> -ns <_num_galaxies_>``` 

_MS_filename_ is the full name (including the path of the directory containing the file) of the Measurement Set file  containing the observed visibilities and the details of the observation and radio telescope.

_num_galaxies_ is the number of SF galaxies in the field of view.

_chain_length_ is the total length of the HMC chain.

_chain_filename_ is the name of the output file from HMC_shape (with extension _.chain_) containing the HMC chain.

The code _get_results.py_ tests chain convergence with Gelman-Rubin and returns the text file <_MS_filename_>_.results_ containing ellipticity components (_e1_ and _e2_) and scalelength (_alpha_) measurements of each galaxy, one row for each galaxy as follows: 

_e1_, _err1_, _e2_, _err2_, _alpha_[arcsec], _err_alpha_[arcsec].

It also plots measured values versus true values (obtained from the input source catalog) and compute the corresponding best-fit line coefficients.

The input _source catalog_ should be a text file organised as follows: _l_, _m_, _flux_[uJy], _alpha_[arcsec], _e1_, _e2_ . The filename of the catalog should be updated in the ```get_results.py``` code.

 
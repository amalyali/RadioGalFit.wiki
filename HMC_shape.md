## Usage

1. Modify _HMC_shape_ code for changing:
* the flux and scalelength prior range
* the filename of the source catalog,
* noise sigma computation
* chain starting points
* HMC parameters
* path to output files 

2. Run: **HMC_shape** <_MS_filename_> **-ns** <_num_galaxies_> **-N** <_chain_length_>
3. Run: **get_results** <_chain_filename_> **-ns** <_num_galaxies_> 

_MS_filename_ is the full name (including the path of the directory containing the file) of the Measurement Set file  containing the observed visibilities and the details of the observation and radio telescope.

_num_galaxies_ is the number of SF galaxies in the field of view.

_chain_length_ is the total length of the HMC chain.

_chain_filename_ is the name of the output file from HMC_shape (with extension _.chain_) containing the HMC chain.

The code _get_results.py_ returns the text file <_MS_filename_>_.results_ containing ellipticity components (e1 and e2) and scalelength (alpha) measurements of each galaxy, one row for each galaxy as follows: e1, err1, e2, err2, alpha, err_alpha.
It also plots measured values versus true values (obtained from the input source catalog) and compute the corresponding best-fit line coefficients.

The input _source catalog_ should be a text file organised as follows: l, m, flux, alpha, e1, e2.

 
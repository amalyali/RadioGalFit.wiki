
## Usage


1. Run: ```python galnest-v4.py <MS_filename> -ns 1 <seed> <n_live> <s_eff> <evidence_tol>``` 

_MS_filename_ is the full name (including the path of the directory containing the file) of the Measurement Set file containing the observed visibilities and the details of the observation and radio telescope.

The other parameters are for MultiNest:

_seed_: seed

_n_live_: number of live points

_s_eff_: sampling efficiency 

_evidence_tol_: evidence tolerance (convergence criterion)

2. To select the right modes from MultiNest output, run:

```python ml_mode_filtering.py  <filename> <flux_cut>```

_filename_ is the name of the output file produced by ```galnest-v4.py```

_flux_cut_ is the source flux threshold.

## MultiNest output files


MultiNest v 3.10 (Released Jul 2015)

Farhan Feroz, Mike Hobson

f.feroz@mrao.cam.ac.uk

 

### Progress Monitoring files

MultiNest produces two files after every _updInt_ iterations which can be used to monitor the progress. The format and contents of these files are as follows:

**[root]physlive.dat**

This file contains the current set of live points. It has _nPar_+2 columns. The first nPar columns are the ndim
parameter values along with the (_nPar_-_ndim_)  additional parameters that are being passed by the likelihood
routine for MultiNest to save along with the ndim parameters. The _nPar_+1 column is the log-likelihood value and 
the last column is the node no. (used for clustering).

**[root]ev.dat**

This file contains the set of rejected points. It has _nPar_+3 columns. The first nPar columns are the ndim
parameter values along with the (_nPar_-_ndim_)  additional parameters that are being passed by the likelihood
routine for MultiNest to save along with the ndim parameters. The _nPar_+1 column is the log-likelihood value,
_nPar_+2 column is the log(prior mass) and the last column  is the node no. (used for clustering).

---------------------------------------------------------------------------

### Posterior files

These files are created after every _updInt_*10 iterations of the algorithm at the end of sampling.
MultiNest will produce five posterior sample files in the root, given by the user, as following


**[root].txt**

Compatable with getdist with 2+_nPar_ columns. Columns have sample probability, -2*_loglikehood_, parameter values. 
Sample probability is the sample prior mass multiplied by its likelihood and normalized by the evidence.


**[root]post_separate.dat**

This file is only created if _mmodal_ is set to T. Posterior samples for modes with local log-evidence value
greater than _Ztol_, separated by 2 blank lines. Format is the same as [root].txt file.


**[root]stats.dat**

Contains the global log-evidence, its error and local log-evidence with error, parameter means and standard
deviations as well as the  best fit and MAP parameters of each of the mode found with local log-evidence > _Ztol_.


**[root]post_equal_weights.dat**

Contains the equally weighted posterior samples. Columns have parameter values followed by loglike value.


**[root]summary.txt**

There are _nmode_+1 (_nmode_ = number of modes) rows in this file. First row has the statistics for the global 
posterior. After the first line there is one row per mode with _nPar_*4+2 values in each line in this file. 
Each row has the following values in its column mean parameter values, standard deviations of the parameters, 
bestfit (maxlike) parameter values, MAP (maximum-a-posteriori) parameter values, local log-evidence, maximum 
loglike value. If IS = T (i.e. INS being used), first row has an additional value right at the end, INS 
log-evidence estimate.
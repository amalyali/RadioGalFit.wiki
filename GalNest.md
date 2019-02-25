
## Usage


1. Run: ```python GalNest-v4.py <MS_filename> <seed> <n_live> <s_eff> <evidence_tol>``` 

_MS_filename_ is the full name (including the path of the directory containing the file) of the Measurement Set file containing the observed visibilities and the details of the observation and radio telescope.

The other parameters are for MultiNest:

_seed_: seed

_n_live_: number of live points

_s_eff_: sampling efficiency 

_evidence_tol_: evidence tolerance (convergence criterion)

2. To cluster F1 modes from MultiNest output, run:

```python ml_mode_filtering.py  <filename>```

_filename_ is the name of the output file produced by GalNest.

To select true modes run:

```python get_results_SNR <MS_filename> <SNR threshold>```

## Output files

* See [MultiNest repository](https://github.com/JohannesBuchner/MultiNest) for the description of the output files from MultiNest.
* Output file from GalNest: each row corresponds to a different mode returned by MultiNest.
The column structure is identical to the structure of the original output by MultiNest and is as follows:

> Col1=local log evidence

> Col2=strictly local log evidence

> Col3=local log evidence error

> Col4=param1 mean

> Col5=param1 std

> Col6=param1 maximum likelihood

> Col7=param1 maximum a posteriori (MAP estimate)

> Col8=param2 mean

> Col9=param2 std

> Col10=param2 maximum likelihood

> Col11=param2 maximum a posteriori (MAP estimate)

> ...

> Col24=param6 mean

> Col25=param6 std

> Col26=param6 maximum likelihood

> Col27=param6 maximum a posteriori (MAP estimate)

where param1 and param2 are source position coordinates w.r.t. pointing center, param3 = flux [uJy], param4 = scalelength [arcsec], param5 and param6 are source ellipticity components.

* `ml_mode_filtering.py` produces a file called "best_modes.txt" of the same format as GalNest containing true and F2 modes.
* `get_results_SNR.py` produces the list of the selected modes, according to the SNR threshold, stored in the file "results.txt" (same format as Galnest output).
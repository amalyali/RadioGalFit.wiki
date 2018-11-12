# RadioGalFit
## Radio Galaxy Detection and Characterization in the Visibility Domain using Bayesian Inference

The detection of galaxies from radio surveys has traditionally relied on a set of image reconstruction techniques. However, without the Fourier plane being fully sampled, there might be an insufficient amount of information available such that the reconstructed image is not a unique realisation but one of an infinite number. The imaging process can also introduce artifacts and correlated noise distributions, with subsequent estimates of scientific parameters suffering from systematic errors that are difficult to accurately estimate. Until recently this has not been a major issue, but the increased sensitivities and size of the forthcoming generation of radio interferometers, such as SKA will allow new scientific measurements, such as weak lensing, that require more reliable and complete source catalogs, meaning higher accuracy in galaxy detection and characterisation. We propose an alternative approach to work directly in the visibility domain, where the data originates and not yet affected by the systematics introduced by the imaging process. Modelling of Direction Dependent Effects, obtained in observations of large fields of view or from radio telescopes with non-coplanar baselines, may also be easily introduced in model fitting techniques for galaxy parameter estimation. 

We provide a Bayesian galaxy model-fitting method working in the Fourier domain.
For galaxy detection and flux measurement we fit a single, parameterised galaxy model of star-forming galaxies, obtaining a multimodal posterior distribution, which is then sampled using a [multimodal nested sampling](https://ccpforge.cse.rl.ac.uk/gf/project/multinest/) algorithm. For more accurate shape measurement (size and ellipticities) we refine measurements obtained from the previous approach by joint fitting of all galaxies in the field of view using [Hamiltonian Monte Carlo](http://www.mcmchandbook.net/HandbookChapter5.pdf) sampler which is more efficient than the standard Monte Carlo Markov Chain method when dealing with a large dimensional parameter space.
This method does not require transformation of visibilities to the image domain, and requires no prior knowledge of the number of galaxies in the field of view, thus could be a useful tool for constructing accurate radio galaxy catalogs in the future. 

For more details about the method we refer to our papers: 

[Radio Galaxy Detection in the Visibility Domain](https://arxiv.org/abs/1810.12930), A. Malyali, M. Rivi, F.B. Abdalla, J.D. McEwen, 2018

[Radio Galaxy Shape Measurement with Hamiltonian Monte Carlo in the Visibility Domain](https://arxiv.org/abs/1805.06799), M. Rivi, M. Lochner, S.T. Balan, I. Harrison, F.B. Abdalla, 2019, MNRAS 482(1) pp.1096-1109

For a quick introduction to the codes installation and usage, go to the [[How-to|RadioGalFit How To]] page.
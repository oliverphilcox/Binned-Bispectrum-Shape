# Binned Primordial Shape Constraints

This repository provides the **binned primordial bispectrum shape** reconstructed from *Planck* PR4 temperature and polarization anisotropies, as described in **Philcox (2026)** ([arXiv:2603.17004](https://arxiv.org/abs/2603.17004); see v2 for the current data release). We include both the [raw data](binned_shape_data.npz) and a [notebook](Tutorial.ipynb) demonstrating how to use it to constrain arbitrary (scale-invariant) models of primordial non-Gaussianity.

## Theory
We measure the bispectrum shape function, $\hat S(x, y)$, on a two-dimensional grid of triangle configurations,
$$x = k_1/k_3, y = k_2/k_3, k_1 \le k_2 \le k_3,$$
from both *Planck* PR4 data and FFP10 simulations, along with its simulation-calibrated covariance. This can be *immediately* compared to any *scale-invariant* theoretical shape, with no need for a CMB likelihood, mask, or map-level analysis.

## Datafile

`binned_shape_data.npz` contains five arrays:

- `data` (shape: $N_{\rm bins}$): *Planck* PR4 binned bispectrum shape, $\hat S_i$, with the ISW-lensing bias subtracted.
- `cov` (shape: $N_{\rm bins}\times N_{\rm bins}$): Shape covariance, assembled from the Fisher matrix and calibrated approximately using 400 FFP10 simulations.
- `sims` (shape: $400\times N_{\rm bins}$): binned shapes measured from the 400 FFP10 simulations, for simulation-calibrated errors.
- `x` (shape: $N_{\rm bins}$): $x = k_1/k_3$ coordinates at which to evaluate the theory for each bin.
- `y` (shape: $N_{\rm bins}$): $y = k_2/k_3$ coordinates at which to evaluate the theory for each bin (with $|1-y|\leq x\leq y\leq 1$).

Here `N_bins = 249`, with logarithmic bins of width $\Delta\ln x = \Delta\ln y = \ln 2/8$. Here's how to load the data:

```python
import numpy as np
with np.load('binned_shape_data.npz') as d:
    data    = d['data']                  #  measured shape
    cov     = d['cov']                   # covariance
    sims    = d['sims']                  # simulated shapes
    x, y  = d['x'], d['y']               # theory evaluation points
inv_cov = np.linalg.inv(cov)
```

## Quickstart

Given any shape function `S_theory(x, y)` normalized to unity at the equilateral point ($x=y=1$):

```python 
S        = S_theory(x, y)                      # evaluate on the binned grid
F        = S @ inv_cov @ S                     # compute Fisher information
fnl      = (data @ inv_cov @ S) / F            # estimate the amplitude from data
fnl_sims = (sims @ inv_cov @ S) / F            # estimate the amplitude from simulations
sig_fish = F**-0.5                             # estimate the error (from the shape covariance)
sig_sims = fnl_sims.std()                      # estimate the error (from simulations)
```

The notebook wraps this in an `estimate_fnl` function and demonstrates its application to the quasi-single-field model, including through a full Bayesian analysis including non-linear template parameters.

## Requirements

Python 3 with:

```
numpy  scipy  matplotlib  emcee  corner  jupyter  tqdm
```

Install with `pip install -r requirements.txt`, then open the notebook:

```bash
jupyter notebook Tutorial.ipynb
```

## Citation

If you use these measurements, please cite:

```bibtex
@article{Philcox:2026njr,
    author = "Philcox, Oliver H. E.",
    title = "{What Shape is the Inflationary Bispectrum?}",
    eprint = "2603.17004",
    archivePrefix = "arXiv",
    primaryClass = "astro-ph.CO",
    month = "3",
    year = "2026"
}
```

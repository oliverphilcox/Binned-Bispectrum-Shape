# Binned Primordial Shape Constraints

This repository provides the **binned primordial bispectrum shape** reconstructed from *Planck* PR4 temperature and polarization anisotropies, as described in **Philcox (2026)** ([arXiv:2603.17004](https://arxiv.org/abs/2603.17004)). We include both the [raw data](binned_shape_data.npz) and a [notebook](Tutorial.ipynb) demonstrating how to use it to constrain arbitrary (scale-invariant) models of primordial non-Gaussianity.

## Theory
We measure the bispectrum shape function, $\hat S(x, y)$, on a two-dimensional grid of triangle configurations,
$$x = k_1/k_3, \qquad y = k_2/k_3, \qquad k_1 \le k_2 \le k_3,$$
along with its simulation-calibrated covariance. This can be *immediately* compared to any *scale-invariant* theoretical shape, with no need for a CMB likelihood, mask, or map-level analysis.

## Datafile

`binned_shape_data.npz` contains four arrays:

- `data` (shape: $N_{\rm bins}$): *Planck* PR4 binned bispectrum shape, $\hat S_i$.
- `cov` (shape: $N_{\rm bins}\times N_{\rm bins}$): Shape covariance, calibrated from 400 FFP10 simulations.
- `x` (shape: $N_{\rm bins}$): $x = k_1/k_3$ coordinates of each bin.
- `y` (shape: $N_{\rm bins}$): $y = k_2/k_3$ coordinates of each bin (with $|1-y|\leq x\leq y\leq 1$).

Here `N_bins = 171`. Here's how to load the data:

```python
import numpy as np
with np.load('binned_shape_data.npz') as d:
    data    = d['data']                  #  measured shape
    cov     = d['cov']                   # covariance
    x, y  = d['x'], d['y']               # bin centers
inv_cov = np.linalg.inv(cov)
```

## Quickstart: Constraining a model in three lines

Given any shape function `S_theory(x, y)` normalized to unity at the equilateral point ($x=y=1$):

```python 
S = S_theory(x, y)                        # evaluate on the binned grid
F   = S @ inv_cov @ S                     # compute Fisher information
fnl = (S @ inv_cov @ data) / F            # estimate the amplitude
sig = F**-0.5                             # estimate the error
```

The notebook wraps this in an `estimate_fnl` function and demonstrates its application to the quasi-single-field model, including through a full Bayesian analysis including non-linear template parameters.

## Requirements

Python 3 with:

```
numpy  scipy  matplotlib  emcee  corner  jupyter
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
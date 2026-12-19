# weather-derivatives-pricing
# A closed-form actuarial premium for a capped degree-day put option

Code accompanying the note *A closed-form actuarial premium for a capped degree-day put option* by Otto Benedek (Columbia University, 2026).
Zenodo: https://zenodo.org/records/25243719

World-readable presentation file, presented to APMA4903 peers at Columbia University on November 16, 2026: https://drive.google.com/file/d/11cxAUfcMizynyUPcgS7TthLR4FmcyqcL/view?usp=drive_link

Open In Colab: https://colab.research.google.com/drive/1K4r8PdSd-6q86_CC1i6nwJQajccZVeHl

## What this is

Temperature derivatives (CME degree-day futures and options) let firms hedge volumetric weather risk. Temperature cannot be traded, so there is no replicating portfolio, and these contracts are commonly priced actuarially: model the distribution of the seasonal index, then charge the expected payoff plus a loading for risk.

The note derives closed forms for the mean and variance of a capped put (equivalently, a put spread) on a normally distributed degree-day index. Those give a closed-form premium under the standard-deviation principle, E[p] + λ·SD[p], and the note shows that λ is the Sharpe ratio of the seller's position. This repository contains the code behind the data, the fits, the numerical checks and the figures.

## Main result

New York (LaGuardia) May–September CDD put spread: long the 1250 put, short the 1050 put, quoted at 30 CDD (CME Group example).

| | Value |
|---|---|
| Fitted index | normal, μ̂ = 1444.1 CDD, σ̂ = 148.6 CDD |
| Expected payoff E[p] | 6.49 CDD |
| Standard deviation SD[p] | 26.20 CDD |
| Loading implied by the 30 CDD quote | λ ≈ 0.90 |
| Monte Carlo check (4 × 10⁶ draws) | E[p] = 6.485 ± 0.026, SD = 26.21 |
| Burn analysis (no distributional assumption) | E[p] = 6.46, SD = 25.97, λ ≈ 0.91 |

## How to run

1. Click **Open in Colab** above.
2. **Runtime → Run all.**

The notebook downloads the station data itself, so nothing needs to be installed or uploaded. A full run takes about <X> minutes.

To run locally instead: Python 3.10+, then `pip install numpy pandas scipy matplotlib requests`, then open the notebook in Jupyter.

## What the notebook does

The notebook opens with a short tutorial. Every code cell starts with a header saying what it needs, what it creates and what to look at.

1. **Data:** downloads daily max/min temperatures from NOAA GHCN-Daily for the 12 CME cities (1975–2025) and builds seasonal HDD and CDD indices.
2. **Detrending:** fits candidate trends (none, linear, quadratic, loess) and chooses the method and window for each city by a one-season-ahead backtest.
3. **Fitting:** maximum-likelihood fits of the normal and skew-normal, compared by AIC, Shapiro–Wilk tests, and PP/QQ plots with refitted (parametric-bootstrap) simulation bands.
4. **Pricing:** closed-form moments of capped puts and calls under the fitted normal, a Gaussian kernel density, and burn analysis, with the implied risk loading.
5. **Monte Carlo check:** simulation that confirms the closed-form moments, plus a convergence plot.
6. **Figures for the note:** the New York index and QQ plot, and a non-negativity check, i.e. the probability that a fitted normal index is negative (exact, by quadrature, and by importance sampling).

## Data

Daily temperatures come from the NOAA Global Historical Climatology Network – Daily (GHCN-Daily). The New York contract settles on LaGuardia Airport, station USW00014732.

Menne, M. J., Durre, I., Vose, R. S., Gleason, B. E., & Houston, T. G. (2012). An overview of the Global Historical Climatology Network-Daily database. *Journal of Atmospheric and Oceanic Technology*, 29(7), 897–910.

## Citation

```
@misc{benedek2026capped,
  author    = {Benedek, Otto},
  title     = {A closed-form actuarial premium for a capped degree-day put option},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25243719},
  url       = {https://doi.org/10.5281/zenodo.25243719}
}
```

## Acknowledgments

This work began as the author's part of a group project in APMA 4903 (Applied Mathematics Senior Seminar), Columbia University. Thanks to co-presenters Juliana Dangond, Will Li and Pranav Suresh, and to Dr. Chris Wiggins and TA Daniel Burgess. AI tools were used to help test the code, check calculations and format the note.

## License

MIT

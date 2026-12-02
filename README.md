# Daneel: exoplanet detection and atmospheric retrieval

This is a project for the **Computational Astrophysics** course (MSc Astrophysics and Cosmology, University of Padova, Oct 2025 – Feb 2026). It extends the course's `daneel` package template with machine-learning transit detection and Bayesian atmospheric retrieval. It was a group course project, and I did most of the analysis below.

## What I built

**1. Finding exoplanet transits in TESS data with machine learning**
- **Random forest** classifier that labels TESS light curves as transit or non-transit. I ran experiments on the number of trees and the tree depth, and tuned the decision threshold. Best accuracy is about **87%** on the held-out set.
- **Convolutional neural network**: I compared four architectures (conv depth, kernel size, dropout, learning rate), using confusion matrices and optimised thresholds. Precision is **0.82–0.85**.
- A transit-method model and light curves for **TOI-2322 b** and **TOI-6158 b**.
- A GAN that generates synthetic light-curve images.

**2. Atmospheric modelling and Bayesian retrieval**
- Forward models of transmission spectra for **TOI-776 b** and **TOI-6158 b**, with H₂O, CH₄, CO₂ and CO chemistry.
- Bayesian retrievals of planet radius, temperature and H₂O abundance, with posterior distributions, T–p profiles and contribution functions.

| Part | Where |
|---|---|
| Random forest | `src/daneel/detection/random_forest.py`, `Assigment_2/` |
| CNN | `src/daneel/detection/cnn.py`, `Assigment_2/transit_analysis_deep_learning.ipynb` |
| Transit method | `src/daneel/detection/transit*.py` |
| GAN | `src/daneel/dream/` |
| Atmospheres and retrievals | `src/daneel/atmosphere/`, `Assigment_3/` (plots in `*/retrieval_plots/`) |

## Installation

```bash
git clone https://github.com/haimant/exoplanet-detection-ml.git
cd exoplanet-detection-ml
pip install -e .
```

Requires Python 3.10 or newer.

## Usage

```bash
daneel -i <input_file.yaml> [options]
```

| Option | What it runs |
|---|---|
| `-d` | exoplanet detection |
| `-t` | transit method |
| `-a` | atmospheric characterisation from a transmission spectrum |
| `-dt rf` / `-dt cnn` | random-forest / CNN classification |
| `-dream` | GAN light-curve generation |

```bash
daneel -i parameter_TOI-2322_b.yaml -t
daneel -i rf_params.yaml -dt rf
daneel -i rf_params.yaml -dt cnn
daneel -i parameters.yaml -a
```

The package template is by T. Zingales (University of Padova). See [LICENSE](LICENSE).

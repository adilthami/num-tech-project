# Project – Numerical Techniques (C004607, UGent)
## The Barotropic Vorticity Equation: Spectral Model and Aliasing

***Authors:*** Adil Thami, Rossen Dimitrov, Arnaud Matthieu.

---

This repository contains the code for our project on the numerical integration of the barotropic vorticity equation (BVE) on a doubly periodic domain:

$$
\frac{\partial \zeta}{\partial t} + \mathbf{u}\nabla\zeta = 0
$$

We compare a centred finite-difference model with a spectral model, with and without de-aliasing. We study how each scheme handles a small perturbation of a steady state, and whether the linear CFL condition is a valid stability criterion.

The baseline model was provided by Dr. Daan Degrauwe: <https://github.com/ddegrauwe/ugent_numtech/tree/main/projects>.

---

### Repository content

| File | Description |
|---|---|
| `barovort.ipynb` | Development notebook. It builds on the baseline model provided by the lecturer. We wrote our own versions of the functions (finite differences, Laplacian and its inverse, Jacobian) and implemented the spectral model with the treatment of aliasing (2/3 rule, elliptical or rectangular truncation). This notebook served for testing. |
| `bve_experiments.ipynb` | Experiment notebook. It uses the models developed in `barovort.ipynb` to run the two experiments of the report. The way the models are called was optimised using AI, without changing our numerical implementation. |
| `figures/` | Figures produced by `bve_experiments.ipynb` and used in the report. |

---

### Models

All models use the leapfrog scheme in time (forward Euler for the first step) and solve the equation for $\partial\psi/\partial t$ by inverting the Laplacian of the vorticity time tendency.

| Model | | 
|---|---|
| **FD** | Centered Finite Differences
| **SP** |  Spectral model with elliptical truncation (2/3 rule) |
| **SP aliased** |Spectral model with aliasing |

---

### Experiments (`bve_experiments.ipynb`)

*Experiment 1 – Steady state: control vs perturbed runs*

*Experiment 2 – Validity of the linear CFL condition*


---

### Requirements

```bash
python -m venv .venv
source .venv/bin/activate  
# On Windows: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

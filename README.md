# Physics Data Analysis Portfolio

A collection of Jupyter Notebooks from my PHYS285 coursework at the University of Canterbury, showcasing scientific computing and data analysis in Python.

## Projects

### 1. LRC Resonance Analysis
**File:** `lrc_resonance_analysis.ipynb`

Analysis of current vs. frequency and current vs. capacitance in an LRC series circuit. Uses experimental data to determine circuit parameters (gamma, resonant frequency, quality factor) via non-linear curve fitting with SciPy.

**Key techniques:**
- Data loading and cleaning
- SciPy `curve_fit` for parameter estimation
- Uncertainty propagation
- Verification of theoretical relationships (bandwidth = gamma)

**My Role:** I was responsible for the Python coding, curve fitting, error analysis, and interpretation of the resonance curves. Data collection was collaborative.

---

### 2. Hydrogen & Deuterium Spectroscopy
**File:** `hydrogen_deuterium_spectroscopy.ipynb`

Atomic spectroscopy analysis of the Balmer series for hydrogen and deuterium. Constructed a calibration curve using a helium lamp, then determined Rydberg constants from measured wavelengths.

**Key techniques:**
- Spectrometer calibration with linear regression
- Wavelength conversion and uncertainty propagation
- Calculation of Rydberg constants (R_H and R_D)
- Identification of sodium spectral series

**My Role:** I wrote the calibration and fitting code, performed the uncertainty analysis, and wrote the final summary sections. Data collection was collaborative.

---

## Tools Used

- Python 3
- NumPy
- SciPy (curve fitting, optimisation)
- Matplotlib (visualisation)
- Jupyter Notebooks

---

## About

These notebooks were completed as part of PHYS285 (Physics Laboratory) at the University of Canterbury in 2026. They demonstrate my ability to apply physics, mathematics, and Python to real-world experimental data.

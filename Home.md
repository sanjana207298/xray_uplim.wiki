# xray_uplim

**xray_uplim** is a Python package for computing X-ray flux upper limits from non-detection observations with NuSTAR, Swift XRT, XMM-Newton EPIC, and Chandra ACIS. It implements rigorous Bayesian statistical methods (Kraft et al. 1991; Park et al. 2006) and handles the full chain from raw counts and calibration-derived encircled energy fractions (EEF) through to a final count-rate upper limit, and optionally, an upper limit on flux and luminosity.

---

## Features

- **Telescopes supported**: NuSTAR (FPMA + FPMB), Swift XRT (PC and WT modes), XMM-Newton EPIC (MOS1, MOS2, pn), Chandra ACIS
- **Statistical methods**:
  - Bayesian marginalized upper limit (Park et al. 2006; primary method for NuSTAR, Swift, XMM)
  - Kraft, Burrows & Nousek (1991) fixed-background Poisson upper limit
  - Gehrels (1986) Gaussian approximation
  - Chandra: `aprates` (Primini & Kashyap 2014) via CIAO as primary, Bayesian marginalized as fallback
- **Calibration-derived EEF**: PSF encircled energy fractions are derived from telescope calibration files (NuSTAR CALDB 2D PSF images, XMM SAS CCF files, Swift bundled `psfconst_xrt.fits`) and are not approximated by analytic formulae
- **Flexible energy bands**: Seven predefined NuSTAR bands plus custom `(e_lo, e_hi)` tuples; Swift, XMM, and Chandra also have predefined bands and accept custom ranges; spectral power-law weighting when multiple NuSTAR CALDB sub-band files must be combined
- **Multi-observation co-adding**: Observations from the same telescope can be stacked analytically
- **GUI and CLI interfaces**: Interactive region selector GUI (`xray_uplim`) and non-interactive command-line interface (`xray_uplim-cli` or `python run_uplim.py`)
- **Output**: CSV and Excel summary tables, diagnostic plots (radial profile, exposure-map histogram, source/background region image)

---

## Supported Telescopes

| Telescope | Instruments | Energy Range | PSF Method | External Software |
|-----------|-------------|--------------|------------|-------------------|
| NuSTAR | FPMA, FPMB | 3–79 keV | 2D PSF image from CALDB | HEASoft + CALDB |
| Swift XRT | XRT (PC and WT modes) | 0.3–10 keV | King+Gaussian profile from bundled `psfconst_xrt.fits` | None |
| XMM-Newton | MOS1, MOS2, pn | 0.2–10 keV | CCF PSF (bilinear interpolation over energy and off-axis angle) | SAS + CCF |
| Chandra | ACIS | 0.3–10 keV | CALDB PSF via `aprates`; Gaussian model for fallback | CIAO + CALDB |

---

## Quick Start

### Install

```bash
git clone https://github.com/sanjanagupta02/xray_uplim.git
cd xray_uplim
pip install ".[gui]"
```

### Launch the GUI

```bash
xray_uplim
```

The GUI opens an interactive region selector. Choose your telescope, point to your data directory and obsid, draw source and background regions, set your energy band and confidence levels, then click **Run**. All output is written to `ul_products/` inside the observation directory.

### Run from the Command Line

Edit the `CONFIG` block in `run_uplim.py` for your observation, then:

```bash
python run_uplim.py
```

Alternatively, use the YAML-based CLI:

```bash
xray_uplim-cli --template > config.yaml
# edit config.yaml, then:
xray_uplim-cli config.yaml
```

See [Configuration Reference](Configuration-Reference) for all parameters.

---

## Documentation

| Page | Contents |
|------|----------|
| [Installation](Installation) | conda / venv setup, install and dependencies |
| [External Software Setup](External-Software-Setup) | HEASoft+CALDB, SAS+CCF, CIAO |
| [Statistical Methods](Statistical-Methods) | Equations used |
| [NuSTAR Pipeline](NuSTAR-Pipeline) | Energy bands, 2D PSF, FPMA+FPMB combining |
| [Swift XRT Pipeline](Swift-XRT-Pipeline) | PSF, PC and WT modes, energy bands |
| [XMM-Newton EPIC Pipeline](XMM-Newton-EPIC-Pipeline) | SAS preprocessing, MOS/pn, CCF PSF |
| [Chandra ACIS Pipeline](Chandra-ACIS-Pipeline) | aprates, marginalized fallback |
| [Configuration Reference](Configuration-Reference) | All parameters for `run_uplim.py` and `xray_uplim-cli` |
| [Output Files and Plots](Output-Files-and-Plots) | CSV columns, plots, Excel |
| [Troubleshooting](Troubleshooting) | Common issues per telescope |
| [Flux & Luminosity Conversion](Flux-&-Luminosity-Conversion) | Methods used |
| [Tests](Tests) | Sanity checks |
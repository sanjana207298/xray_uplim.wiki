# xray_uplim

**xray_uplim** is a Python package for computing X-ray flux upper limits from non-detection observations with NuSTAR, Swift XRT, XMM-Newton EPIC, and Chandra ACIS. It implements rigorous Bayesian statistical methods (Kraft et al. 1991; Park et al. 2006) and handles the full chain from raw counts and calibration-derived encircled energy fractions (EEF) through to a final count-rate upper limit, ready for flux conversion.

---

## Features

- **Four telescopes supported**: NuSTAR (FPMA + FPMB), Swift XRT (PC mode), XMM-Newton EPIC (MOS1, MOS2, pn), Chandra ACIS
- **Multiple statistical methods**:
  - Bayesian marginalized upper limit (Park et al. 2006; primary method for all telescopes)
  - Kraft, Burrows & Nousek (1991) fixed-background Poisson upper limit
  - Gehrels (1986) Gaussian approximation
  - Chandra: `aprates` (Primini & Kashyap 2014) via CIAO as primary, marginalized Bayesian as fallback
- **Calibration-derived EEF**: PSF encircled energy fractions are derived from telescope calibration files (NuSTAR CALDB 2D PSF images, XMM SAS CCF files, Swift bundled `psfconst_xrt.fits`, Chandra CALDB via `aprates`) and are not approximated by analytic formulae
- **Flexible energy bands**: Seven predefined NuSTAR bands plus custom `(e_lo, e_hi)` tuples; Swift and XMM have predefined bands; spectral power-law weighting when multiple calibration sub-band files must be combined
- **Multi-observation co-adding**: Observations from the same telescope can be stacked analytically
- **GUI and CLI interfaces**: Interactive region selector GUI (`xray_uplim`) and non-interactive command-line interface (`xray_uplim-cli`)
- **Rich output**: CSV and Excel summary tables, diagnostic plots (source/background regions, PSF EEF curves, count-rate UL curves)

---

## Supported Telescopes

| Telescope | Instruments | Energy Range | PSF Method | External Software |
|-----------|-------------|--------------|------------|-------------------|
| NuSTAR | FPMA, FPMB | 3–79 keV | 2D PSF image from CALDB | HEASoft + CALDB |
| Swift XRT | XRT (PC mode) | 0.3–10 keV | King profile from bundled `psfconst_xrt.fits` | None |
| XMM-Newton | MOS1, MOS2, pn | 0.2–12 keV | CCF PSF (via SAS) | SAS + CCF |
| Chandra | ACIS-S, ACIS-I | 0.5–10 keV | CALDB PSF via `aprates` | CIAO + CALDB |

---

## Quick Start

### Install

```bash
pip install xray_uplim
```

### Launch the GUI

```bash
xray_uplim
```

The GUI opens an interactive region selector. Choose your telescope, point to your event file and exposure map, draw source and background regions, set your energy band and confidence level, then click **Run**. Results appear in the output directory you specify.

### Run from the Command Line

```bash
xray_uplim-cli --config my_config.yaml
```

A YAML configuration file specifies all parameters (telescope, file paths, regions, energy band, statistical method, output directory). See [Configuration Reference](Configuration-Reference) for all options.

### Minimal Python API

```python
from xray_uplim import Pipeline

p = Pipeline.from_config("my_config.yaml")
result = p.run()
print(result["count_rate_ul_total"])  # total count-rate UL (cts/s)
```

---

## Documentation

| Page | Contents |
|------|----------|
| [Installation](Installation) | conda / venv setup, pip, editable install |
| [External Software Setup](External-Software-Setup) | HEASoft+CALDB, SAS+CCF, CIAO |
| [Statistical Methods](Statistical-Methods) | All equations, citations, EEF definition |
| [NuSTAR Pipeline](NuSTAR-Pipeline) | Energy bands, 2D PSF, FPMA+FPMB combining |
| [Swift XRT Pipeline](Swift-XRT-Pipeline) | King-profile PSF, PC mode, energy bands |
| [XMM-Newton EPIC Pipeline](XMM-Newton-EPIC-Pipeline) | SAS preprocessing, MOS/pn, CCF PSF |
| [Chandra ACIS Pipeline](Chandra-ACIS-Pipeline) | aprates, marginalized fallback |
| [Configuration Reference](Configuration-Reference) | All YAML/GUI parameters |
| [Output Files and Plots](Output-Files-and-Plots) | CSV columns, plots, Excel |
| [Troubleshooting](Troubleshooting) | Common issues per telescope |

---

## Citation

If you use **xray_uplim** in published work, please cite the relevant statistical references:

- Kraft, Burrows & Nousek 1991, ApJ 374, 344
- Park et al. 2006, ApJ 652, 610
- Gehrels 1986, ApJ 303, 336
- Primini & Kashyap 2014, ApJ 796, 24 (Chandra `aprates`)

And the relevant telescope calibration papers for your instrument (see individual pipeline pages).

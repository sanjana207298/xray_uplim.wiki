# xray_uplim Wiki

**xray_uplim** is a unified Bayesian upper-limit calculator for X-ray non-detections. It supports four major observatories and handles aperture photometry, EEF correction, exposure-map weighting, multi-observation co-adding, and diagnostic plot generation from a single consistent interface.

---

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Environment setup, pip install, platform notes |
| [External Software Setup](External-Software-Setup) | HEASoft / CALDB, SAS / CCF, CIAO |
| [NuSTAR Pipeline](NuSTAR-Pipeline) | FPMA/B extraction, EEF from CALDB PSF, multi-obsid co-adding |
| [Swift XRT Pipeline](Swift-XRT-Pipeline) | PC/WT mode auto-detection, bundled PSF, EEF from psfconst |
| [XMM-Newton EPIC Pipeline](XMM-Newton-EPIC-Pipeline) | MOS1/MOS2/pn, SAS CCF PSF, eexpmap exposure maps |
| [Chandra ACIS Pipeline](Chandra-ACIS-Pipeline) | chandra_repro, aprates Bayesian flux, fluximage |
| [Statistical Methods](Statistical-Methods) | All equations, derivations, citations |
| [Configuration Reference](Configuration-Reference) | Every config parameter for every telescope |
| [Output Files and Plots](Output-Files-and-Plots) | CSV/XLSX column definitions, plot descriptions |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |

---

## Quick-start (GUI)

```bash
# Install (with GUI)
git clone https://github.com/yourusername/nustar_uplim.git
cd nustar_uplim
pip install ".[gui]"

# Launch
xray_uplim
```

Select the observatory, fill in the data directory, ObsID, RA/Dec, and click **Run Pipeline**.

## Quick-start (CLI / Python API)

```bash
# Print a template YAML
xray_uplim-cli --template > config.yaml
# Edit config.yaml, then run
xray_uplim-cli config.yaml
```

Or from Python:

```python
from xray_uplim.nustar.pipeline import run_uplim
run_uplim(
    base_path = "/data/NuSTAR/",
    obsid     = "80202052002",
    ra        = "20:17:11.36",
    dec       = "+58:12:08.1",
    energy_band       = "soft",
    confidence_levels = [0.9545, 0.9973],
    caldb_dir         = "/path/to/caldb",
)
```

---

## Observatory coverage

| Observatory | Instruments | EEF source | Notes |
|-------------|-------------|------------|-------|
| NuSTAR | FPMA, FPMB | CALDB King-profile PSF | Both modules combined automatically |
| Swift XRT | PC mode, WT mode | Bundled `psfconst_xrt.fits` | Mode auto-detected from event file |
| XMM-Newton | MOS1, MOS2, pn | SAS CCF PSF files | Results per instrument, not combined |
| Chandra ACIS | ACIS-S, ACIS-I | CIAO `aprates` + CALDB | Full Bayesian flux via `aprates` |

---

## Method summary

The primary upper limit is **Bayesian marginalized** (Kraft, Burrows & Nousek 1991; extended to marginalise over background), which integrates over the unknown background rate using a Gamma prior informed by the raw background counts. A Gehrels (1986) closed-form estimate is always printed as a cross-check.

**Area ratio** — the conversion factor between background and source aperture — is computed from the **exposure map** (not just geometry), correctly accounting for vignetting differences between the source and background positions.

See [Statistical Methods](Statistical-Methods) for full equations and citations.

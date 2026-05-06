# Chandra ACIS Pipeline

This page documents how **xray_uplim** processes Chandra ACIS observations to produce a count-rate upper limit. The pipeline uses the CIAO tool `aprates` as its primary method, with a Bayesian marginalized fallback when CIAO is not available.

**Requirements**: CIAO installed and initialised, with the Chandra CALDB. See [External Software Setup](External-Software-Setup).

---

## Overview

Chandra ACIS covers 0.5–10 keV with sub-arcsecond angular resolution (on-axis). xray_uplim supports both ACIS-S and ACIS-I configurations.

The primary method for Chandra is the CIAO tool **`aprates`** (Primini & Kashyap 2014), which implements a Bayesian posterior marginalising over background and uses the Chandra CALDB PSF calibration internally. When `aprates` is not available, xray_uplim falls back to the Bayesian marginalized method described in [Statistical Methods](Statistical-Methods), using an EEF pre-computed from CIAO tools.

**References**: Weisskopf et al. 2002, PASP 114, 1 (Chandra); Primini & Kashyap 2014, ApJ 796, 24 (`aprates`).

---

## Primary Method: aprates (CIAO)

### What aprates Does

`aprates` is a Bayesian upper-limit tool shipped with CIAO. Given:

- Source region counts $N_\text{src}$
- Background region counts $N_\text{bkg}$
- Area ratio between source and background apertures
- PSF fraction (EEF) within the source aperture

`aprates` computes the posterior distribution of the source flux and returns upper and lower credible bounds at the specified confidence level. Internally, it uses the Chandra CALDB to model the PSF fraction for the specified source position, energy band, and observation epoch.

### Calibration Distinction

It is important to note that the statistical calculation performed by `aprates` is analytical/Bayesian — but the **EEF and PSF fraction** values it uses as input are derived from the Chandra CALDB. The method is not approximating the PSF analytically; it is using real calibration data.

This is analogous to the other telescopes in xray_uplim:

| Telescope | Statistical method | PSF/EEF source |
|-----------|--------------------|----------------|
| NuSTAR | Bayesian marginalized (numerical) | CALDB 2D PSF images |
| Swift XRT | Bayesian marginalized (numerical) | Bundled `psfconst_xrt.fits` (King profile) |
| XMM-Newton | Bayesian marginalized (numerical) | SAS CCF PSF files |
| **Chandra** | `aprates` (Bayesian) | Chandra CALDB (via `aprates`) |

### How xray_uplim Calls aprates

xray_uplim constructs the `aprates` command with the appropriate parameters and runs it as a subprocess. The CIAO environment must be active (i.e., `ciao.bash` must have been sourced) in the shell from which xray_uplim is run. The output of `aprates` is parsed and the upper limit is extracted.

The key parameters passed to `aprates`:

- Source region file (DS9 format or CIAO region format)
- Background region file
- Event file
- Energy band (PI channel range)
- Confidence level

### aprates Output

`aprates` returns:

- Net source count rate and uncertainty
- Lower and upper credible bounds at the specified CL
- The PSF fraction (EEF) for the source aperture

xray_uplim uses the upper credible bound as the count-rate upper limit.

---

## Fallback Method: Bayesian Marginalized Upper Limit

When CIAO is not installed, not initialised, or `aprates` is unavailable, xray_uplim automatically falls back to the Bayesian marginalized method described in [Statistical Methods](Statistical-Methods).

In this mode:

1. Counts are extracted from the event file directly in Python (using `astropy` and `regions`)
2. The area ratio $\alpha$ is computed from the Chandra exposure map (if provided) or from aperture areas
3. The EEF is pre-computed using CIAO tools (if available) or approximated using the on-axis Chandra PSF model stored in the CALDB

The fallback Bayesian marginalized method uses the same equations as for other telescopes:

$$P(S \leq S_\text{ul} \mid N_\text{src},\, N_\text{bkg},\, \alpha) = \text{CL}$$

with weights $w_j = \binom{N_\text{bkg}}{j} \alpha^j \, \Gamma(N_\text{src}+j+1) / (1+\alpha)^{N_\text{src}+j+1}$, evaluated using the regularised incomplete Gamma function.

The calibration distinction still applies in the fallback mode: the EEF value used is derived from Chandra CALDB data (through CIAO tools), not from a simplified analytic formula.

**References**: Park et al. 2006, ApJ 652, 610; Kraft, Burrows & Nousek 1991, ApJ 374, 344.

---

## Energy Bands

Chandra ACIS covers 0.5–10 keV. Common bands:

| Band name | Energy range (keV) | PI channel range (ACIS) |
|-----------|-------------------|-------------------------|
| `soft` | 0.5–2.0 | 50–200 |
| `hard` | 2.0–7.0 | 200–700 |
| `full` | 0.5–7.0 | 50–700 |
| `broad` | 0.5–10.0 | 50–1000 |
| Custom | $(E_\text{lo}, E_\text{hi})$ | Computed automatically |

PI channel numbers are approximate; xray_uplim converts keV energy ranges to PI channels using the ACIS gain file.

---

## Obtaining Chandra Data

Chandra observations are available from the Chandra Data Archive:

```
https://cda.harvard.edu/chaser/
```

Level 2 event files (processed through the standard CXC pipeline) are the recommended input. These are available for download directly. Standard level-2 products include:

- **Event file**: `acisf<obsid>_repro_evt2.fits`
- **Exposure map**: (if requested, produced by `fluximage` or `mkexpmap`)

Reprocessing with `chandra_repro` is recommended if using CIAO to ensure the latest calibration is applied:

```bash
chandra_repro indir=<obsid>/ outdir=<obsid>_repro/
```

---

## Pipeline Steps

1. **Check CIAO availability**: Test whether `aprates` is on the PATH
2. **Extract counts** (for fallback mode): Sum events in source and background apertures
3. **Compute area ratio**: From exposure map or aperture geometry
4. **Call `aprates`** (primary): Run as subprocess with source/background regions and event file
5. **Parse `aprates` output**: Extract upper-limit count rate at specified CL
6. *(Fallback)* **Compute EEF**: From CIAO/CALDB or pre-tabulated Chandra PSF
7. *(Fallback)* **Apply Bayesian marginalized method**: Numerical quadrature to find $S_\text{ul}$
8. *(Fallback)* **Correct for EEF**: Divide by EEF to get total count-rate upper limit
9. **Write outputs**: CSV, Excel, diagnostic plots

---

## Output Files

| File | Description |
|------|-------------|
| `results_chandra_<obsid>.csv` | Upper-limit results (see [Output Files and Plots](Output-Files-and-Plots)) |
| `results_chandra_<obsid>.xlsx` | Same data in Excel format |
| `eef_chandra_<band>.png/pdf` | EEF curve for the source aperture |
| `regions_chandra_<obsid>.png/pdf` | Source and background regions on the Chandra image |
| `uplim_chandra_<band>.png/pdf` | Count-rate upper-limit curve vs. aperture radius |

The regions plot is always generated when `save_plots=True`.

---

## Configuration Parameters

Key Chandra-specific parameters (see [Configuration Reference](Configuration-Reference) for the full list):

| Parameter | Description | Default |
|-----------|-------------|---------|
| `instrument` | `"ACIS-S"` or `"ACIS-I"` | `"ACIS-S"` |
| `energy_band` | Band name or `(e_lo, e_hi)` tuple (keV) | `"full"` |
| `confidence_level` | Statistical confidence level | `0.95` |
| `stat_method` | `"aprates"` (primary) or `"marginalized"` (fallback) | `"aprates"` |
| `src_radius_arcsec` | Source aperture radius (arcsec) | — |
| `bkg_radius_arcsec` | Background aperture radius (arcsec) | — |
| `ciao_path` | Override for CIAO installation path | Uses `$ASCDS_INSTALL` env var |

---

## Notes

- **CIAO environment must be active**: xray_uplim calls `aprates` as a subprocess. If CIAO is installed but not sourced, set `ciao_path` in the configuration to the CIAO installation directory so xray_uplim can locate the executable.
- **Pile-up**: Chandra ACIS can suffer pile-up for bright on-axis sources. For upper limits (non-detections), pile-up in the source aperture is not a concern. However, if there are bright nearby sources contaminating the background region, this should be checked.
- **Off-axis PSF**: Chandra's PSF degrades significantly off-axis (> 2 arcmin). For off-axis sources, `aprates` accounts for this using the CALDB PSF model. In fallback mode, be aware that the EEF approximation may be less accurate for large off-axis angles.

# Configuration Reference

All configuration is handled through the `Config` (NuSTAR), `SwiftConfig`, `XMMConfig`, and `ChandraConfig` dataclass objects. In the GUI, each field corresponds to a form widget. In the CLI, fields are written in YAML or JSON.

---

## Common parameters (all telescopes)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ra` | str or float | **required** | Source RA — "HH:MM:SS.ss" or decimal degrees |
| `dec` | str or float | **required** | Source Dec — "±DD:MM:SS.s" or decimal degrees |
| `obsid` | str or list | **required** | Observation ID(s). List → co-added |
| `energy_band` | str or tuple | `'soft'` | Named band or `(e_lo, e_hi)` in keV |
| `src_radius_arcsec` | float | telescope default | Source aperture radius (arcsec) |
| `bkg_radius_arcsec` | float | telescope default | Background outer radius (arcsec) |
| `bkg_inner_factor` | float | `1.5` | Inner radius = `src_radius × bkg_inner_factor` |
| `bkg_mode` | str | `'annulus'` | `'annulus'` or `'manual'` |
| `bkg_ra` | str | `''` | Background circle centre RA (manual mode only) |
| `bkg_dec` | str | `''` | Background circle centre Dec (manual mode only) |
| `confidence_levels` | list | `[0.9973]` | One-sided CL(s) — e.g. `[0.9, 0.9545, 0.9973]` |
| `exp_stat` | str | `'median'` | Exposure summary statistic: `'median'`, `'mean'`, `'psf_weighted'` |
| `psf_fwhm_arcsec` | float | telescope default | PSF FWHM for `psf_weighted` exposure statistic only |
| `save_plots` | bool | `True` | Save diagnostic PNG/PDF plots |
| `use_gui` | bool | `False` | Open interactive region selector before running |
| `gui_per_obs` | bool | `False` | Open GUI for every observation (multi-obs mode) |

---

## NuSTAR-specific parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `base_path` | str | **required** | Root data directory (contains obsid subdirectories) |
| `modules` | list | `['A', 'B']` | FPMs to process — subset of `['A', 'B']` |
| `src_radius_arcsec` | float | `30.0` | Source aperture radius |
| `bkg_radius_arcsec` | float | `90.0` | Background outer radius |
| `bkg_inner_factor` | float | `1.5` | Annulus inner radius = src_radius × 1.5 |
| `caldb_dir` | str | `''` | CALDB root directory; uses `$CALDB` if empty |
| `psf_fwhm_arcsec` | float | `18.0` | PSF FWHM (arcsec) — used only for `psf_weighted` |
| `psf_gamma` | float | `1.7` | King profile slope γ — used in EEF integration |

**Named energy bands (NuSTAR)**:

| Band | Range |
|------|-------|
| `soft` | 3–10 keV |
| `hard` | 10–79 keV |
| `full` | 3–79 keV |
| `ultra` | 35–79 keV |

---

## Swift XRT-specific parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `data_dir` | str | **required** | Root data directory (contains obsid subdirectories) |
| `src_radius_arcsec` | float | `20.0` | Source aperture radius |
| `bkg_radius_arcsec` | float | `60.0` | Background outer radius |
| `bkg_inner_factor` | float | `1.5` | Annulus inner radius factor |
| `psf_file` | str | `''` | Path to `psfconst_xrt.fits`; uses bundled file if empty |
| `psf_fwhm_arcsec` | float | `6.0` | PSF FWHM for `psf_weighted` statistic |

**Named energy bands (Swift XRT)**:

| Band | Range |
|------|-------|
| `soft` | 0.3–2.0 keV |
| `hard` | 2.0–10.0 keV |
| `full` | 0.3–10.0 keV |

---

## XMM-Newton EPIC-specific parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `data_dir` | str | **required** | ODF working directory |
| `instruments` | list | `['MOS1','MOS2','PN']` | EPIC cameras to process |
| `src_radius_arcsec` | float | `20.0` | Source aperture radius |
| `bkg_radius_arcsec` | float | `60.0` | Background outer radius |
| `bkg_inner_factor` | float | `1.5` | Annulus inner factor |
| `psf_dir` | str | `''` | CCF directory; uses `$SAS_CCFPATH` if empty |

**PSF FWHM defaults per instrument** (for `psf_weighted` only):

| Instrument | Default PSF FWHM |
|------------|-----------------|
| MOS1 | 4.5″ |
| MOS2 | 4.5″ |
| PN | 6.0″ |

**Named energy bands (XMM)**:

| Band | Range |
|------|-------|
| `soft` | 0.5–2.0 keV |
| `hard` | 2.0–10.0 keV |
| `full` | 0.5–10.0 keV |

---

## Chandra ACIS-specific parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `base_path` | str | **required** | Root data directory (contains obsid subdirectories) |
| `src_radius_arcsec` | float | `2.5` | Source aperture radius |
| `bkg_radius_arcsec` | float | `15.0` | Background outer radius |
| `bkg_inner_factor` | float | `2.0` | Annulus inner factor |
| `ciao_prefix` | str | `''` | CIAO installation directory; uses `$ASCDS_INSTALL` if empty |
| `psf_fwhm_arcsec` | float | `1.5` | On-axis PSF FWHM (used for Gaussian EEF estimate only) |

**Named energy bands (Chandra)**:

| Band | Range |
|------|-------|
| `soft` | 0.5–2.0 keV |
| `hard` | 2.0–7.0 keV |
| `full` | 0.5–7.0 keV |

---

## Exposure statistic options

| Option | Description | When to use |
|--------|-------------|-------------|
| `median` | Median of non-zero exposure-map pixels in source aperture | **Recommended** — robust to edge effects and chip gaps |
| `mean` | Mean of non-zero pixels | Fine when vignetting variation across aperture is small (<5%) |
| `psf_weighted` | PSF-weighted mean (Gaussian PSF of specified FWHM) | Diagnostic only; requires well-known on-axis PSF FWHM |

---

## Background modes

| Mode | Description |
|------|-------------|
| `annulus` | Background taken from an annulus centred on the source: inner radius = `src_radius × bkg_inner_factor`, outer radius = `bkg_radius_arcsec` |
| `manual` | Background taken from a circle of radius `bkg_radius_arcsec` centred on (`bkg_ra`, `bkg_dec`); useful when the source is near a chip edge or bright neighbour |

In the interactive GUI, dragging the background circle automatically switches `bkg_mode` to `manual` and stores the chosen sky coordinates.

---

## YAML config file template

Generate a blank template for any telescope:

```bash
xray_uplim-cli --template --telescope nustar > config_nustar.yaml
xray_uplim-cli --template --telescope swift  > config_swift.yaml
xray_uplim-cli --template --telescope xmm    > config_xmm.yaml
xray_uplim-cli --template --telescope chandra > config_chandra.yaml
```

Run any config file:

```bash
xray_uplim-cli config.yaml     # YAML
xray_uplim-cli config.json     # JSON also accepted
```

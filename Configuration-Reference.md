# Configuration Reference

This page documents every configuration parameter accepted by **xray_uplim**, covering both ways to run from the command line.

---

There are two ways to run xray_uplim from the command line. Both accept exactly the same parameter names.

### Option 1 — Edit `run_uplim.py` directly (recommended)

Open `run_uplim.py`, set `OBSERVATORY` to your telescope, fill in the relevant `CONFIG` dict, and run:

```bash
python run_uplim.py
```

### Option 2 — YAML or JSON config file via `xray_uplim-cli`

Create a YAML (or JSON) file using the template:

```bash
xray_uplim-cli --template > config.yaml
# edit config.yaml, then:
xray_uplim-cli config.yaml
```

The YAML keys are identical to the Python dict keys in `run_uplim.py`. The `observatory:` key (required) replaces the `OBSERVATORY` variable.

---

## Parameters Common to All Telescopes

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ra` | string or float | — | Source RA. Accepts sexagesimal `"HH:MM:SS.ss"` or decimal degrees |
| `dec` | string or float | — | Source Dec. Accepts sexagesimal `"±DD:MM:SS.ss"` or decimal degrees |
| `src_radius_arcsec` | float | — | Source aperture radius (arcsec) |
| `bkg_radius_arcsec` | float | — | Outer radius of background annulus (arcsec) |
| `bkg_inner_factor` | float | — | Inner radius of background annulus = `src_radius_arcsec × bkg_inner_factor`. Set to `1.0` for an annulus that starts immediately outside the source aperture |
| `bkg_mode` | string | `"annulus"` | `"annulus"` — background annulus centred on source. `"manual"` — background circle centred on `bkg_ra`/`bkg_dec` |
| `bkg_ra` | string or float | `""` | Background region centre RA. Only used when `bkg_mode = "manual"` |
| `bkg_dec` | string or float | `""` | Background region centre Dec. Only used when `bkg_mode = "manual"` |
| `energy_band` | string or tuple | `"full"` | Named band (telescope-specific, see below) or custom tuple `(e_lo, e_hi)` in keV |
| `confidence_levels` | list of float | `[0.6827, 0.9545, 0.9973]` | One or more confidence levels for the upper limit (≈ 1σ, 2σ, 3σ). All are written to the CSV; only the last value is printed to the terminal |
| `use_gui` | bool | `True` | If `True`, open the interactive matplotlib region selector before running the pipeline. Requires a display |
| `gui_per_obs` | bool | `False` | If `True`, open a separate region-selector window for each observation. Useful when pointings differ or the source is near a chip edge in some obs. If `False`, the apertures from the first observation are reused for all subsequent ones |
| `save_plots` | bool | `True` | Save diagnostic plots (radial profile, exposure-map histogram, sky region image) to `ul_products/` |

All outputs are written to a `ul_products/` subdirectory created inside the observation directory. There is no `output_dir` parameter.

---

## NuSTAR Parameters

```python
NUSTAR = dict(
    base_path         = "/path/to/NuSTAR/data/",
    obsid             = "80802504004",          # or list: ["80802504004", "80802504002"]
    caldb_dir         = "",                     # leave empty to use $CALDB
    ra                = "05:00:13.721",
    dec               = "-03:20:51.22",
    src_radius_arcsec = 60.0,
    bkg_radius_arcsec = 200.0,
    bkg_inner_factor  = 1.2,
    psf_fwhm_arcsec   = 18.0,
    energy_band       = "full",
    modules           = ["A", "B"],
    bkg_mode          = "annulus",
    bkg_ra            = "",
    bkg_dec           = "",
    exp_stat          = "median",
    psf_gamma         = 2.0,
    confidence_levels = [0.6827, 0.9545, 0.9973],
    use_gui           = True,
    gui_per_obs       = True,
    save_plots        = True,
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `base_path` | string | — | Parent directory containing one sub-folder per obsid. The pipeline looks for `<base_path>/<obsid>/event_cl/nu<obsid>A01_cl.evt` etc. |
| `obsid` | string or list | — | One obsid string, or a list of obsids to co-add. Co-adding sums counts and exposures across all listed observations |
| `caldb_dir` | string | `""` | Path to the CALDB root directory. Leave empty to use the `$CALDB` environment variable |
| `psf_fwhm_arcsec` | float | `18.0` | NuSTAR PSF FWHM in arcsec. Used only for the PSF-weighted exposure statistic (`exp_stat = "psf_weighted"`), not for EEF computation. Harrison et al. 2013 give ~18″ on-axis; increase for off-axis sources |
| `modules` | list | `["A", "B"]` | Which focal-plane modules to process. Set to `["A"]` or `["B"]` to process only one |
| `exp_stat` | string | `"median"` | How to summarise the exposure map inside the source aperture: `"median"`, `"mean"`, or `"psf_weighted"` |
| `psf_gamma` | float | `2.0` | Power-law spectral index Γ for combining multiple NuSTAR CALDB PSF sub-band files. Only relevant for the `full` band and custom bands that span more than one CALDB file. See [NuSTAR Pipeline](NuSTAR-Pipeline) |

### NuSTAR Energy Bands

| `energy_band` | Energy range | CALDB file(s) |
|---------------|-------------|---------------|
| `"extra-soft"` | 3.0–4.5 keV | `nuXX2dpsfen1` |
| `"soft"` | 4.5–6.0 keV | `nuXX2dpsfen2` |
| `"iron"` | 6.0–8.0 keV | `nuXX2dpsfen3` |
| `"medium"` | 8.0–12.0 keV | `nuXX2dpsfen4` |
| `"hard"` | 12.0–20.0 keV | `nuXX2dpsfen5` |
| `"ultra-hard"` | 20.0–79.0 keV | `nuXX2dpsfen6` |
| `"full"` | 3.0–79.0 keV | All 6 (spectrally weighted) |
| `(e_lo, e_hi)` | Custom (keV) | Appropriate sub-band file(s) |

---

## Swift XRT Parameters

```python
SWIFT = dict(
    data_dir          = "/path/to/Swift/data/",
    obsid             = "03000397004",          # or list: ["03000397004", "03000397002"]
    ra                = "16:33:29.416",
    dec               = "-06:22:49.51",
    src_radius_arcsec = 20.0,
    bkg_radius_arcsec = 80.0,
    bkg_inner_factor  = 1.5,
    psf_fwhm_arcsec   = 6.0,
    energy_band       = "full",
    bkg_mode          = "annulus",
    bkg_ra            = "",
    bkg_dec           = "",
    exp_stat          = "median",
    psf_file          = "",
    confidence_levels = [0.6827, 0.9545, 0.9973],
    use_gui           = True,
    gui_per_obs       = True,
    save_plots        = True,
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `data_dir` | string | — | Parent directory containing one sub-folder per obsid. The pipeline looks for `<data_dir>/<obsid>/xrt/event/sw<obsid>xwtw2po_cl.evt` (PC mode) and `<data_dir>/<obsid>/xrt/expmap/sw<obsid>xpc_ex.img` |
| `obsid` | string or list | — | One obsid string, or a list of obsids to co-add |
| `psf_fwhm_arcsec` | float | `6.0` | XRT PSF FWHM in arcsec. Used only for the PSF-weighted exposure statistic (`exp_stat = "psf_weighted"`), not for EEF computation |
| `exp_stat` | string | `"median"` | How to summarise the exposure map: `"median"`, `"mean"`, or `"psf_weighted"` |
| `psf_file` | string | `""` | Path to a PSF calibration file. Leave empty to use the bundled `psfconst_xrt.fits` (= `swxpsf20010101v004.fits` from Moretti et al. 2005). Set only if you have a newer or custom calibration file |

### Swift XRT Energy Bands

| `energy_band` | Energy range |
|---------------|-------------|
| `"ultrasoft"` | 0.3–1.0 keV |
| `"soft"` | 0.3–1.5 keV |
| `"hard"` | 1.5–10.0 keV |
| `"full"` | 0.3–10.0 keV |
| `(e_lo, e_hi)` | Custom (keV) |

---

## XMM-Newton EPIC Parameters

```python
XMM = dict(
    data_dir          = "/path/to/XMM/data/",   # directory of the obj with obs id(s) #ODF directory has epproc/emproc output
    obsid             = "0881990901",            # or list: ["0881990901", "0881990902"]
    ra                = "05:00:13.721",
    dec               = "-03:20:51.22",
    src_radius_arcsec = 20.0,
    bkg_radius_arcsec = 60.0,
    bkg_inner_factor  = 1.5,
    psf_fwhm_arcsec   = 5.0,
    energy_band       = "full",
    instruments       = ["MOS1", "MOS2", "PN"],
    bkg_mode          = "annulus",
    bkg_ra            = "",
    bkg_dec           = "",
    exp_stat          = "median",
    psf_dir           = "",
    confidence_levels = [0.6827, 0.9545, 0.9973],
    use_gui           = True,
    gui_per_obs       = False,
    save_plots        = True,
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `data_dir` | string | — | ODF working directory containing the processed event files (`*MIEVLI*.FTZ`, `*M2EVLI*.FTZ`, `*PNEVLI*.FTZ`) and exposure maps (`*EXPMAP*.FTZ`) produced by `emproc`/`epproc` and `eexpmap` |
| `obsid` | string or list | — | One obsid string, or a list of obsids to co-add |
| `instruments` | list | `["MOS1", "MOS2", "PN"]` | Which EPIC instruments to process. Any subset is valid, e.g. `["PN"]` |
| `psf_fwhm_arcsec` | float | `5.0` | PSF FWHM in arcsec. Used only for the PSF-weighted exposure statistic. MOS on-axis FWHM ≈ 4.5″, pn ≈ 6″ |
| `exp_stat` | string | `"median"` | How to summarise the exposure map: `"median"`, `"mean"`, or `"psf_weighted"` |
| `psf_dir` | string | `""` | Directory containing XMM PSF calibration files (`XRT1_XPSF_*.CCF`, `XRT2_XPSF_*.CCF`, `XRT3_XPSF_*.CCF`). Leave empty — `$SAS_CCFPATH` is checked automatically. Only set explicitly if SAS is not initialised in your shell |

### XMM-Newton EPIC Energy Bands

| `energy_band` | Energy range |
|---------------|-------------|
| `"ultrasoft"` | 0.2–0.5 keV |
| `"soft"` | 0.5–2.0 keV |
| `"medium"` | 1.0–2.0 keV |
| `"hard"` | 2.0–10.0 keV |
| `"full"` | 0.2–12.0 keV |
| `(e_lo, e_hi)` | Custom (keV) |

---

## Chandra ACIS Parameters

```python
CHANDRA = dict(
    base_path         = "/path/to/Chandra/data/",
    obsid             = "26631",                # or list: ["26631", "26632"]
    ra                = "11:30:05.94",
    dec               = "+09:16:57.37",
    src_radius_arcsec = 5.0,
    bkg_radius_arcsec = 15.0,
    bkg_inner_factor  = 1.0,
    psf_fwhm_arcsec   = 0.9,
    energy_band       = (0.3, 10.0),
    bkg_mode          = "annulus",
    bkg_ra            = "",
    bkg_dec           = "",
    confidence_levels = [0.6827, 0.9545, 0.9973],
    ciao_prefix       = "",
    run_repro         = True,
    use_aprates       = True,
    use_gui           = True,
    gui_per_obs       = False,
    save_plots        = True,
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `base_path` | string | — | Parent directory containing one sub-folder per obsid in the standard CDA layout (`primary/`, `secondary/`). The pipeline looks for the level-2 event file in `<base_path>/<obsid>/primary/` |
| `obsid` | string or list | — | One obsid string, or a list of obsids to co-add |
| `psf_fwhm_arcsec` | float | `0.9` | Chandra ACIS PSF FWHM in arcsec. Used only for the Bayesian marginalized fallback (when CIAO `aprates` is not available): the FWHM defines the Gaussian EEF model `EEF(r) = 1 − exp(−r²/2σ²)`. On-axis ACIS FWHM ≈ 0.5–1″; increase for off-axis sources |
| `ciao_prefix` | string | `""` | CIAO installation root directory. Leave empty — the CIAO conda environment is auto-detected from `$ASCDS_INSTALL`. Set explicitly only if auto-detection fails, e.g. `"/opt/miniconda3/envs/ciao-4.16"` |
| `run_repro` | bool | `True` | If `True`, automatically run `chandra_repro` to create a `repro/` directory if one does not already exist inside the obsid folder |
| `use_aprates` | bool | `True` | If `True` (recommended), use CIAO `aprates` as the primary upper-limit method. If `False`, or if CIAO is not initialised, fall back to the pure-Python Bayesian marginalized method |

### Chandra ACIS Energy Bands

| `energy_band` | Energy range |
|---------------|-------------|
| `"ultrasoft"` | 0.3–1.0 keV |
| `"soft"` | 0.5–2.0 keV |
| `"medium"` | 2.0–4.0 keV |
| `"hard"` | 4.0–7.0 keV |
| `"broad"` | 0.5–7.0 keV |
| `"full"` | 0.5–10.0 keV |
| `(e_lo, e_hi)` | Custom (keV) |

---

## Multi-Observation Co-Adding

Pass a list to `obsid` for any telescope:

```python
obsid = ["80802504004", "80802504002", "80802504006"]
```

The pipeline processes each observation independently, then co-adds counts, scaled backgrounds, and effective exposures to produce a single combined upper limit. Individual per-observation rows are also written to the output CSV so you can inspect them separately.

For NuSTAR, co-adding works across both observations and modules: each obsid × module combination is processed independently, and the final combined row covers all of them.

---

## `exp_stat` — Exposure Statistic

Controls how the effective exposure time is derived from the exposure map inside the source aperture. This affects the count-rate calculation but not the EEF.

| Value | Description |
|-------|-------------|
| `"median"` | Median exposure-map value inside the source aperture (default; robust to hot pixels and chip gaps) |
| `"mean"` | Mean exposure-map value inside the source aperture |
| `"psf_weighted"` | PSF-weighted mean: pixels closer to the source centre are weighted more heavily, using a Gaussian kernel with the width set by `psf_fwhm_arcsec` |

---

## `psf_gamma` — NuSTAR Spectral Weighting

Relevant only for NuSTAR when the selected `energy_band` spans more than one CALDB PSF sub-band file (i.e. `"full"` band or a custom band crossing a sub-band boundary). Has no effect for single-sub-band bands (`"soft"`, `"iron"`, etc.).

For a power-law spectrum $F(E) \propto E^{-\Gamma}$, the weight for sub-band $i$ is:

$$w_i \propto \int_{E_{i,\text{lo}}}^{E_{i,\text{hi}}} E^{-\Gamma}\,dE$$

For the default $\Gamma = 2$ this simplifies to $w_i = 1/E_{i,\text{lo}} - 1/E_{i,\text{hi}}$.

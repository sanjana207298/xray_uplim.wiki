# Configuration Reference

**xray_uplim** is configured via a YAML file (for the CLI, `xray_uplim-cli`) or equivalently through the GUI (`xray_uplim`). This page documents all available configuration parameters, their types, defaults, and which telescopes they apply to.

---

## Configuration File Format

A minimal configuration file has the following structure:

```yaml
telescope: nustar          # Required: nustar | swift | xmm | chandra
observation_id: 60001110   # Optional: used in output filenames

# Input files
event_file_A: /data/nustar/obs/nu60001110A01_cl.evt
event_file_B: /data/nustar/obs/nu60001110B01_cl.evt
expmap_A: /data/nustar/obs/nu60001110A01_ex.img
expmap_B: /data/nustar/obs/nu60001110B01_ex.img

# Source and background positions
src_ra: 123.456
src_dec: -45.678
src_radius_arcsec: 30.0

bkg_ra: 123.500
bkg_dec: -45.700
bkg_radius_arcsec: 60.0

# Analysis parameters
energy_band: full
confidence_level: 0.95
stat_method: marginalized

# Output
output_dir: /results/nustar_uplim/
save_plots: true
```

All parameters described below can be placed in this YAML file or set through the GUI.

---

## Universal Parameters

These parameters apply to all telescopes.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `telescope` | string | Yes | — | Telescope identifier: `nustar`, `swift`, `xmm`, or `chandra` |
| `observation_id` | string/int | No | `""` | Observation ID; used in output filenames |
| `output_dir` | string | Yes | — | Directory where all output files are written |
| `save_plots` | bool | No | `true` | If true, generate and save all diagnostic plots |
| `confidence_level` | float | No | `0.95` | Confidence level for the upper limit (0 < CL < 1). Common values: 0.90, 0.95, 0.99 |
| `stat_method` | string | No | `"marginalized"` | Statistical method: `"marginalized"` (Park et al. 2006), `"kraft"` (Kraft et al. 1991), or `"gehrels"` (Gehrels 1986) |
| `src_ra` | float | Yes | — | Source right ascension (degrees, J2000) |
| `src_dec` | float | Yes | — | Source declination (degrees, J2000) |
| `src_radius_arcsec` | float | Yes | — | Source aperture radius (arcsec) |
| `bkg_ra` | float | Yes | — | Background region center right ascension (degrees) |
| `bkg_dec` | float | Yes | — | Background region center declination (degrees) |
| `bkg_radius_arcsec` | float | Yes | — | Background region radius (arcsec). Must enclose the background annulus or circle |
| `bkg_inner_radius_arcsec` | float | No | `0.0` | Inner radius for annular background (arcsec). Set to 0 for circular background |
| `use_expmap` | bool | No | `true` | If true, compute area ratio from exposure map. If false, use geometric ratio |

---

## NuSTAR-Specific Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `event_file_A` | string | Yes | — | Path to FPMA cleaned event file (`.evt`) |
| `event_file_B` | string | Yes | — | Path to FPMB cleaned event file (`.evt`) |
| `expmap_A` | string | No | — | Path to FPMA exposure map (`.img`). Required if `use_expmap: true` |
| `expmap_B` | string | No | — | Path to FPMB exposure map (`.img`). Required if `use_expmap: true` |
| `energy_band` | string or list | No | `"full"` | Named band or `[e_lo, e_hi]` in keV. See table below |
| `psf_gamma` | float | No | `2.0` | Power-law spectral index $\Gamma$ for PSF spectral weighting. Used when combining multiple CALDB PSF sub-band files |
| `caldb_path` | string | No | `$CALDB` | Override CALDB path. Default uses the `$CALDB` environment variable |
| `combine_modules` | bool | No | `true` | If true, produce a combined FPMA+FPMB row in the output |

### NuSTAR Energy Band Options

| `energy_band` value | Energy range | CALDB file(s) |
|---------------------|-------------|---------------|
| `"extra-soft"` | 3.0–4.5 keV | `nuXX2dpsfen1` |
| `"soft"` | 4.5–6.0 keV | `nuXX2dpsfen2` |
| `"iron"` | 6.0–8.0 keV | `nuXX2dpsfen3` |
| `"medium"` | 8.0–12.0 keV | `nuXX2dpsfen4` |
| `"hard"` | 12.0–20.0 keV | `nuXX2dpsfen5` |
| `"ultra-hard"` | 20.0–79.0 keV | `nuXX2dpsfen6` |
| `"full"` | 3.0–79.0 keV | All 6 (spectrally weighted) |
| `[e_lo, e_hi]` | Custom (keV) | Appropriate sub-band file(s) |

For `"full"` and any custom band spanning multiple sub-band files, PSFs are combined with spectral weights $w_i \propto 1/E_{i,\text{lo}} - 1/E_{i,\text{hi}}$ (for the default $\Gamma = 2$). The `psf_gamma` parameter controls this weighting.

---

## Swift XRT-Specific Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `event_file` | string | Yes | — | Path to Swift XRT PC-mode cleaned event file |
| `expmap` | string | No | — | Path to Swift XRT exposure map |
| `energy_band` | string or list | No | `"full"` | Named band or `[e_lo, e_hi]` in keV. See table below |
| `mode` | string | No | `"PC"` | Readout mode. Currently only `"PC"` (Photon Counting) is supported |
| `psf_file` | string | No | (bundled) | Path to PSF calibration file. Default uses the bundled `psfconst_xrt.fits` |

### Swift XRT Energy Band Options

| `energy_band` value | Energy range |
|---------------------|-------------|
| `"soft"` | 0.3–2.0 keV |
| `"hard"` | 2.0–10.0 keV |
| `"full"` | 0.3–10.0 keV |
| `[e_lo, e_hi]` | Custom (keV) |

---

## XMM-Newton EPIC-Specific Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `instruments` | list | No | `["MOS1","MOS2","pn"]` | List of instruments to process |
| `event_file_MOS1` | string | Cond. | — | Path to MOS1 event file (required if `MOS1` in `instruments`) |
| `event_file_MOS2` | string | Cond. | — | Path to MOS2 event file (required if `MOS2` in `instruments`) |
| `event_file_pn` | string | Cond. | — | Path to pn event file (required if `pn` in `instruments`) |
| `expmap_MOS1` | string | No | — | Path to MOS1 exposure map |
| `expmap_MOS2` | string | No | — | Path to MOS2 exposure map |
| `expmap_pn` | string | No | — | Path to pn exposure map |
| `energy_band` | string or list | No | `"full"` | Named band or `[e_lo, e_hi]` in keV |
| `odf_dir` | string | No | — | Path to ODF working directory (where `ccf.cif` and event files reside) |
| `ccf_path` | string | No | `$SAS_CCF` | Override CCF path. Default uses `$SAS_CCF` environment variable |

### XMM-Newton Energy Band Options

| `energy_band` value | Energy range |
|---------------------|-------------|
| `"soft"` | 0.2–2.0 keV |
| `"hard"` | 2.0–12.0 keV |
| `"full"` | 0.2–12.0 keV |
| `[e_lo, e_hi]` | Custom (keV) |

---

## Chandra ACIS-Specific Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `instrument` | string | No | `"ACIS-S"` | Detector configuration: `"ACIS-S"` or `"ACIS-I"` |
| `event_file` | string | Yes | — | Path to Chandra level-2 event file |
| `expmap` | string | No | — | Path to Chandra exposure map |
| `energy_band` | string or list | No | `"full"` | Named band or `[e_lo, e_hi]` in keV |
| `stat_method` | string | No | `"aprates"` | `"aprates"` (primary, requires CIAO) or `"marginalized"` (fallback) |
| `ciao_path` | string | No | `$ASCDS_INSTALL` | Override CIAO installation path |

### Chandra Energy Band Options

| `energy_band` value | Energy range |
|---------------------|-------------|
| `"soft"` | 0.5–2.0 keV |
| `"hard"` | 2.0–7.0 keV |
| `"full"` | 0.5–7.0 keV |
| `"broad"` | 0.5–10.0 keV |
| `[e_lo, e_hi]` | Custom (keV) |

---

## Multi-Observation Configuration

To co-add multiple observations, provide a list of observation blocks:

```yaml
telescope: nustar
observations:
  - observation_id: "60001110"
    event_file_A: /data/obs1/nu60001110A01_cl.evt
    event_file_B: /data/obs1/nu60001110B01_cl.evt
    expmap_A: /data/obs1/nu60001110A01_ex.img
    expmap_B: /data/obs1/nu60001110B01_ex.img
    src_ra: 123.456
    src_dec: -45.678
  - observation_id: "60001111"
    event_file_A: /data/obs2/nu60001111A01_cl.evt
    event_file_B: /data/obs2/nu60001111B01_cl.evt
    expmap_A: /data/obs2/nu60001111A01_ex.img
    expmap_B: /data/obs2/nu60001111B01_ex.img
    src_ra: 123.456
    src_dec: -45.678

# Shared parameters
src_radius_arcsec: 30.0
bkg_ra: 123.500
bkg_dec: -45.700
bkg_radius_arcsec: 60.0
energy_band: full
confidence_level: 0.95
output_dir: /results/stacked/
```

The combined totals $N_\text{tot}$, $B_\text{tot}$, $t_\text{tot}$ and $\text{EEF}_\text{eff}$ are computed across all listed observations and appear as an additional combined row in the output.

---

## psf_gamma Parameter Details

The `psf_gamma` parameter controls the spectral index $\Gamma$ used to weight the NuSTAR CALDB PSF sub-band files when they must be combined (for the `full` band or custom multi-sub-band bands):

$$w_i \propto \frac{E_{i,\text{lo}}^{1-\Gamma} - E_{i,\text{hi}}^{1-\Gamma}}{\Gamma - 1}$$

For $\Gamma = 2$ (default): $w_i = 1/E_{i,\text{lo}} - 1/E_{i,\text{hi}}$.

| `psf_gamma` | Spectral assumption | Typical use case |
|-------------|---------------------|------------------|
| `1.5` | Hard power law | AGN hard X-ray |
| `2.0` | Standard non-thermal (default) | X-ray binaries, AGN |
| `2.5` | Softer power law | Soft X-ray sources |

For single-sub-band bands (e.g., `soft`, `iron`), `psf_gamma` has no effect because only one CALDB file is used.
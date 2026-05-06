# Output Files and Plots

**xray_uplim** writes results to the directory specified by `output_dir` in the configuration. This page describes all output files: the CSV results table (with full column definitions), the Excel workbook, and the diagnostic plots.

---

## Results CSV

The primary output is a CSV file named:

```
results_<telescope>_<obsid>.csv
```

For example: `results_nustar_60001110.csv`, `results_swift_00034567.csv`, `results_xmm_0112530401.csv`.

Each row in the CSV corresponds to one instrument or module. For NuSTAR, there are three rows: FPMA, FPMB, and the combined FPMA+FPMB result. For XMM-Newton, there is one row per processed instrument (MOS1, MOS2, pn). For Swift XRT and Chandra ACIS, there is one row per observation.

### CSV Column Definitions

| Column | Units | Description |
|--------|-------|-------------|
| `telescope` | — | Telescope name (e.g., `nustar`, `swift`, `xmm`, `chandra`) |
| `instrument` | — | Instrument/module identifier (e.g., `FPMA`, `FPMB`, `combined`, `MOS1`, `pn`) |
| `observation_id` | — | Observation identifier from configuration |
| `energy_band` | — | Named band or `(e_lo, e_hi)` tuple |
| `energy_lo_keV` | keV | Lower energy of the band |
| `energy_hi_keV` | keV | Upper energy of the band |
| `N_src` | counts | Raw counts in the source aperture |
| `N_bkg_raw` | counts | Raw counts in the background aperture (before scaling) |
| `B_scaled` | counts | Background counts scaled to source aperture area: $\alpha \cdot N_\text{bkg\_raw}$ |
| `area_ratio` | — | Exposure-weighted area ratio $\alpha = \sum_\text{src} E_{ij} / \sum_\text{bkg} E_{ij}$ |
| `t_eff_s` | seconds | Effective exposure time in the source aperture |
| `eef` | — | Encircled energy fraction at the source aperture radius (0 < EEF ≤ 1) |
| `src_radius_arcsec` | arcsec | Source aperture radius |
| `bkg_radius_arcsec` | arcsec | Background aperture outer radius |
| `src_ra_deg` | degrees | Source right ascension (J2000) |
| `src_dec_deg` | degrees | Source declination (J2000) |
| `off_axis_arcsec` | arcsec | Source off-axis angle (NuSTAR and Chandra only) |
| `confidence_level` | — | Confidence level used (e.g., 0.95) |
| `stat_method` | — | Statistical method used (`marginalized`, `kraft`, `gehrels`, or `aprates`) |
| `count_rate_ul_aperture` | cts/s | Count-rate upper limit within the source aperture (not EEF-corrected) |
| `count_rate_ul_total` | cts/s | Total count-rate upper limit corrected for EEF: $S_\text{ul} / (t_\text{eff} \cdot \text{EEF})$ |
| `psf_gamma` | — | Spectral index used for PSF weighting (NuSTAR only) |
| `caldb_version` | — | CALDB version string (where applicable) |
| `notes` | — | Any warnings or special conditions (e.g., `"aprates fallback used"`) |

### Using the CSV for Manual Co-Adding

The CSV contains all columns necessary to manually co-add observations or combine MOS1 and MOS2. The required columns are: `N_src`, `N_bkg_raw`, `B_scaled`, `area_ratio`, `t_eff_s`, `eef`, `confidence_level`.

See [Statistical Methods — Multi-Observation Co-Adding](Statistical-Methods#multi-observation-co-adding) for the equations.

---

## Results Excel Workbook

An Excel file is written alongside the CSV:

```
results_<telescope>_<obsid>.xlsx
```

The workbook contains the same data as the CSV in a formatted worksheet, with column headers and appropriate number formatting applied. Multiple observations (if configured) appear as additional sheets.

**Requires**: `openpyxl` Python package (`pip install openpyxl`). If not installed, the Excel file is skipped and a warning is printed; the CSV is always written.

---

## Diagnostic Plots

All plots are saved in both PNG and PDF formats when `save_plots: true` (the default). PNG is suitable for quick inspection; PDF is vector format suitable for publications.

### 1. Regions Plot (`regions_*.png/pdf`)

```
regions_<telescope>_<obsid>.png
regions_<telescope>_<obsid>.pdf
```

Shows the source and background apertures overlaid on the X-ray image. The source aperture is drawn as a solid circle; the background aperture is drawn as a dashed circle (or annulus if an inner radius is set). The source position is marked with a cross.

**Important**: The regions plot is **always generated** when `save_plots=True`, regardless of whether the GUI region selector was used to define the regions. Source and background positions come from the pipeline configuration (YAML file or GUI settings). This makes the regions plot a useful verification tool even in fully automated CLI runs.

### 2. EEF Curve (`eef_*.png/pdf`)

```
eef_<telescope>_<band>_<instrument>.png
eef_<telescope>_<band>_<instrument>.pdf
```

Shows the EEF as a function of aperture radius (arcsec). A vertical dashed line marks the chosen source aperture radius, and a horizontal dashed line marks the corresponding EEF value (which appears in the `eef` column of the CSV).

For NuSTAR, separate EEF plots are produced for FPMA and FPMB, and one for the exposure-weighted combined EEF. For XMM-Newton, one plot per instrument.

The EEF is always derived from calibration files (CALDB 2D PSF images for NuSTAR, CCF PSF for XMM, bundled King-profile file for Swift, CALDB via aprates for Chandra).

### 3. Upper-Limit Curve (`uplim_*.png/pdf`)

```
uplim_<telescope>_<band>.png
uplim_<telescope>_<band>.pdf
```

Shows the count-rate upper limit (total, EEF-corrected) as a function of source aperture radius, evaluated over a range of radii. This plot is useful for choosing the optimal aperture radius that minimises the upper limit.

The chosen aperture radius (from the configuration) is marked with a vertical dashed line, and the corresponding upper limit is marked with a horizontal dashed line.

---

## File Naming Summary

| File type | Naming pattern |
|-----------|---------------|
| CSV results | `results_<tel>_<obsid>.csv` |
| Excel results | `results_<tel>_<obsid>.xlsx` |
| Regions plot | `regions_<tel>_<obsid>.{png,pdf}` |
| EEF plot | `eef_<tel>_<band>_<instr>.{png,pdf}` |
| Upper-limit curve | `uplim_<tel>_<band>.{png,pdf}` |

Where `<tel>` is the telescope short name (`nustar`, `swift`, `xmm`, `chandra`), `<obsid>` is the observation ID from the configuration, `<band>` is the energy band name or `custom`, and `<instr>` is the instrument/module name.

---

## Example Output Directory

After running the NuSTAR pipeline with observation ID `60001110` and `full` band:

```
results/nustar_uplim/
├── results_nustar_60001110.csv
├── results_nustar_60001110.xlsx
├── regions_nustar_60001110.png
├── regions_nustar_60001110.pdf
├── eef_nustar_full_FPMA.png
├── eef_nustar_full_FPMA.pdf
├── eef_nustar_full_FPMB.png
├── eef_nustar_full_FPMB.pdf
├── eef_nustar_full_combined.png
├── eef_nustar_full_combined.pdf
├── uplim_nustar_full.png
└── uplim_nustar_full.pdf
```
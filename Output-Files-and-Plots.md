# Output Files and Plots

All output is written to a `ul_products/` subdirectory created automatically inside the observation directory:

- NuSTAR / Chandra: `<base_path>/<obsid>/ul_products/`
- Swift / XMM: `<data_dir>/<obsid>/ul_products/`

For multi-observation co-adds: NuSTAR always writes to the first obsid's `ul_products/` directory; Swift and Chandra create a new directory with all obsids joined by `+`, e.g. `80802504004+80802504002/ul_products/`; XMM writes directly to `<data_dir>/ul_products/` with no obsid subdirectory.

---

## CSV Results File

```
<tel>_uplim_<obsid>.csv
```

For example: `nustar_uplim_80802504004.csv`, `swift_uplim_03000397004.csv`, `xmm_uplim_0881990901.csv`, `chandra_uplim_26631.csv`.

Each row is one (confidence level × instrument/module) combination. For NuSTAR there are rows for FPMA, FPMB, and the combined FPMA+FPMB result, each repeated once per confidence level. For XMM there is one row per instrument (MOS1, MOS2, PN) per confidence level. For Swift and Chandra there is one row per confidence level.

### Column Definitions

The columns present depend on the telescope. The tables below list all columns in the order they appear in the CSV.

#### NuSTAR

| Column | Units | Description |
|--------|-------|-------------|
| `result_type` | — | `"individual"` for per-observation rows; `"combined"` for the co-added row |
| `obsid` | — | Observation identifier |
| `date_obs` | — | DATE-OBS from event file header (ISO 8601) |
| `module` | — | `"FPMA"`, `"FPMB"`, or `"FPMA+FPMB"` |
| `energy_lo_kev` | keV | Lower energy bound of the band |
| `energy_hi_kev` | keV | Upper energy bound of the band |
| `N_src` | counts | Raw counts in the source aperture |
| `N_bkg_raw` | counts | Raw counts in the background aperture |
| `B_scaled` | counts | Scaled background: α × N_bkg_raw |
| `area_ratio` | — | Exposure-weighted area ratio α |
| `t_eff_s` | s | Effective exposure time in the source aperture |
| `theta_arcmin` | arcmin | Source off-axis angle |
| `eef` | — | Encircled energy fraction at the source aperture radius |
| `psf_file` | — | CALDB PSF file(s) used for EEF computation |
| `eef_extrapolated` | — | `True` if the off-axis angle was outside the CALDB tabulation range |
| `eef_capped` | — | `True` if the EEF was capped at 1.0 |
| `eef_extrap` | — | EEF value before any capping |
| `confidence_level` | — | Confidence level for this row (e.g. 0.9545) |
| `CR_net` | cts/s | Point estimate of net count rate: (N_src − B_scaled) / t_eff |
| `CR_sigma` | cts/s | 1σ uncertainty on CR_net |
| `CR_marg_aperture` | cts/s | Bayesian marginalized upper limit on aperture count rate |
| `CR_marg_total` | cts/s | EEF-corrected total count-rate upper limit (CR_marg_aperture / EEF) |
| `S_gehrels` | — | Gehrels upper count (used internally for the Gehrels method) |
| `CR_gehrels_aperture` | cts/s | Gehrels aperture count-rate upper limit |
| `CR_gehrels_total` | cts/s | EEF-corrected Gehrels total count-rate upper limit |

#### Swift XRT

Same columns as NuSTAR except:
- `module` → `mode` (`"PC"` or `"WT"`)
- `theta_arcmin` → source off-axis angle in arcmin
- `energy_kev` is added: band centre energy in keV (used for PSF interpolation)
- No `eef_extrap` column

#### XMM-Newton EPIC

Same columns as NuSTAR except:
- `module` → `instrument` (`"MOS1"`, `"MOS2"`, `"PN"`, or `"MOS1+MOS2+PN"` for combined)
- `energy_ev` is added: band centre energy in eV (used for CCF PSF interpolation)
- No `eef_extrap` column

#### Chandra ACIS

| Column | Units | Description |
|--------|-------|-------------|
| `result_type` | — | `"individual"` or `"combined"` |
| `obsid` | — | Observation identifier |
| `date_obs` | — | DATE-OBS from event file header |
| `energy_lo_kev` | keV | Lower energy bound |
| `energy_hi_kev` | keV | Upper energy bound |
| `N_src` | counts | Raw counts in source aperture |
| `N_bkg_raw` | counts | Raw counts in background aperture |
| `B_scaled` | counts | Scaled background: α × N_bkg_raw |
| `area_ratio` | — | Exposure-weighted area ratio α |
| `A_src_arcsec2` | arcsec² | Source aperture area |
| `A_bkg_arcsec2` | arcsec² | Background aperture area |
| `t_eff_s` | s | Effective exposure time |
| `E_s_cm2s` | cm² s | Integrated effective area in source aperture (from fluximage) |
| `E_b_cm2s` | cm² s | Integrated effective area in background aperture |
| `eef` | — | Encircled energy fraction (Gaussian model, from psf_fwhm_arcsec) |
| `psf_fwhm_arcsec` | arcsec | PSF FWHM used for EEF computation |
| `confidence_level` | — | Confidence level for this row |
| `CR_net` | cts/s | Point estimate of net count rate |
| `CR_sigma` | cts/s | 1σ uncertainty on CR_net |
| `aprates_ul_aperture` | cts/s | CIAO aprates aperture count-rate upper limit (blank if aprates not run) |
| `aprates_ul_total` | cts/s | EEF-corrected aprates total count-rate upper limit |
| `CR_marg_aperture` | cts/s | Bayesian marginalized aperture count-rate upper limit |
| `CR_marg_total` | cts/s | EEF-corrected marginalized total count-rate upper limit |
| `S_gehrels` | — | Gehrels upper count |
| `CR_gehrels_aperture` | cts/s | Gehrels aperture count-rate upper limit |
| `CR_gehrels_total` | cts/s | EEF-corrected Gehrels total count-rate upper limit |

---

## Excel File

An `.xlsx` file is written alongside the CSV with the same stem:

```
<tel>_uplim_<obsid>.xlsx
```

Contains the same rows and columns as the CSV in a single formatted worksheet.

---

## Diagnostic Plots

Three plot types are produced for NuSTAR, Swift XRT, and XMM-Newton. Chandra produces only the regions plot.

### Radial profile — `radial_{label}_{e_lo}-{e_hi}keV.png`

Log-scale radial surface-density profile of events around the source position. Shows source aperture, background annulus inner and outer radii, and PSF half-FWHM as vertical lines. A flat profile inside the source aperture (matching the background level) confirms a non-detection.

Saved as **PNG only**.

`label` is the instrument name: `FPMA`, `FPMB`, `MOS1`, `MOS2`, `PN`, or `XRT`.

### Exposure-map histogram — `expmap_hist_{label}.png`

Histogram of exposure-map pixel values inside the source aperture, with vertical lines for the median, mean, and PSF-weighted mean. The line for the statistic selected via `exp_stat` is labelled `[PRIMARY]`.

Saved as **PNG only**.

### Region image — `regions_{label}_{e_lo}-{e_hi}keV.png` and `.pdf`

Raw event count map with source aperture and background region overlaid. Axes are labelled in RA/Dec (J2000) when the source position is available. Saved as **both PNG (300 dpi) and PDF (vector)** — the PDF is suitable for direct inclusion in papers.

For Chandra, the filename is `chandra_regions_{obsid}_{e_lo}-{e_hi}keV.png` (**PNG only**, no PDF).

---

## File Naming Summary

| File | Telescopes | Format |
|------|-----------|--------|
| `<tel>_uplim_<obsid>.csv` | All | CSV |
| `<tel>_uplim_<obsid>.xlsx` | All | Excel |
| `radial_{label}_{e_lo}-{e_hi}keV.png` | NuSTAR, Swift, XMM | PNG |
| `expmap_hist_{label}.png` | NuSTAR, Swift, XMM | PNG |
| `regions_{label}_{e_lo}-{e_hi}keV.png` | NuSTAR, Swift, XMM | PNG |
| `regions_{label}_{e_lo}-{e_hi}keV.pdf` | NuSTAR, Swift, XMM | PDF (vector) |
| `chandra_regions_{obsid}_{e_lo}-{e_hi}keV.png` | Chandra | PNG |

Energy values in filenames are formatted to one decimal place, e.g. `regions_FPMA_3.0-79.0keV.png`.

---

## Example: NuSTAR, obsid 80802504004, `full` band

```
80802504004/ul_products/
├── nustar_uplim_80802504004.csv
├── nustar_uplim_80802504004.xlsx
├── radial_FPMA_3.0-79.0keV.png
├── radial_FPMB_3.0-79.0keV.png
├── expmap_hist_FPMA.png
├── expmap_hist_FPMB.png
├── regions_FPMA_3.0-79.0keV.png
├── regions_FPMA_3.0-79.0keV.pdf
├── regions_FPMB_3.0-79.0keV.png
└── regions_FPMB_3.0-79.0keV.pdf
```

## Example: Chandra, obsid 26631

```
26631/ul_products/
├── chandra_uplim_26631.csv
├── chandra_uplim_26631.xlsx
└── chandra_regions_26631_0.3-10.0keV.png
```
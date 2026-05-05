# Output Files and Plots

All output is written to the `ul_products/` subdirectory inside the observation directory. For NuSTAR, Swift, and Chandra this is `base_path/{obsid}/ul_products/`. For XMM it is `data_dir/ul_products/`.

---

## CSV and Excel files

### File naming

| Telescope | Filename pattern |
|-----------|-----------------|
| NuSTAR | `nustar_uplim_{obsid}.csv` / `.xlsx` |
| Swift | `swift_uplim_{obsid}.csv` / `.xlsx` |
| XMM | `xmm_uplim_{obsid}.csv` / `.xlsx` |
| Chandra | `chandra_uplim_{obsid}.csv` / `.xlsx` |

For co-added observations the obsid is the combined label, e.g. `80202052002+80202052004`.

The Excel file is generated with **openpyxl** and preserves obsid strings with leading zeros as text (critical for Swift and Chandra obsids that begin with 0).

### Column definitions (NuSTAR)

| Column | Units | Description |
|--------|-------|-------------|
| `result_type` | — | `'individual'` (per-obs) or `'combined'` (co-added or multi-module) |
| `obsid` | — | Observation ID string |
| `date_obs` | ISO 8601 | DATE-OBS from event file header |
| `module` | — | `'A'`, `'B'`, or `'AB'` (combined) |
| `energy_lo_kev` | keV | Lower bound of energy band |
| `energy_hi_kev` | keV | Upper bound of energy band |
| `N_src` | counts | Raw counts in source aperture |
| `N_bkg_raw` | counts | Raw counts in background region |
| `B_scaled` | counts | Expected background in source aperture = `N_bkg_raw × α` |
| `area_ratio` | — | Exposure-weighted α = Σ E_src / Σ E_bkg |
| `t_eff_s` | seconds | Effective exposure time (from exposure map) |
| `theta_arcmin` | arcmin | Source off-axis angle (from CALDB pointing header) |
| `eef` | — | Encircled energy fraction at `r_src` and `theta` |
| `psf_file` | — | Basename(s) of CALDB PSF/ARF file(s) used |
| `eef_extrapolated` | bool | True if off-axis angle exceeded CALDB limit |
| `eef_capped` | — | EEF at CALDB limit angle (if extrapolated) |
| `eef_extrap` | — | EEF extrapolated beyond CALDB limit |
| `confidence_level` | — | One-sided CL (e.g. 0.9973) |
| `CR_net` | cts/s | Net count rate point estimate = (N_src − B) / t |
| `CR_sigma` | cts/s | 1σ uncertainty on CR_net |
| `CR_marg_aperture` | cts/s | Bayesian marginalized UL on aperture rate |
| `CR_marg_total` | cts/s | Bayesian marginalized UL on total source rate (EEF-corrected) |
| `S_gehrels` | counts | Gehrels (1986) source count upper limit |
| `CR_gehrels_aperture` | cts/s | Gehrels aperture count-rate UL = S_gehrels / t |
| `CR_gehrels_total` | cts/s | Gehrels total count-rate UL = S_gehrels / (t × EEF) |

Swift and XMM CSV columns are the same structure with `mode` (Swift) or `instrument` (XMM) instead of `module`, and EEF-related columns appropriate to each telescope.

---

## Diagnostic plots

Three plot types are generated per instrument/module per observation.

### 1. Radial surface-density profile

**File**: `radial_{label}_{band}keV.png`

A log-scale step histogram of the radial surface density of events (counts per arcsec²) as a function of angular separation from the source position. Shows:

- **Navy step line** — observed event radial profile
- **Orangered vertical line** — source aperture radius
- **Limegreen vertical line** — background inner radius (annulus inner edge)
- **Grey vertical line** — background outer radius
- **Grey hatched region** — background annulus

Purpose: verify that the source region is sized appropriately and that any source is not leaking into the background annulus.

### 2. Exposure map histogram

**File**: `expmap_hist_{label}.png`

A histogram of exposure-map pixel values (seconds) within the source aperture. Shows:

- **Navy bars** — histogram of pixel exposure values
- **Orangered dashed line** — median
- **Limegreen dashed line** — mean
- **Magenta dashed line** — PSF-weighted mean (if computed)

Purpose: check for chip gaps (zero-exposure pixels), vignetting uniformity, and identify which summary statistic is most representative.

### 3. Sky region image

**File**: `regions_{label}_{band}keV.png` and `.pdf`

A 300 dpi sky image (smoothed 2-D event histogram) with aperture overlays:

- **Tomato circle** — source aperture (solid, lw=2.2)
- **Orange circles** — background annulus outer and inner edges (solid/dashed, lw=2.0)
- **Compass rose and scale bar** — orientation and angular scale

The PDF version is suitable for publication figures.

All four telescopes use the same colour scheme: **tomato** for source, **orange** for background.

---

## Primary vs. cross-check results

| Column | Method | Recommended? |
|--------|--------|-------------|
| `CR_marg_aperture` | Bayesian marginalised (Kraft et al. 1991 extended) | ✅ Primary result |
| `CR_marg_total` | Same, EEF-corrected total source rate | ✅ Primary result when EEF available |
| `CR_gehrels_aperture` | Gehrels (1986) approximation | Cross-check only |
| `CR_gehrels_total` | Gehrels + EEF | Cross-check only |
| `CR_net` / `CR_sigma` | Point estimate (not an UL) | Sanity check; may be negative |

---

## Working with multiple confidence levels

Each confidence level generates a separate row in the CSV. Filter by the `confidence_level` column:

```python
import pandas as pd
df = pd.read_csv("ul_products/nustar_uplim_80202052002.csv")
df_3sig = df[df['confidence_level'] == 0.9973]
print(df_3sig[['module', 'CR_marg_total', 'eef']].to_string())
```

---

## Reading the Excel file

In Excel or pandas:

```python
df = pd.read_excel("ul_products/nustar_uplim_80202052002.xlsx",
                   dtype={'obsid': str})   # preserve leading zeros
```

The `.xlsx` file is identical in content to the `.csv` but with obsid columns pre-formatted as text to avoid Excel dropping leading zeros.

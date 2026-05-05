# Swift XRT Pipeline

`xray_uplim` supports Swift XRT in Photon Counting (PC) mode and Windowed Timing (WT) mode. The readout mode is auto-detected from the event filenames present on disk.

---

## Data directory structure

```
data_dir/
└── {obsid}/
    └── xrt/
        ├── event/
        │   └── sw{obsid}xwtw2po_cl.evt    ← cleaned PC-mode event file
        └── expmap/
            └── sw{obsid}xpc_ex.img        ← PC-mode exposure map
```

WT-mode files follow a similar pattern with `xwtw2` replaced by `xwtw0` or `xwtw1` depending on the processing.

Output is written to `data_dir/{obsid}/ul_products/`.

---

## Energy bands

| Band key | Energy range |
|----------|-------------|
| `soft` | 0.3–2.0 keV |
| `hard` | 2.0–10.0 keV |
| `full` | 0.3–10.0 keV |
| Custom | `energy_band=(0.5, 4.0)` |

---

## Pipeline steps

1. **Locate files** — identifies PC or WT mode event file and matching exposure map; prints a warning if no exposure map is found (falls back to ONTIME header keyword)
2. **Load and filter events** — PI/grade filter applied for the chosen energy band
3. **Source pixel position** — RA/Dec projected to event-file pixels and exposure-map pixels separately
4. **[Optional] Interactive region selector**
5. **Source and background counts** — same circular aperture photometry as NuSTAR; background can be annular or off-source circle
6. **Effective exposure** — computed from the XRT exposure map using the exposure-weighted pixel statistics (median / mean / PSF-weighted); if no exposure map exists, the `ONTIME` header keyword is used with a warning
7. **Exposure-weighted area ratio** — `α = Σ E_src / Σ E_bkg` from the XRT exposure map
8. **EEF from bundled PSF file** — reads `psfconst_xrt.fits` (included with the package) to interpolate the EEF at the off-axis angle and band-centre energy
9. **Upper limits** — `marginalized_upper_limit()` and `gehrels_upper_limit()` at each CL
10. **Diagnostic plots and CSV output**

---

## PSF and EEF

Swift XRT's PSF coefficient file `psfconst_xrt.fits` is bundled with `xray_uplim`. It provides polynomial coefficients for the EEF as a function of:
- Off-axis angle (up to 12′; extrapolated beyond with a warning)
- Energy (band-centre keV)
- Aperture radius (arcsec)

**References**: Moretti et al. (2005), SPIE 5898; Gehrels et al. (2004), ApJ 611, 1005.

---

## Python API

```python
from xray_uplim.swift.pipeline import run_uplim

run_uplim(
    data_dir          = "/data/Swift/",
    obsid             = "03000397004",
    ra                = "12:30:49.42",
    dec               = "+12:23:28.0",
    energy_band       = "soft",
    src_radius_arcsec = 20.0,
    bkg_radius_arcsec = 60.0,
    bkg_inner_factor  = 1.5,
    confidence_levels = [0.9973],
    exp_stat          = "median",
    save_plots        = True,
)
```

**Multi-obsid co-adding:**
```python
run_uplim(
    data_dir = "/data/Swift/",
    obsid    = ["03000397001", "03000397004", "03000397005"],
    ...
)
```

---

## CLI / YAML example

```yaml
telescope: swift
data_dir: /data/Swift/
obsid:
  - "03000397001"
  - "03000397004"
ra: "12:30:49.42"
dec: "+12:23:28.0"
energy_band: soft
src_radius_arcsec: 20.0
bkg_radius_arcsec: 60.0
bkg_inner_factor: 1.5
confidence_levels: [0.9973]
exp_stat: median
save_plots: true
use_gui: false
```

---

## No exposure map fallback

If no exposure map is found in the standard location, `xray_uplim` issues a `UserWarning` and substitutes the `ONTIME` keyword from the event file header as the effective exposure. This ignores vignetting and bad columns. It is recommended to generate the proper XRT exposure map using `xrtexpomap` (HEASoft) before running `xray_uplim`:

```bash
xrtexpomap infile=sw{obsid}xwtw2po_cl.evt attfile=sw{obsid}pat.fits
```

---

## Output

All files are written to `data_dir/{obsid}/ul_products/`:

| File | Contents |
|------|---------|
| `swift_uplim_{obsid}.csv` | Per-CL results for the XRT instrument |
| `swift_uplim_{obsid}.xlsx` | Same in Excel format |
| `radial_XRT-{mode}_{band}keV.png` | Radial surface-density profile |
| `expmap_hist_XRT-{mode}.png` | Exposure histogram |
| `regions_XRT-{mode}_{band}keV.png/pdf` | Sky image with apertures |

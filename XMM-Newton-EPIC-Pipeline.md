# XMM-Newton EPIC Pipeline

`xray_uplim` supports all three EPIC cameras: MOS1, MOS2, and pn. Each instrument is processed independently — results are **not** combined across instruments (they have different effective areas, response matrices, and PSF shapes).

---

## Data directory structure

For XMM, `data_dir` is the ODF working directory — the directory where `emproc` and `epproc` were run:

```
data_dir/                   ← ODF working directory (after emproc / epproc)
├── *MIEVLI*.FTZ            ← MOS1 event list
├── *M2EVLI*.FTZ            ← MOS2 event list
├── *PNEVLI*.FTZ            ← pn event list
└── *EXPMAP*.FTZ            ← exposure maps (from eexpmap)
```

Output is written to `data_dir/ul_products/`.

For multi-obsid co-adding, each observation's data directory is a subdirectory of a common parent:
```
parent_dir/
├── obs1/    ← ODF dir for observation 1
├── obs2/    ← ODF dir for observation 2
└── ...
```

---

## Energy bands

| Band key | Energy range |
|----------|-------------|
| `soft` | 0.5–2.0 keV |
| `hard` | 2.0–10.0 keV |
| `full` | 0.5–10.0 keV |
| Custom | `energy_band=(1.0, 3.0)` |

---

## Required SAS data products

Before running `xray_uplim`, produce the calibrated event files and exposure maps with SAS:

```bash
# Reprocess raw ODF data
emproc     # MOS1 + MOS2
epproc     # pn

# Generate exposure maps (for all three instruments in a given energy band)
eexpmap eventset=*MIEVLI*.FTZ imageset=mos1_expmap.fits \
        attitudeset=*ATTTSR*.FTZ withvignetting=yes \
        pimin=500 pimax=2000   # 0.5–2.0 keV = PI 500–2000

eexpmap eventset=*M2EVLI*.FTZ imageset=mos2_expmap.fits ...
eexpmap eventset=*PNEVLI*.FTZ  imageset=pn_expmap.fits   ...
```

The exposure maps must cover the same energy band as the upper-limit calculation.

---

## Pipeline steps

For each selected instrument (MOS1, MOS2, PN):

1. **Locate files** — identifies event files and exposure maps by pattern-matching the standard SAS output filenames
2. **Load and filter events** — PI energy filter + FLAG/PATTERN selection for the chosen instrument
3. **Source pixel positions** — projected to both event-file pixels (very fine: ~0.05″/pix as stored by SAS) and exposure-map pixels (typically ~2″/pix with `ximagebinsize=40`)
4. **[Optional] Interactive region selector**
5. **Source and background counts** — circular aperture photometry on the event file sky-pixel columns
6. **Effective exposure** — from eexpmap output; median / mean / PSF-weighted statistic
7. **Exposure-weighted area ratio** — `α = Σ E_src / Σ E_bkg` from the eexpmap exposure map
8. **EEF from CCF PSF files** — reads `XRT1_XPSF_*.CCF` (MOS1), `XRT2_XPSF_*.CCF` (MOS2), or `XRT3_XPSF_*.CCF` (pn) for the EEF at the source off-axis angle and aperture radius
9. **Upper limits** — `marginalized_upper_limit()` and `gehrels_upper_limit()` at each CL
10. **Diagnostic plots and CSV output**

---

## XMM PSF and EEF

The XMM-Newton EPIC PSF is described in the CCF calibration files as a sum of **beta-model** (Lorentzian-like) components:

```
PSF(r) = Σ_k  A_k  [1 + (r / r_k)²]^{−β_k}
```

The CCF files provide tabulated parameters as a function of off-axis angle and energy. `xray_uplim` reads the appropriate CCF file for each instrument and integrates the PSF model to obtain EEF(r_src, θ, E).

EEF values are capped at off-axis angles greater than 15′ (the CCF calibration limit) with a warning.

**References**: Jansen et al. (2001), A&A 365, L1; XMM-Newton Calibration Status Document CAL-TN-0018; Read et al. (2011), A&A 534, A34.

---

## Python API

```python
from xray_uplim.xmm.pipeline import run_uplim

run_uplim(
    data_dir          = "/data/XMM/0827310601/",
    obsid             = "0827310601",
    ra                = "15:22:33.0",
    dec               = "-24:00:12.0",
    instruments       = ["MOS1", "MOS2", "PN"],
    energy_band       = "soft",
    src_radius_arcsec = 20.0,
    bkg_radius_arcsec = 60.0,
    bkg_inner_factor  = 1.5,
    confidence_levels = [0.9973],
    psf_dir           = "",               # uses $SAS_CCFPATH if empty
    exp_stat          = "median",
    save_plots        = True,
)
```

---

## CLI / YAML example

```yaml
telescope: xmm
data_dir: /data/XMM/0827310601/
obsid: "0827310601"
ra: "15:22:33.0"
dec: "-24:00:12.0"
instruments: [MOS1, MOS2, PN]
energy_band: soft
src_radius_arcsec: 20.0
bkg_radius_arcsec: 60.0
bkg_inner_factor: 1.5
confidence_levels: [0.9973]
psf_dir: ""             # uses $SAS_CCFPATH if empty
exp_stat: median
save_plots: true
```

---

## Output

All files are written to `data_dir/ul_products/`:

| File | Contents |
|------|---------|
| `xmm_uplim_{obsid}.csv` | Per-CL results for each instrument |
| `xmm_uplim_{obsid}.xlsx` | Same in Excel format |
| `radial_{inst}_{band}keV.png` | Radial surface-density profile |
| `expmap_hist_{inst}.png` | Exposure histogram |
| `regions_{inst}_{band}keV.png/pdf` | Sky image with apertures |

Results for MOS1, MOS2, and pn appear as separate rows in the CSV (instrument column: `MOS1`, `MOS2`, `PN`).

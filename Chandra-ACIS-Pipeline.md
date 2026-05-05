# Chandra ACIS Pipeline

The Chandra pipeline in `xray_uplim` differs from the other three telescopes: instead of computing the upper limit internally, it delegates the Bayesian calculation to CIAO's `aprates` tool, which has access to the full Chandra CALDB PSF maps and performs a complete photon-flux Bayesian estimation.

**Platform note**: CIAO is only available on macOS and Linux. The Chandra pipeline is not supported on Windows.

---

## Data directory structure

```
base_path/
└── {obsid}/
    ├── primary/
    │   └── acisf{obsid}N???_evt2.fits.gz    ← Level-2 event file (from archive)
    └── repro/                                ← created by chandra_repro
        └── acisf{obsid}_repro_evt2.fits
```

Output is written to `base_path/{obsid}/ul_products/`.

---

## Required CIAO pre-processing

Before running `xray_uplim`, reprocess the Level-2 event file with `chandra_repro`:

```bash
conda activate ciao
cd base_path/{obsid}/

chandra_repro indir=. outdir=repro/
```

This creates `repro/acisf{obsid}_repro_evt2.fits` and associated products.

---

## Energy bands

| Band key | Energy range |
|----------|-------------|
| `soft` | 0.5–2.0 keV |
| `hard` | 2.0–7.0 keV |
| `full` | 0.5–7.0 keV |
| Custom | `energy_band=(1.0, 4.0)` |

---

## Pipeline steps

1. **chandra_repro** (called if `repro/` directory does not exist or is empty): reprocesses the Level-2 event file
2. **fluximage**: generates a counts image and exposure map for the chosen energy band; uses `psfecf=0.9` (90% PSF encircled fraction for source detection)
3. **Source region** — a circular region of radius `src_radius_arcsec` centred on the source RA/Dec
4. **Background region** — annular (default) or manually placed circular region
5. **aprates** — CIAO's Bayesian photon rate/flux estimator:
   - Reads the source and background region files
   - Reads the repro event file and exposure map
   - Uses CALDB PSF maps for EEF at the source position
   - Returns posterior distributions for source counts, rate, and flux
   - `xray_uplim` extracts the upper limit at the requested confidence level from the `aprates` output
6. **Diagnostic plots and CSV output**

---

## aprates — the statistical engine

`aprates` (Primini & Kashyap 2014, ApJ 796, 24) implements a full Bayesian photon flux estimator for Chandra. It:
- Uses the 2-D Chandra PSF from the CALDB (not a simple analytical model)
- Integrates the PSF over the source aperture to compute the exact EEF at the source position
- Computes the posterior distribution on the source photon flux `F` (photons/cm²/s) marginalising over the background rate
- Returns the posterior credible intervals at user-specified confidence levels

The underlying statistical model is the same Bayesian Poisson framework as `marginalized_upper_limit()` (Kraft et al. 1991) but with:
1. PSF fraction from the CALDB instead of an analytical model (more accurate for off-axis sources)
2. 2-D exposure map integration (accounts for chip gaps and bad pixels more precisely)
3. Output in photon flux units, with the telescope effective area already folded in

**Reference**: Primini & Kashyap (2014), ApJ 796, 24.

---

## Python API

```python
from xray_uplim.chandra.pipeline import run_uplim

run_uplim(
    base_path         = "/data/Chandra/",
    obsid             = "1234",
    ra                = "12:30:49.42",
    dec               = "+12:23:28.0",
    energy_band       = "soft",
    src_radius_arcsec = 2.5,              # Chandra has excellent angular resolution
    bkg_radius_arcsec = 15.0,
    bkg_inner_factor  = 2.0,
    confidence_levels = [0.9973],
    ciao_prefix       = "",               # uses $ASCDS_INSTALL if empty
    save_plots        = True,
)
```

---

## CLI / YAML example

```yaml
telescope: chandra
base_path: /data/Chandra/
obsid: "1234"
ra: "12:30:49.42"
dec: "+12:23:28.0"
energy_band: soft
src_radius_arcsec: 2.5
bkg_radius_arcsec: 15.0
bkg_inner_factor: 2.0
confidence_levels: [0.9973]
ciao_prefix: ""       # uses $ASCDS_INSTALL if empty
save_plots: true
```

---

## Aperture size guidance

Chandra's angular resolution varies dramatically with off-axis angle:
- On-axis: ~0.5″ FWHM — aperture radii of 1″–3″ are typical
- 5′ off-axis: ~5″ FWHM — increase aperture to 5″–10″
- 10′ off-axis: >10″ FWHM — aperture may need to be 15″–20″

`aprates` reads the CALDB PSF at the exact source position, so it correctly computes the EEF for whatever aperture radius you provide.

---

## Output

All files are written to `base_path/{obsid}/ul_products/`:

| File | Contents |
|------|---------|
| `chandra_uplim_{obsid}.csv` | Per-CL results from aprates |
| `chandra_uplim_{obsid}.xlsx` | Same in Excel format |
| `radial_ACIS_{band}keV.png` | Radial surface-density profile |
| `regions_ACIS_{band}keV.png/pdf` | Sky image with apertures (tomato/orange) |

---

## References

- Primini & Kashyap (2014), ApJ 796, 24 — aprates statistical framework
- Weisskopf et al. (2002), PASP 114, 1 — Chandra mission
- Fruscione et al. (2006), SPIE 6270 — CIAO software

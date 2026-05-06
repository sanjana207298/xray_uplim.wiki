# Swift XRT Pipeline

This page documents how **xray_uplim** processes Swift XRT observations. Swift XRT is the simplest telescope to use with xray_uplim because the PSF calibration file is bundled with the package and no HEASoft installation is needed.

**Requirements**: None beyond the xray_uplim package itself. Swift XRT event files and exposure maps can be downloaded from the UK Swift Science Data Centre (UKSSDC).

---

## Overview

Swift XRT (X-Ray Telescope) covers 0.3–10 keV. The PSF profile parameters are stored in the bundled calibration file `psfconst_xrt.fits`,  characterised by Moretti et al. (2005).

**References**: Gehrels et al. 2004, ApJ 611, 1005 (Swift instrument); Moretti et al. 2005, SPIE 5898 (XRT PSF calibration).

---

## PSF Model: King + Gaussian Profile

The Swift XRT PSF is modelled as a mixture of a Gaussian and a King profile:

$$\text{PSF}(r) = P_0 \cdot \mathcal{G}(r;\,P_1) + (1 - P_0) \cdot \left[1 + \left(\frac{r}{P_2}\right)^2\right]^{-P_3}$$

where $P_0$ is the Gaussian fraction, $P_1$ is the Gaussian sigma, $P_2$ is the King core radius $r_c$, and $P_3$ is the King slope $\eta$. Each parameter is evaluated at the band mid-energy $E$ (keV) and source off-axis angle $\theta$ (arcmin) via a bilinear function:

$$P_i = C_0 + C_1\,(10\theta) + C_2\,(10E) + C_3\,(10\theta)(10E)$$

The 16 coefficients are stored in the bundled file `psfconst_xrt.fits`, mirroring the implementation in XIMAGE's `swift_psf.c`. In all current calibrations $P_0 = 0$, so the Gaussian term vanishes and the profile reduces to a pure King profile.

**References**: King 1962, AJ 67, 471; Moretti et al. 2005, SPIE 5898.

### EEF from the King + Gaussian Profile

The EEF at aperture radius $r_\text{src}$ is computed analytically from the full King + Gaussian model. In the current calibration ($P_0 = 0$) this reduces to:

$$\text{EEF}(r) = 1 - \left[1 + \left(\frac{r}{r_c}\right)^2\right]^{1-\eta}$$

This is the closed-form result of integrating the King profile from $0$ to $r$ and normalising by the integral to infinity (finite for $\eta > 1$, satisfied by all XRT calibration values).

---

## Energy Bands

Swift XRT covers 0.3–10 keV. Common bands used in xray_uplim:

| Band name | Energy range (keV) | Notes |
|-----------|-------------------|-------|
| `soft` | 0.3–2.0 | Soft X-ray band |
| `hard` | 2.0–10.0 | Hard X-ray band |
| `full` | 0.3–10.0 | Full XRT band |
| Custom | $(E_\text{lo}, E_\text{hi})$ | Any sub-range |

---

## Obtaining Swift XRT Data

Pre-processed Swift XRT data products are available from the UK Swift Science Data Centre (UKSSDC):

For a given observation or target, the UKSSDC pipeline provides (besides other files):

- **Event file**: `sw<obsid>xpcw3po_cl.evt` (cleaned, PC mode)
- **Exposure map**: `sw<obsid>xpcw3po_ex.img`

These files can be used directly with xray_uplim without any additional processing.

---

## Pipeline Steps

1. **Read event file**: Load the PC-mode event file
2. **Extract counts**: Sum events inside source and background apertures within the selected PI energy range
3. **Compute area ratio**: Sum exposure-map pixels inside each aperture (exposure-weighted $\alpha$)
4. **Load PSF parameters**: Read PSF-profile constants from the bundled `psfconst_xrt.fits`
5. **Compute EEF**: Analytically integrate the King profile to the source aperture radius
6. **Compute upper limit**: Apply Bayesian marginalized method (or selected method)
7. **Correct for EEF**: Divide aperture upper limit by EEF to get total count-rate upper limit
8. **Write outputs**: CSV, Excel, diagnostic plots

---

## Output Files

| File | Description |
|------|-------------|
| `swift_uplim_{obsid}.csv` | Upper-limit results |
| `swift_uplim_{obsid}.xlsx` | Same data in Excel format |
| `radial_{label}_{e_lo}-{e_hi}keV.png` | Log-scale radial surface-density profile |
| `expmap_hist_{label}.png` | Exposure-map pixel distribution in source aperture |
| `regions_{label}_{e_lo}-{e_hi}keV.png` | Sky image with source and background apertures (300 dpi) |
| `regions_{label}_{e_lo}-{e_hi}keV.pdf` | Vector version of sky image |

The regions plot is always generated when `save_plots=True`.

---

## Configuration Parameters

Key Swift XRT-specific parameters (see [Configuration Reference](Configuration-Reference) for the full list):

| Parameter | Description | Default |
|-----------|-------------|---------|
| `energy_band` | Band name or `(e_lo, e_hi)` tuple | `"full"` |
| `confidence_level` | Statistical confidence level | `0.95` |
| `src_radius_arcsec` | Source aperture radius (arcsec) | — |
| `bkg_radius_arcsec` | Background aperture radius (arcsec) | — |

---

## Notes

The bundled `psfconst_xrt.fits` provides on-axis PSF parameters. For significantly off-axis sources, the PSF broadens. For most upper-limit purposes the on-axis approximation is adequate, but users with sources more than ~5 arcmin off-axis should note this limitation.

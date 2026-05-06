# Swift XRT Pipeline

This page documents how **xray_uplim** processes Swift XRT observations. Swift XRT is the simplest telescope to use with xray_uplim because the PSF calibration file is bundled with the package and no HEASoft installation is needed.

**Requirements**: None beyond the xray_uplim package itself. Swift XRT event files and exposure maps can be downloaded from the UK Swift Science Data Centre (UKSSDC).

---

## Overview

Swift XRT (X-Ray Telescope) covers 0.3–10 keV in Photon Counting (PC) mode. xray_uplim supports PC mode only. The PSF is described by a King profile whose parameters are stored in the bundled calibration file `psfconst_xrt.fits`, equivalent to the HEASoft file `swxpsf20010101v004.fits` characterised by Moretti et al. (2005).

**References**: Gehrels et al. 2004, ApJ 611, 1005 (Swift instrument); Moretti et al. 2005, SPIE 5898 (XRT PSF calibration).

---

## Bundled PSF Calibration File

xray_uplim ships with `psfconst_xrt.fits` (identical to the HEASoft `swxpsf20010101v004.fits`). This file contains the King-profile parameters for the Swift XRT PSF as a function of photon energy:

- **Core radius** $r_c$ (arcsec)
- **Power-law slope** $\alpha$
- **Normalization** $A$

These parameters are tabulated at multiple energies and interpolated to the effective energy of the selected band during the pipeline run. No CALDB or HEASoft installation is required.

---

## PSF Model: King Profile

The Swift XRT on-axis PSF is described by a King profile:

$$\text{PSF}(r) = A\left[1 + \left(\frac{r}{r_c}\right)^2\right]^{-\alpha}$$

where $r$ is the angular distance from the source centroid, $r_c$ is the core radius, and $\alpha$ is the power-law slope. The full model in `psfconst_xrt.fits` also includes a Gaussian component, but on-axis the Gaussian amplitude is negligible and the profile reduces to a pure King profile to good approximation. This is confirmed by the code, which uses the King-profile term for EEF computation.

**Reference**: King 1962, AJ 67, 471; Moretti et al. 2005, SPIE 5898.

### EEF from the King Profile

The EEF at aperture radius $r_\text{src}$ is obtained by integrating the King profile:

$$\text{EEF}(r_\text{src}) = \frac{\displaystyle\int_0^{r_\text{src}} \text{PSF}(r')\, 2\pi r'\, dr'}{\displaystyle\int_0^{\infty} \text{PSF}(r')\, 2\pi r'\, dr'}$$

This integral has an analytic form for the King profile and is evaluated exactly. The denominator (integral to infinity) is finite for $\alpha > 1$, which is satisfied by the XRT calibration values.

---

## Energy Bands

Swift XRT covers 0.3–10 keV. Common bands used in xray_uplim:

| Band name | Energy range (keV) | Notes |
|-----------|-------------------|-------|
| `soft` | 0.3–2.0 | Soft X-ray band |
| `hard` | 2.0–10.0 | Hard X-ray band |
| `full` | 0.3–10.0 | Full XRT band |
| Custom | $(E_\text{lo}, E_\text{hi})$ | Any sub-range |

The PSF parameters are interpolated to the effective band energy (typically the arithmetic or flux-weighted mean of $E_\text{lo}$ and $E_\text{hi}$).

---

## Obtaining Swift XRT Data

Pre-processed Swift XRT data products are available from the UK Swift Science Data Centre (UKSSDC):

```
https://www.swift.ac.uk/swift_live/         # live data
https://www.swift.ac.uk/user_objects/       # user-requested processing
```

For a given observation or target, the UKSSDC pipeline provides:

- **Event file**: `sw<obsid>xpcw3po_cl.evt` (cleaned, PC mode)
- **Exposure map**: `sw<obsid>xpcw3po_ex.img`
- **Background map**: (optionally available)

These files can be used directly with xray_uplim without any additional processing.

---

## Pipeline Steps

1. **Read event file**: Load the PC-mode event file
2. **Extract counts**: Sum events inside source and background apertures within the selected PI energy range
3. **Compute area ratio**: Sum exposure-map pixels inside each aperture (exposure-weighted $\alpha$)
4. **Load PSF parameters**: Read King-profile constants from the bundled `psfconst_xrt.fits`; interpolate to band energy
5. **Compute EEF**: Analytically integrate the King profile to the source aperture radius
6. **Compute upper limit**: Apply Bayesian marginalized method (or selected method)
7. **Correct for EEF**: Divide aperture upper limit by EEF to get total count-rate upper limit
8. **Write outputs**: CSV, Excel, diagnostic plots

---

## Output Files

| File | Description |
|------|-------------|
| `results_swift_<obsid>.csv` | Upper-limit results (see [Output Files and Plots](Output-Files-and-Plots)) |
| `results_swift_<obsid>.xlsx` | Same data in Excel format |
| `eef_swift_<band>.png/pdf` | EEF curve (King profile integral) |
| `regions_swift_<obsid>.png/pdf` | Source and background regions on the XRT image |
| `uplim_swift_<band>.png/pdf` | Count-rate upper-limit curve vs. aperture radius |

The regions plot is always generated when `save_plots=True`.

---

## Configuration Parameters

Key Swift XRT-specific parameters (see [Configuration Reference](Configuration-Reference) for the full list):

| Parameter | Description | Default |
|-----------|-------------|---------|
| `energy_band` | Band name or `(e_lo, e_hi)` tuple | `"full"` |
| `confidence_level` | Statistical confidence level | `0.95` |
| `stat_method` | `"marginalized"`, `"kraft"`, or `"gehrels"` | `"marginalized"` |
| `src_radius_arcsec` | Source aperture radius (arcsec) | — |
| `bkg_radius_arcsec` | Background aperture radius (arcsec) | — |
| `mode` | Must be `"PC"` | `"PC"` |

---

## Notes

- **Pile-up**: Swift XRT PC mode can suffer pile-up for bright sources. For non-detections (upper limits), pile-up is not a concern because the source is undetected, but if the background region is near a bright source, the user should check the background extraction carefully.
- **Vignetting**: The exposure map provided by UKSSDC already accounts for vignetting and bad columns. Using this exposure map for the area ratio $\alpha$ is the recommended approach.
- **Off-axis PSF variation**: The bundled `psfconst_xrt.fits` provides on-axis PSF parameters. For significantly off-axis sources, the PSF broadens. For most upper-limit purposes the on-axis approximation is adequate, but users with sources more than ~5 arcmin off-axis should note this limitation.

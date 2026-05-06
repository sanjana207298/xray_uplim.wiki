# Statistical Methods

This page documents all statistical methods implemented in **xray_uplim**, including the complete mathematical formulation with equations, the calibration inputs that feed those equations, and the relevant literature references.

---

## Overview

xray_uplim computes upper limits on the X-ray count rate from a source position that produces no significant detection. The workflow is:

1. **Extract counts** from source and background apertures (from calibrated event files)
2. **Compute the area ratio** between source and background apertures (using the exposure map)
3. **Apply a statistical upper-limit method** to obtain $S_\text{ul}$, the upper limit on the net count rate in the aperture
4. **Correct for the EEF** (encircled energy fraction) to convert the aperture count rate to a total (full-PSF) count rate upper limit

The key distinction is that the _statistical integration_ in steps 3–4 is analytical (numerical quadrature), but the EEF values used as input in step 4 are derived from calibration files — NuSTAR CALDB 2D PSF images, XMM SAS CCF PSF files, or the bundled Swift `psfconst_xrt.fits`. They are not approximated by simple analytic formulae.

---

## Counts and Count Rate

### Net Count Rate Estimate

Given $N_\text{src}$ counts in the source aperture, $N_\text{bkg}$ counts in the background aperture, and an exposure-weighted area ratio $\alpha$, the estimated net source count rate is:

$$\hat{S} = \frac{N_\text{src} - \alpha\, N_\text{bkg}}{t_\text{eff}}$$

where $t_\text{eff}$ is the effective exposure time in the source aperture. When $\hat{S} \leq 0$ (i.e., the source aperture counts are below what is expected from the background), a standard detection upper limit is still meaningful and xray_uplim proceeds normally.

---

## Area Ratio

### Geometric Area Ratio

For circular apertures, the geometric area ratio between source aperture of radius $r_\text{src}$ and background aperture of radius $r_\text{bkg}$ is:

$$\alpha_\text{geom} = \frac{\pi r_\text{src}^2}{\pi r_\text{bkg}^2} = \frac{r_\text{src}^2}{r_\text{bkg}^2}$$

This ratio is the default when no exposure map is provided.

### Exposure-Weighted Area Ratio

When an exposure map is available, xray_uplim computes a more accurate area ratio that accounts for spatial variations in exposure time, telescope vignetting, and chip gaps:

$$\alpha = \frac{\displaystyle\sum_{(i,j)\,\in\,\text{src}} E_{ij}}{\displaystyle\sum_{(i,j)\,\in\,\text{bkg}} E_{ij}}$$

where $E_{ij}$ is the exposure-map value (in seconds) at pixel $(i,j)$, and the sums run over all pixels inside the source and background apertures respectively.

This is the preferred method and is used whenever an exposure map is provided to the pipeline.

---

## Statistical Upper-Limit Methods

### Primary Method: Bayesian Marginalized Upper Limit (Park et al. 2006)

The primary upper-limit method marginalizes over the uncertain background. Given $N_\text{src}$ counts in the source region, $N_\text{bkg}$ counts in the background region, and area ratio $\alpha$, the Bayesian marginalised posterior satisfies:

$$P(S \leq S_\text{ul} \mid N_\text{src},\, N_\text{bkg},\, \alpha) = \text{CL}$$

The posterior is computed as a weighted sum over the unknown number of background counts $j$ contributing to the source aperture:

$$P(S \leq S_\text{ul}) = \sum_{j=0}^{N_\text{bkg}} \bar{w}_j \; I\!\left(N_\text{src}+j+1,\; S_\text{ul}\, t_\text{eff}\right)$$

where $I(a, x) = P(a, x)$ is the regularised incomplete Gamma function (lower), and the unnormalized weights are:

$$w_j = \binom{N_\text{bkg}}{j} \alpha^j \, \frac{\Gamma(N_\text{src}+j+1)}{(1+\alpha)^{N_\text{src}+j+1}}$$

The normalized weights are $\bar{w}_j = w_j / \sum_j w_j$.

$S_\text{ul}$ is found by numerically solving the equation above for the specified confidence level CL (default: 0.95). The method reduces to the Kraft et al. 1991 result in the limit of exactly known background.

**References**: Kraft, Burrows & Nousek 1991, ApJ 374, 344; Park et al. 2006, ApJ 652, 610; Wachter, Leach & Kellogg 1979, ApJ 230, 274; Primini & Kashyap 2014, ApJ 796, 24.

### Kraft, Burrows & Nousek (1991) Fixed-Background Upper Limit

When the background is assumed to be exactly known (i.e., $\alpha N_\text{bkg}$ is treated as a precise scalar $B$), the Poisson upper limit satisfies:

$$1 - \frac{\Gamma(N_\text{src}+1,\; S_\text{ul}\, t_\text{eff} + B)}{\Gamma(N_\text{src}+1,\; B)} = \text{CL}$$

where $\Gamma(a, x)$ is the upper incomplete Gamma function.

This method is available in xray_uplim as an alternative to the marginalized method and is also used internally by the Chandra `aprates` tool.

**Reference**: Kraft, Burrows & Nousek 1991, ApJ 374, 344.

### Gehrels (1986) Gaussian Approximation

For large count numbers where the Poisson distribution approaches a Gaussian, the upper limit can be approximated:

$$S_\text{ul} \approx \frac{N_\text{src} + 1 + \sqrt{N_\text{src} + 0.75}\cdot z_\text{CL} - B_\text{scaled}}{t_\text{eff}}$$

where $B_\text{scaled} = \alpha N_\text{bkg}$ is the scaled background estimate and $z_\text{CL}$ is the one-sided Gaussian $z$-score for confidence level CL (e.g., $z_{0.95} = 1.645$, $z_{0.99} = 2.326$).

This approximation can be computed without numerical root-finding and is useful as a fast check, but is not recommended for low count numbers ($N_\text{src} \lesssim 10$) where Poisson statistics are significantly non-Gaussian.

**Reference**: Gehrels 1986, ApJ 303, 336.

---

## Encircled Energy Fraction (EEF)

### Definition

The EEF at aperture radius $r$ is the fraction of the total PSF flux enclosed within that radius:

$$\text{EEF}(r) = \frac{\displaystyle\sum_{(i,j):\, d_{ij} \leq r} \text{PSF}_{ij}}{\displaystyle\sum_{i,j} \text{PSF}_{ij}}$$

where $d_{ij}$ is the distance of pixel $(i,j)$ from the PSF centroid and $\text{PSF}_{ij}$ is the PSF image value at that pixel. This is a direct numerical integration over the full 2D PSF image.

### EEF and Calibration

The EEF is always derived from calibration files, not from an analytic approximation:

- **NuSTAR**: 2D PSF FITS images from CALDB (files `nuXX2dpsfen1` through `nuXX2dpsfen6`), one per energy sub-band, tabulated at multiple off-axis angles. The EEF is computed by direct numerical integration of the image pixels.
- **XMM-Newton**: PSF calibration stored in the SAS Current Calibration Files (CCF). SAS provides the PSF model as a function of off-axis angle and energy.
- **Swift XRT**: King-profile PSF parameters from the bundled file `psfconst_xrt.fits` (= `swxpsf20010101v004.fits` from Moretti et al. 2005). The King profile is integrated analytically to give the EEF.
- **Chandra**: CALDB PSF used internally by the `aprates` tool. When the marginalized fallback is used, the EEF is pre-computed using CIAO tools.

Even though the statistical integral (finding $S_\text{ul}$ from counts) is purely analytical/numerical, the EEF value fed into the final step is a product of the calibration pipeline for each telescope.

### Conversion from Aperture to Total Count Rate

The aperture count-rate upper limit $S_\text{ul}$ applies only to the fraction of source counts falling inside the source aperture. The total (full-PSF) count-rate upper limit is:

$$\text{CR}_\text{tot} = \frac{S_\text{ul}}{t_\text{eff} \cdot \text{EEF}(r_\text{src})}$$

A smaller EEF (larger aperture fraction missing) raises the total count-rate upper limit accordingly.

---

## Spectral Weighting for Multi-Band PSF Combination

When an energy band spans multiple CALDB PSF sub-band files (as for NuSTAR `full` band and for custom bands), the individual PSF images are combined with spectral weights before computing the EEF.

The weight for sub-band $i$ (covering energy range $[E_{i,\text{lo}},\, E_{i,\text{hi}}]$) is proportional to the integral of the source spectral model over that sub-band. For a power-law spectrum $F(E) \propto E^{-\Gamma}$:

$$w_i \propto \int_{E_{i,\text{lo}}}^{E_{i,\text{hi}}} E^{-\Gamma}\,dE = \frac{E_{i,\text{lo}}^{1-\Gamma} - E_{i,\text{hi}}^{1-\Gamma}}{\Gamma - 1} \qquad (\Gamma \neq 1)$$

For the default $\Gamma = 2$ (a common assumption for non-thermal X-ray sources), this simplifies to:

$$w_i = \frac{1}{E_{i,\text{lo}}} - \frac{1}{E_{i,\text{hi}}}$$

The combined PSF image is then:

$$\text{PSF}_\text{combined} = \sum_i \bar{w}_i \cdot \text{PSF}_i$$

where $\bar{w}_i = w_i / \sum_i w_i$ are the normalized weights. The EEF is computed from this combined image.

The spectral index $\Gamma$ is user-configurable via the `psf_gamma` parameter in the configuration file or GUI. This weighting is applied whenever multiple calibration files are combined, which affects the NuSTAR pipeline for the `full` band and any custom bands that span multiple sub-band files.

**Reference**: Harrison et al. 2013, ApJ 770, 103.

---

## Multi-Observation Co-Adding

When multiple observations of the same source are available, their counts and exposures can be combined analytically before computing the upper limit. This is exact under the assumption that the source flux is constant across observations.

The combined quantities are:

$$N_\text{tot} = \sum_k N_{\text{src},k}$$

$$B_\text{tot} = \sum_k B_{\text{scaled},k} = \sum_k \alpha_k N_{\text{bkg},k}$$

$$t_\text{tot} = \sum_k t_{\text{eff},k}$$

When observations (or detectors) have different area ratios $\alpha_k$, an effective area ratio is computed that is exactly consistent with $B_\text{tot}$:

$$\alpha_\text{eff} = \frac{B_\text{tot}}{\displaystyle\sum_k N_{\text{bkg},k}} = \frac{\displaystyle\sum_k \alpha_k N_{\text{bkg},k}}{\displaystyle\sum_k N_{\text{bkg},k}}$$

This ensures $\alpha_\text{eff} \times \sum_k N_{\text{bkg},k} = B_\text{tot}$ exactly, so the background prediction inside the Bayesian integral is self-consistent. (For NuSTAR, this arises when combining FPMA and FPMB, which can have slightly different vignetting-corrected area ratios.)

The combined EEF is the exposure-time-weighted mean:

$$\text{EEF}_\text{eff} = \frac{\displaystyle\sum_k t_k \cdot \text{EEF}_k}{\displaystyle\sum_k t_k}$$

These combined values are then fed into the Bayesian marginalized method (or whichever statistical method is selected) in place of single-observation quantities.

The `xray_uplim` output CSV provides all per-observation columns ($N_\text{src}$, $N_\text{bkg\_raw}$, $B_\text{scaled}$, $\alpha$, $t_\text{eff}$, $\text{EEF}$, CL) so that users can also perform the co-adding manually.

---

## NuSTAR PSF Off-Axis Interpolation

The NuSTAR CALDB provides 2D PSF images at a discrete set of off-axis angles $\theta$. For a source at off-axis angle $\theta$ that falls between two tabulated values $\theta_\text{lo}$ and $\theta_\text{hi}$, the PSF image is obtained by bilinear (linear) interpolation:

$$\text{PSF}(\theta) = \text{PSF}_\text{lo} + \frac{\theta - \theta_\text{lo}}{\theta_\text{hi} - \theta_\text{lo}} \left(\text{PSF}_\text{hi} - \text{PSF}_\text{lo}\right)$$

The interpolation is applied pixel-by-pixel to the 2D image array. The interpolated image is then used for numerical EEF integration as described above.

---

## Swift XRT King Profile

The Swift XRT PSF is described by a King profile:

$$\text{PSF}(r) = A\left[1 + \left(\frac{r}{r_c}\right)^2\right]^{-\alpha}$$

where $r_c$ is the core radius and $\alpha$ is the power-law slope. These parameters are energy-dependent and are stored in the bundled file `psfconst_xrt.fits`. On-axis, the Gaussian component of the full PSF model is negligible, so the profile reduces to a pure King profile to good approximation.

The EEF is computed by analytically integrating this profile from $r = 0$ to $r = r_\text{src}$, then normalizing by the integral to infinity.

**References**: King 1962, AJ 67, 471; Moretti et al. 2005, SPIE 5898; Gehrels et al. 2004, ApJ 611, 1005.

---

## Chandra: aprates

For Chandra, xray_uplim calls the CIAO tool `aprates` (Primini & Kashyap 2014, ApJ 796, 24) as its primary method. `aprates` implements a Bayesian posterior that marginalizes over background and also accounts for PSF calibration internally using the Chandra CALDB. The tool returns the upper limit directly.

When `aprates` is not available (CIAO not installed or initialised), xray_uplim falls back to the Bayesian marginalized method described above, using a pre-computed EEF from CIAO tools.

**References**: Primini & Kashyap 2014, ApJ 796, 24; Weisskopf et al. 2002, PASP 114, 1.

---

## Summary of References

| Method / Quantity | Reference |
|-------------------|-----------|
| Bayesian marginalized UL | Park et al. 2006, ApJ 652, 610 |
| Kraft fixed-background Poisson UL | Kraft, Burrows & Nousek 1991, ApJ 374, 344 |
| Gehrels Gaussian approximation | Gehrels 1986, ApJ 303, 336 |
| Bayesian foundations | Wachter, Leach & Kellogg 1979, ApJ 230, 274 |
| Chandra `aprates` | Primini & Kashyap 2014, ApJ 796, 24 |
| NuSTAR instrument / CALDB | Harrison et al. 2013, ApJ 770, 103 |
| Swift XRT instrument | Gehrels et al. 2004, ApJ 611, 1005 |
| Swift XRT PSF calibration | Moretti et al. 2005, SPIE 5898 |
| King profile | King 1962, AJ 67, 471 |
| XMM-Newton instrument | Jansen et al. 2001, A&A 365, L1 |
| Chandra instrument | Weisskopf et al. 2002, PASP 114, 1 |
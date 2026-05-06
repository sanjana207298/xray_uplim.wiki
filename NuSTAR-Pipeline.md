# NuSTAR Pipeline

This page documents how **xray_uplim** processes NuSTAR observations to produce a count-rate upper limit. It covers the energy bands, how the 2D PSF is read from CALDB and integrated, how FPMA and FPMB are combined, and the output files.

**Requirements**: HEASoft installed and CALDB with current NuSTAR calibration files. See [External Software Setup](External-Software-Setup).

---

## Energy Bands

NuSTAR covers 3–79 keV. The CALDB distributes PSF calibration in six energy sub-band files. xray_uplim defines seven named bands, each mapping to one or more CALDB sub-band files:

| Band name | Energy range (keV) | CALDB file(s) used | Notes |
|-----------|-------------------|-------------------|-------|
| `extra-soft` | 3.0–4.5 | `nuXX2dpsfen1` | — |
| `soft` | 4.5–6.0 | `nuXX2dpsfen2` | — |
| `iron` | 6.0–8.0 | `nuXX2dpsfen3` | Fe K band |
| `medium` | 8.0–12.0 | `nuXX2dpsfen4` | — |
| `hard` | 12.0–20.0 | `nuXX2dpsfen5` | — |
| `ultra-hard` | 20.0–79.0 | `nuXX2dpsfen6` | — |
| `full` | 3.0–79.0 | All 6 files | Spectrally weighted combination |
| Custom | $(E_\text{lo}, E_\text{hi})$ | Appropriate sub-band files | Spectrally weighted if multi-file |

Single-band entries (e.g., `soft`, `iron`) use one CALDB file directly and require no spectral weighting. The `full` band and any custom band that spans more than one sub-band file require the spectral weighting procedure described below.

**Reference**: Harrison et al. 2013, ApJ 770, 103.

---

## 2D PSF from CALDB

### What the CALDB Provides

The NuSTAR CALDB provides the PSF as full **2D image FITS files** for each of the six energy sub-bands. Each file contains PSF images tabulated at a discrete set of off-axis angles $\theta$ (typically 0, 1, 2, 3, 5, 7 arcmin and beyond). The images represent the spatial distribution of photons from a point source at the corresponding off-axis angle.

xray_uplim reads these FITS images directly from CALDB. There is no analytic PSF formula used in the NuSTAR pipeline so the EEF is computed purely by numerical integration of the 2D pixel arrays.

### Off-Axis Interpolation

The CALDB provides PSF images at discrete off-axis angles. For a source at off-axis angle $\theta$ that falls between two tabulated values $\theta_\text{lo}$ and $\theta_\text{hi}$, the PSF is linearly interpolated pixel-by-pixel:

$$\text{PSF}(\theta) = \text{PSF}_\text{lo} + \frac{\theta - \theta_\text{lo}}{\theta_\text{hi} - \theta_\text{lo}} \left(\text{PSF}_\text{hi} - \text{PSF}_\text{lo}\right)$$

The off-axis angle $\theta$ is computed from the source sky coordinates and the telescope pointing (obtained from the event file header or the attitude file).

### EEF Computation by Numerical Integration

Once the interpolated 2D PSF image is obtained, the EEF at aperture radius $r$ is computed by direct summation:

$$\text{EEF}(r) = \frac{\displaystyle\sum_{(i,j):\, d_{ij} \leq r} \text{PSF}_{ij}}{\displaystyle\sum_{i,j} \text{PSF}_{ij}}$$

where $d_{ij}$ is the distance (in physical units, converted from pixels) of pixel $(i,j)$ from the PSF centroid, and the denominator sums over all pixels in the image.

This approach makes no assumptions about the PSF shape. The NuSTAR PSF has a complex shape with extended wings, particularly at large off-axis angles, which would not be well approximated by any single analytic formula.

---

## Spectral Weighting for Multi-File Bands

When the selected energy band spans more than one CALDB PSF file (as for the `full` band and for custom bands that cross sub-band boundaries), the individual PSF images are combined with spectral weights before computing the EEF.

For a power-law source spectrum $F(E) \propto E^{-\Gamma}$, the weight for sub-band $i$ covering $[E_{i,\text{lo}}, E_{i,\text{hi}}]$ is:

$$w_i \propto \int_{E_{i,\text{lo}}}^{E_{i,\text{hi}}} E^{-\Gamma}\,dE = \frac{E_{i,\text{lo}}^{1-\Gamma} - E_{i,\text{hi}}^{1-\Gamma}}{\Gamma - 1} \qquad (\Gamma \neq 1)$$

For the default $\Gamma = 2$:

$$w_i = \frac{1}{E_{i,\text{lo}}} - \frac{1}{E_{i,\text{hi}}}$$

The normalized weights $\bar{w}_i = w_i / \sum_i w_i$ are applied to each sub-band's interpolated 2D PSF image:

$$\text{PSF}_\text{combined} = \sum_i \bar{w}_i \cdot \text{PSF}_i$$

The EEF is then computed from this combined image. The spectral index $\Gamma = 2$ is the default, appropriate for non-thermal (power-law) X-ray sources. It can be changed via the `psf_gamma` configuration parameter.

---

## Combining FPMA and FPMB

NuSTAR has two co-aligned focal plane modules, FPMA and FPMB, which observe simultaneously. xray_uplim processes them independently and then combines their results.

### Per-Module Processing

Each module (FPMA and FPMB) is processed separately:

- The source and background counts are extracted from the module's event file
- The area ratio $\alpha$ is computed from the module's exposure map
- The PSF off-axis angle is computed for each module's pointing

FPMA and FPMB are physically offset by approximately 3 mm from each other. As a result, the same source can have slightly different off-axis angles in the two modules, leading to slightly different PSFs and therefore slightly different EEF values and area ratios $\alpha$. This effect is generally small but is handled correctly by xray_uplim's per-module computation.

### Combined Row

The combined FPMA+FPMB result is computed by co-adding the counts:

$$N_\text{src,tot} = N_\text{src,A} + N_\text{src,B}$$

$$B_\text{tot} = B_\text{scaled,A} + B_\text{scaled,B} = \alpha_A N_{\text{bkg},A} + \alpha_B N_{\text{bkg},B}$$

$$t_\text{tot} = t_\text{eff,A} + t_\text{eff,B}$$

Because each module can have a slightly different area ratio, an effective combined area ratio is computed that is exactly consistent with $B_\text{tot}$:

$$\alpha_\text{eff} = \frac{B_\text{tot}}{N_{\text{bkg},A} + N_{\text{bkg},B}} = \frac{\alpha_A N_{\text{bkg},A} + \alpha_B N_{\text{bkg},B}}{N_{\text{bkg},A} + N_{\text{bkg},B}}$$

This guarantees that $\alpha_\text{eff} \times (N_{\text{bkg},A} + N_{\text{bkg},B}) = B_\text{tot}$ exactly, so the background prediction used in the Bayesian integral is self-consistent. In practice $\alpha_A \approx \alpha_B$ (FPMA and FPMB are offset by ~3 mm), so the difference from either individual value is very small; the terminal output prints both individual ratios and $\alpha_\text{eff}$ so you can inspect them.

The exposure-weighted EEF is:

$$\text{EEF}_\text{eff} = \frac{t_A \cdot \text{EEF}_A + t_B \cdot \text{EEF}_B}{t_A + t_B}$$

---

## Pipeline Steps

1. **Read event files**: Load FPMA and FPMB event files (`.evt` or `.fits`)
2. **Extract counts**: Sum events inside source and background apertures
3. **Compute area ratio**: Sum exposure-map pixels inside each aperture
4. **Determine off-axis angle**: From event header pointing and source coordinates
5. **Load CALDB PSF**: Read appropriate 2D PSF FITS file(s) for the selected energy band
6. **Interpolate PSF**: Bilinearly interpolate between tabulated off-axis angles
7. **Combine PSFs** (multi-file bands only): Apply spectral weights and sum
8. **Compute EEF**: Numerically integrate the combined PSF image
9. **Compute upper limit**: Apply Bayesian marginalized method (or selected method)
10. **Correct for EEF**: Divide by EEF to get total count-rate upper limit
11. **Combine FPMA + FPMB**: Co-add counts and compute joint upper limit
12. **Write outputs**: CSV, Excel, diagnostic plots

---

## Output Files

All output files are written to the directory specified by `output_dir` in the configuration:

| File | Description |
|------|-------------|
| `results_nustar_<obsid>.csv` | Per-module and combined upper limits (see [Output Files and Plots](Output-Files-and-Plots)) |
| `results_nustar_<obsid>.xlsx` | Same data in Excel format |
| `eef_nustar_<band>_fpma.png/pdf` | EEF curve for FPMA |
| `eef_nustar_<band>_fpmb.png/pdf` | EEF curve for FPMB |
| `regions_nustar_<obsid>.png/pdf` | Source and background regions on the NuSTAR image |
| `uplim_nustar_<band>.png/pdf` | Count-rate upper-limit curve vs. aperture radius |

The regions plot (`regions_*.png/pdf`) is always generated when `save_plots=True`, regardless of whether the GUI region selector was used. Source and background positions come from the pipeline configuration.

---

## Configuration Parameters

Key NuSTAR-specific parameters (see [Configuration Reference](Configuration-Reference) for the full list):

| Parameter | Description | Default |
|-----------|-------------|---------|
| `energy_band` | Band name or `(e_lo, e_hi)` tuple | `"full"` |
| `psf_gamma` | Power-law index for spectral weighting | `2.0` |
| `confidence_level` | Statistical confidence level | `0.95` |
| `stat_method` | `"marginalized"`, `"kraft"`, or `"gehrels"` | `"marginalized"` |
| `src_radius_arcsec` | Source aperture radius (arcsec) | — |
| `bkg_radius_arcsec` | Background aperture radius (arcsec) | — |
| `caldb_path` | Override for CALDB path | Uses `$CALDB` env var |

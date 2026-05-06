# Validation Tests

Three tests were performed to verify the correctness of the `xray_uplim` pipeline.

---

## Test 1: Comparison with an Independent Upper Limit Server

**Observation:** XMM-Newton observation of SN 2012ap on 2022-03-19.

We queried the [XMM Upper Limit Server](https://www.cosmos.esa.int/web/xmm-newton/uls) for the same observation and energy band (2–12 keV). Visual inspection of the event image confirms a non-detection at the source position. The 3σ upper limits from both methods are compared in the table below.

| Instrument | `xray_uplim` (3σ, cts/s) | XMM ULS (3σ, cts/s) |
|------------|--------------------------|----------------------|
| pn         | 1.5452 × 10⁻²            | 1.55 × 10⁻²          |

The agreement to within 0.3% confirms that the pipeline is producing correct upper limits.

<img width="500" height="500" alt="regions_PN_2 0-12 0keV" src="https://github.com/user-attachments/assets/7d6f798e-f957-42b2-9c48-0b215be4761d" />


---

## Test 2: Recovery of the Known Zero-Count Limit

**Observation:** NuSTAR FPMB observation of SN 2020bvc on 2020-02-13.

When the source aperture contains zero counts and the expected background is zero ($N_\mathrm{src} = 0$, $B = 0$), the Bayesian posterior reduces to $p(S \mid 0, 0) \propto e^{-S}$. The CDF is $1 - e^{-S_\mathrm{ul}}$, so the upper limit at confidence level CL satisfies:

$$S_\mathrm{ul} = -\ln(1 - \mathrm{CL})$$

At $\mathrm{CL} = 0.9973$ (3σ):

$$S_\mathrm{ul} = -\ln(0.0027) \approx 5.916 \text{ counts}$$

We selected a source-free region within the NuSTAR FPMB field to produce this exact condition. The pipeline now uses the marginalized Bayesian method, which returns a count rate directly rather than raw counts. The equivalent count upper limit is recovered by multiplying the count rate by the effective exposure time:

$$S_\mathrm{ul} = \mathrm{CR}_\mathrm{ul} \times t_\mathrm{eff} = 3.466 \times 10^{-4}\ \mathrm{cts/s} \times 17064.35\ \mathrm{s} \approx 5.915\ \mathrm{counts}$$

This matches the analytical expectation to better than 0.02%, verifying the statistical implementation.

<img width="500" height="500" alt="regions_FPMB_3 0-79 0keV" src="https://github.com/user-attachments/assets/f741fb48-c579-4388-a478-dde60c63671f" />

---

## Test 3: EEF Self-Consistency with Published On-Axis Curves

**Reference:** Harrison et al. 2013, ApJ 770, 103.

At zero off-axis angle ($\theta = 0''$), the encircled energy fraction (EEF) computed numerically from the on-axis extension of the NuSTAR CALDB 2D PSF should reproduce the published on-axis curve from Harrison et al. (2013) to within the expected calibration uncertainty.

<img width="589" height="387" alt="nustar_eef_validation_onaxis" src="https://github.com/user-attachments/assets/7c71fdbf-438a-4c43-bdb3-0acd95cfb1d4" />

The overall shape of the two curves is consistent. A systematic offset is visible at intermediate radii (60–200″), most likely arising from differences in PSF normalisation between the CALDB files and the values reported by Harrison et al., who derived their curve from observations of the bright calibration source GRS 1915+105 rather than from the numerical PSF model.

To assess how sensitive this offset is to the choice of spectral weighting, the EEF was evaluated at 30″ and 60″ for three values of the power-law photon index Γ used to combine the six CALDB energy sub-band files:

| Γ | Band weights | EEF at 30″ | EEF at 60″ |
|---|-------------|------------|------------|
| 1 | [0.124, 0.088, 0.088, 0.124, 0.156, 0.420] | 0.4463 | 0.7341 |
| 2 | [0.346, 0.173, 0.130, 0.130, 0.104, 0.116] | 0.4387 | 0.7248 |
| 3 | [0.556, 0.195, 0.110, 0.078, 0.040, 0.021] | 0.4332 | 0.7180 |

The EEF changes by less than 0.015 across the full range of Γ, confirming that the spectral weighting choice is not the dominant source of the discrepancy. The offset is instead attributable to the normalisation differences inherent in the CALDB PSF model relative to the empirically derived Harrison et al. curve.
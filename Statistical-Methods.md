# Statistical Methods

This page documents all equations, statistical models, and paper references underlying `xray_uplim`. The implementation lives in `xray_uplim/statistics.py` and `xray_uplim/exposure.py`.

---

## Notation

| Symbol | Meaning |
|--------|---------|
| N_src | Observed counts in source aperture |
| N_bkg | Raw observed counts in background aperture/annulus |
| B | Expected background in source aperture (= α × N_bkg) |
| α | Area ratio: source aperture area / background area |
| t | Effective exposure time (seconds) |
| S | True source count rate (cts/s) — the parameter of interest |
| EEF | Encircled Energy Fraction at radius r_src |
| CL | Confidence level (e.g. 0.9545, 0.9973) |

---

## 1. Point estimate — net count rate

The background-subtracted count rate is:

```
CR_net = (N_src - B) / t
```

where `B = α × N_bkg` is the expected number of background counts inside the source aperture after rescaling by the area ratio α.

This is **not** an upper limit. A negative value is valid and indicates a clean non-detection.

**Uncertainty** (correct Poisson error propagation through the area scaling):

```
Var(B) = α² × N_bkg     (Poisson noise on the background counts, scaled)

σ_counts = √(N_src + α² × N_bkg)
σ_CR     = σ_counts / t
```

> **Note**: The naive formula `σ = √(N_src + B)` is only valid when α = 1 (equal aperture areas), which never holds for a source circle inside a background annulus. The correct formula above is used throughout.

---

## 2. Background scaling — area ratio

### 2a. Geometric area ratio

For an annular background (inner radius r_in, outer radius r_out):

```
α_geom = π r_src² / [ π(r_out² − r_in²) ]
       = r_src² / (r_out² − r_in²)
```

For a circular off-source background (radius r_bkg):

```
α_geom = (r_src / r_bkg)²
```

### 2b. Exposure-map-weighted area ratio (implemented in xray_uplim)

The geometric ratio assumes equal effective exposure per unit area in both regions. In practice, vignetting causes the effective exposure to decrease with off-axis angle. For a source near the aimpoint and a background annulus at larger radii, the geometric ratio **under-estimates** the background contribution and produces a conservatively high upper limit.

`xray_uplim` instead computes:

```
α_exp = Σ_{i ∈ src} E_i  /  Σ_{j ∈ bkg} E_j
```

where `E_i` is the exposure-map value (seconds) at pixel `i`. This naturally accounts for vignetting, bad columns, and chip gaps in both apertures.

The effect is largest when:
- The source is significantly off-axis
- The background annulus extends to much larger radii than the source aperture
- There are chip gaps or detector edges partially clipping the background region

If the background region falls entirely outside the exposure map, `xray_uplim` falls back to the geometric ratio with a warning.

**Reference**: The use of exposure maps for aperture photometry is standard in X-ray astronomy; see e.g. Weisskopf et al. (2002) for Chandra and Jansen et al. (2001) for XMM.

---

## 3. Bayesian upper limit — marginalized over background

### 3a. Statistical model

The generative model has two Poisson observations:
- Source aperture: `n ~ Poisson(S·t + α·B·t)`
- Background aperture: `m ~ Poisson(B·t)`

where S is the source count rate, B is the background count rate (per unit area of the background aperture), and α = area_ratio. Both S ≥ 0 and B ≥ 0 have flat (improper) priors.

### 3b. Marginal posterior on S

Analytically integrating over all B > 0, the marginal posterior on S is (Kraft et al. 1991, extended form with background marginalisation):

```
p(S | n, m) ∝ e^{−S·t}  Σ_{j=0}^{n}  w_j (S·t)^{n−j}
```

where:

```
w_j = C(n, j) · α^j · Γ(m+j+1) / (1 + α)^{m+j+1}
```

and `C(n,j)` is the binomial coefficient. All terms are computed in log-space for numerical stability.

**Relationship to Kraft et al.**: Setting `j = 0` only and replacing `B` with its point estimate `α·m/t` recovers the Kraft et al. (1991) formula, which treats the background as a known fixed quantity. The full sum (all j) marginalises over background uncertainty — the two methods converge as `m → ∞`.

### 3c. Cumulative distribution function

The CDF used to find the upper limit is:

```
P(S·t ≤ L | n, m)  =  Σ_{j=0}^{n}  nt_j · P(n−j+1, L)  /  Σ nt_j
```

where:
- `nt_j = w_j × Γ(n−j+1)` are the normalisation weights
- `P(a, x) = γ(a, x) / Γ(a)` is the regularised lower incomplete gamma function (`scipy.special.gammainc`)

The upper limit `S_ul` is the value of `S` such that:

```
P(S ≤ S_ul | n, m) = CL
```

solved numerically with Brent's method (`scipy.optimize.brentq`).

### 3d. Key references

- **Kraft, Burrows & Nousek (1991)** — ApJ 374, 344  
  "Determination of Confidence Limits for Experiments with Low Numbers of Counts"  
  Introduces the Bayesian approach to Poisson upper limits with background. The `kraft_upper_limit()` function implements their exact closed-form via the regularised incomplete Gamma function; `marginalized_upper_limit()` generalises this by summing over background uncertainty rather than fixing B.

- **Primini & Kashyap (2014)** — ApJ 796, 24  
  "Estimating Spectral Parameters from Counts Data"  
  Documents the mathematical framework of CIAO's `aprates` tool, which `xray_uplim` calls for Chandra analyses. Derives the same posterior marginalisation in a spectral fitting context.

- **Park et al. (2006)** — ApJ 652, 610  
  "Bayesian Estimation of Hardness Ratios: Modeling and Computations"  
  Develops the Bayesian Poisson framework with Gamma priors for background, equivalent to the model used in `marginalized_upper_limit()`.

- **Wachter, Leach & Kellogg (1979)** — ApJ 230, 274  
  "Parameter Estimation in Extended X-Ray Sources"  
  Early application of Bayesian reasoning to Poisson counting experiments in X-ray astronomy.

---

## 4. Kraft et al. (1991) — fixed-background limit

This simpler method treats B as a known constant. It is implemented in `kraft_upper_limit()` for cross-checks.

**Model**: Prior uniform on S ≥ 0; likelihood `Poisson(N_src; S + B)`.

The posterior CDF has an exact closed form:

```
P(S ≤ s_ul | N, B)  =  1  −  Γ(N+1, s_ul + B) / Γ(N+1, B)
```

where `Γ(a, x)` is the upper incomplete Gamma function (`scipy.special.gammaincc`).

The upper limit `s_ul` is solved by Brent's method on:

```
Γ(N+1, s_ul + B) / Γ(N+1, B)  =  1 − CL
```

**Reference**: Kraft, Burrows & Nousek (1991), ApJ 374, 344, their Eq. 9.

---

## 5. Gehrels (1986) — closed-form approximation

A fast closed-form approximation for the Poisson upper limit (printed as a cross-check alongside the Bayesian marginalized result):

```
S_ul ≈ N_src + 1 + √(N_src + 0.75) × z_CL  −  B
```

where `z_CL = Φ⁻¹(CL)` is the inverse normal CDF (e.g. z = 1.0 for CL = 0.8413, z = 3.0 for CL = 0.9987).

This approximation is slightly conservative (overestimates) at very low N_src and is exact in the large-N Gaussian limit.

**Reference**: Gehrels (1986), ApJ 303, 336,  
"Confidence Limits for Small Numbers of Events in Astrophysical Data."

---

## 6. EEF correction — total source rate

The Encircled Energy Fraction (EEF) is the fraction of a point source's photons that land inside the source aperture of radius r_src:

```
EEF(r_src, θ)  =  ∫_0^{r_src} PSF(r, θ) 2πr dr
```

where `θ` is the off-axis angle. `xray_uplim` reads EEF values from the observatory CALDB (NuSTAR, XMM) or from the bundled coefficient file (Swift XRT).

### Converting aperture rate to total source rate

The aperture count rate `CR_ap` counts only the `EEF` fraction of source photons. The total source rate is:

```
CR_tot = CR_ap / EEF
```

In `xray_uplim`, this is computed by folding EEF directly into the effective exposure of the Bayesian integral, which makes the physical model explicit. For the marginalized upper limit:

```
CR_marg_total  =  marginalized_upper_limit(N_src, N_bkg, α, t × EEF, CL)
```

This is mathematically equivalent to `CR_marg_ap / EEF` — the Poisson posterior CDF transforms linearly under the change of variables S_ap → S_tot = S_ap / EEF, so the upper limit scales by 1/EEF exactly:

```
P(S_tot ≤ x | ..., t·EEF) = P(S_ap ≤ x·EEF | ..., t)
```

Both formulations give identical numerical results. The `t × EEF` form is used because it states directly that the effective exposure for a total-rate measurement is the product of the live time and the detection efficiency (EEF).

For the Gehrels estimate:

```
CR_gehrels_total  =  S_gehrels / (t × EEF)
```

---

## 7. Multi-observation co-adding

When combining N observations, counts and exposures are summed:

```
N_src_total  = Σ_i  N_src_i
N_bkg_total  = Σ_i  N_bkg_i
t_total      = Σ_i  t_i
```

This is exact because independent Poisson random variables sum to a Poisson random variable. The combined upper limit is then computed on these totals.

**Combined EEF** (when EEF varies across observations due to slightly different pointing):

```
EEF_eff  =  Σ_i (t_i × EEF_i) / Σ_i t_i
```

This exposure-weighted average gives the EEF of a hypothetical single observation with the same total effective exposure. It is used in the combined UL calculation.

**Area ratio for co-added observations**: The exposure-weighted area ratio from the first observation is used as the representative value. For analyses where the source position shifts significantly between observations, the per-observation ratios can be inspected in the CSV output.

---

## 8. PSF models by telescope

### NuSTAR

NuSTAR's PSF is modelled as a **King profile** (King 1962):

```
PSF(r) ∝ [ 1 + (r / r_c)² ]^{−γ}
```

where `r_c` (core radius) and `γ` (slope) are read from the CALDB PSF files as a function of off-axis angle and energy band. The ARF files in CALDB provide the EEF as a function of radius, off-axis angle, and energy, so `xray_uplim` reads the EEF directly from the ARF rather than integrating the King profile numerically.

**Reference**: Harrison et al. (2013), ApJ 770, 103, §3.1.

### Swift XRT

The Swift XRT PSF is provided as a set of polynomial coefficients in `psfconst_xrt.fits` (bundled with `xray_uplim`). The EEF is interpolated as a function of off-axis angle and energy.

**Reference**: Moretti et al. (2005), SPIE 5898; Gehrels et al. (2004), ApJ 611, 1005.

### XMM-Newton EPIC

The XMM PSF is described by a sum of **beta-model** (Lorentzian) components parameterised in the CCF files. The EEF is evaluated at the source position and aperture radius from these calibration files.

**Reference**: Jansen et al. (2001), A&A 365, L1; XMM-Newton Calibration Status Document (CAL-TN-0018).

### Chandra ACIS

For Chandra, `xray_uplim` calls CIAO's `aprates` tool, which uses the Chandra CALDB PSF maps and effective area calibration to compute a fully Bayesian photon flux upper limit. The PSF at Chandra's resolution depends strongly on off-axis angle (from ~0.5″ on-axis to >10″ at 10′ off-axis).

**Reference**: Primini & Kashyap (2014), ApJ 796, 24; Weisskopf et al. (2002), PASP 114, 1.

---

## 9. Summary of confidence levels

| CL | σ-equivalent | Common use |
|----|-------------|------------|
| 0.6827 | 1σ | Exploratory |
| 0.9000 | ~1.65σ | Standard upper limit |
| 0.9545 | 2σ | 95% upper limit |
| 0.9973 | 3σ | "3-sigma" upper limit (default) |
| 0.9999366 | 4σ | Discovery threshold context |

`xray_uplim` accepts any list of confidence levels simultaneously.

---

## References

| Citation | Journal | Description |
|----------|---------|-------------|
| Kraft, Burrows & Nousek (1991) | ApJ 374, 344 | Bayesian Poisson UL; Gamma CDF exact form |
| Gehrels (1986) | ApJ 303, 336 | Closed-form Poisson approximation |
| Primini & Kashyap (2014) | ApJ 796, 24 | aprates Bayesian framework |
| Park et al. (2006) | ApJ 652, 610 | Bayesian hardness ratios; Gamma prior background |
| Wachter, Leach & Kellogg (1979) | ApJ 230, 274 | Early Bayesian X-ray upper limits |
| Harrison et al. (2013) | ApJ 770, 103 | NuSTAR mission; King-profile PSF |
| Gehrels et al. (2004) | ApJ 611, 1005 | Swift mission |
| Jansen et al. (2001) | A&A 365, L1 | XMM-Newton mission |
| Weisskopf et al. (2002) | PASP 114, 1 | Chandra mission |
| King (1962) | AJ 67, 471 | King profile; NuSTAR PSF model |
| Moretti et al. (2005) | SPIE 5898 | Swift XRT PSF calibration |

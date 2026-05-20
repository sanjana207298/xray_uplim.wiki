# Flux & Luminosity Conversion

`xray_uplim` can optionally convert count-rate upper limits to absorbed/unabsorbed flux upper limits (erg cm⁻² s⁻¹) and luminosity upper limits (erg s⁻¹). This page explains how the conversion works, what external services are queried, and how to configure the feature.

---

## Overview

The conversion pipeline runs in three steps after the count-rate upper limits have been computed:

```
Count-rate UL (cts/s)
        │
        ▼  WebPIMMS (spectral model + N_H + energy band)
Absorbed flux UL  +  Unabsorbed flux UL   (erg cm⁻² s⁻¹)
        │
        ▼  astropy.cosmology (redshift + cosmology)
Luminosity UL   (erg s⁻¹)
```

Each confidence level gets its own flux and luminosity value. All results are printed to the terminal and added as columns to the output CSV.

---

## Step 1 — Count rate → Flux via WebPIMMS

Flux conversion is performed by querying [NASA HEASARC WebPIMMS](https://heasarc.gsfc.nasa.gov/cgi-bin/Tools/w3pimms/w3pimms.pl) directly from the pipeline. WebPIMMS uses a spectral model and a Galactic hydrogen column density (N_H) to compute the conversion factor between an instrument count rate and an energy flux.

### Instrument strings

Each telescope and instrument maps to a specific WebPIMMS detector string. The correct string is selected automatically:

| Telescope | Instrument | Filter / Mode | WebPIMMS detector string |
|-----------|-----------|---------------|--------------------------|
| NuSTAR | FPMA, FPMB, AB (combined) | — | `NUSTAR Count Rate` |
| XMM-Newton | MOS1, MOS2 | Thin | `XMM/MOS Thin Count Rate 5' region` |
| XMM-Newton | MOS1, MOS2 | Medium | `XMM/MOS Med Count Rate 5' region` |
| XMM-Newton | MOS1, MOS2 | Thick | `XMM/MOS Thick Count Rate 5' region` |
| XMM-Newton | PN | Thin | `XMM/PN Thin Count Rate 5' region` |
| XMM-Newton | PN | Medium | `XMM/PN Med Count Rate 5' region` |
| XMM-Newton | PN | Thick | `XMM/PN Thick Count Rate 5' region` |
| Swift XRT | XRT | PC mode | `SWIFT/XRT/PC Count Rate` |
| Swift XRT | XRT | WT mode | `SWIFT/XRT/WT Count Rate` |
| Chandra | ACIS-S | — | `CHANDRA/ACIS-S Count Rate` |
| Chandra | ACIS-I | — | `CHANDRA/ACIS-I Count Rate` |

The XMM optical blocking filter is read from the `FILTER` FITS header keyword of the event file. The Swift XRT readout mode is read from `DATAMODE`. The Chandra ACIS type (S vs I) is read from `DETNAM`. If a header keyword cannot be read the pipeline falls back to safe defaults (Thin filter for XMM, PC mode for Swift, ACIS-S for Chandra) and issues a warning.

### Spectral models

Four spectral models are supported, matching the WebPIMMS options:

| Model | Parameter(s) | Notes |
|-------|-------------|-------|
| Power law | Photon index Γ | Default: Γ = 2.0 |
| Blackbody | Temperature kT (keV) | Default: kT = 1.0 keV |
| Bremsstrahlung | Temperature kT (keV) | Default: kT = 1.0 keV |
| APEC (thermal plasma) | Temperature kT (keV), abundance (solar units) | Temperature is matched to the nearest entry in the WebPIMMS APEC grid (43 entries from log T = 5.60 to 7.70) |

### Flux

WebPIMMS returns both:

- **Absorbed flux** — the observed flux including the effect of Galactic absorption along the line of sight. This is what an instrument actually measures.
- **Unabsorbed flux** — the intrinsic source flux corrected for Galactic absorption. This is the physically meaningful quantity for comparing sources at different sky positions.

The unabsorbed flux is used for computing luminosity.

Both values are included in the terminal output and the CSV for each confidence level.

---

## Step 2 — Galactic N_H

The Galactic hydrogen column density N_H is required by WebPIMMS to model photoelectric absorption along the line of sight. It is the **Galactic** N_H only — it accounts for absorption within the Milky Way, not any intrinsic absorption at the source.

### Auto-fetch from HEASARC HI4PI

By default, N_H is fetched automatically from the [HEASARC HI4PI column density tool](https://heasarc.gsfc.nasa.gov/cgi-bin/Tools/w3nh/w3nh.pl) using the source coordinates (RA, Dec). The tool returns the weighted-average N_H from the HI4PI all-sky HI survey (Ben Bekhti et al. 2016).

The query uses the source RA and Dec in decimal degrees (J2000):

```
https://heasarc.gsfc.nasa.gov/cgi-bin/Tools/w3nh/w3nh.pl
  ?Entry=<RA_deg> <Dec_deg>
  &NR=GRB/SIMBAD+Sesame/NED
  &CoordSys=Equatorial&equinox=2000&radius=0.1
```

The parsed value is the `Weighted average nH (cm**-2)` reported in the HTML response.

### Manual override

If you prefer to supply N_H manually (e.g. to use a value from a fit to an X-ray spectrum, or to include intrinsic absorption), set:

```yaml
# config.yaml
nh_cm2: 4.86e+20   # cm⁻²
```

or via the GUI's **N_H (cm⁻²)** field. A manual value takes precedence over the auto-fetched one. The value used is always printed to the terminal before the WebPIMMS query.

---

## Step 3 — Redshift and Luminosity

Luminosity is computed from unabsorbed flux using the luminosity distance:

```
L = 4π d_L² F_unabs
```

where d_L is the luminosity distance at the source redshift, computed with `astropy.cosmology`.

### Redshift sources (in order of precedence)

1. **Manual value** — set `redshift` in the config file or GUI field.
2. **CDS Sesame** — if a source name is provided (e.g. `SN 2012ap`), the redshift is parsed from the Sesame XML response that the pipeline already queries for name resolution. The `<z><v>` tag is used.
3. **NED REST API** — if Sesame does not return a redshift, a fallback query is made to the [NASA/IPAC Extragalactic Database](https://ned.ipac.caltech.edu):
   ```
   https://ned.ipac.caltech.edu/srs/ObjectLookup?name=<name>&mode=json
   ```
   The `Preferred.Redshift.Value` field is used.

If no redshift can be determined and none is provided manually, luminosity is not computed and no luminosity column is added to the output.

### Cosmology

Luminosity distances are computed with `astropy.cosmology`. The following cosmologies are available:

| Name | H₀ (km/s/Mpc) | Ω_m | Reference |
|------|--------------|-----|-----------|
| `Planck18` | 67.4 | 0.315 | Planck Collaboration 2018 (default) |
| `WMAP9` | 69.3 | 0.286 | Hinshaw et al. 2013 |
| `FlatLambdaCDM` | user-defined | user-defined | Custom |

For `FlatLambdaCDM`, set `h0` and `omega_m` in the config file or GUI.

---

## Configuration

All flux/luminosity parameters can be set in the YAML config file or via the GUI. None are required — if `compute_flux` is `false` (default), the conversion is skipped entirely and the pipeline runs as a pure count-rate calculator.

```yaml
# ── Flux / luminosity conversion (optional) ──────────────────────────────────
compute_flux    : true          # enable the conversion

# Spectral model
spectral_model  : powerlaw      # powerlaw | blackbody | bremsstrahlung | apec
photon_index    : 2.0           # Γ for power law
temperature_kev : 1.0           # kT (keV) for blackbody / bremsstrahlung / apec
abundance       : 1.0           # solar abundance (apec only)

# Galactic N_H — leave null to auto-fetch from HEASARC HI4PI
nh_cm2          : null          # e.g. 4.86e+20 to override

# Redshift — leave null to auto-fetch from Sesame/NED (requires src_name)
redshift        : null          # e.g. 0.012 to override

# Cosmology
cosmology       : Planck18      # Planck18 | WMAP9 | FlatLambdaCDM
h0              : 67.4          # used only if cosmology = FlatLambdaCDM
omega_m         : 0.315         # used only if cosmology = FlatLambdaCDM
```

In the **desktop GUI**, these options appear in a collapsible **Flux / Luminosity** section below the standard fields. 

---

## Terminal output

When flux conversion is enabled, results are printed per instrument and per result type (individual / combined). For example:

```
  MOS1  [individual]  —  flux upper limits:
        CL     CR (cts/s)    F_abs (erg/cm²/s)    F_unabs (erg/cm²/s)      L (erg/s)
      90.0%   8.584e-03          6.4319e-14              8.2015e-14      2.1342e+40
      95.0%   9.918e-03          7.4306e-14              9.4760e-14      2.4657e+40
      99.0%   1.252e-02          9.3773e-14              1.1956e-13      3.1106e+40
```

One block is printed per (instrument, result type) combination.

---

## Output CSV columns

When flux conversion is enabled, four additional columns are appended to the standard CSV for each confidence level:

| Column | Description |
|--------|-------------|
| `flux_abs_{CL}` | Absorbed flux upper limit (erg cm⁻² s⁻¹) |
| `flux_unabs_{CL}` | Unabsorbed flux upper limit (erg cm⁻² s⁻¹) |
| `lum_{CL}` | Luminosity upper limit (erg s⁻¹) — blank if no redshift |
| `nh_cm2` | N_H value used (cm⁻²) |

---

## Notes and caveats

- **N_H is Galactic only.** If the source has intrinsic absorption (e.g. a heavily obscured AGN or a source in a dense star-forming region), the unabsorbed flux still only corrects for Galactic absorption. To account for intrinsic absorption, use a more complex model (e.g. a power law with two N_H components) and supply the equivalent single N_H via `nh_cm2`.

- The spectral model is assumed to be a single component over the full energy band. For multi-component spectra or complex absorption, WebPIMMS gives an approximate conversion factor.

- If the HEASARC, NED, or WebPIMMS servers are unreachable, the pipeline issues a warning and skips flux conversion. Count-rate upper limits are always written to the CSV regardless.

- The flux conversion is performed over the same energy band used for the count-rate upper limit. Make sure this matches the band in which you intend to quote the flux (e.g. 0.3–10 keV for XMM/Swift, 3–79 keV for NuSTAR).

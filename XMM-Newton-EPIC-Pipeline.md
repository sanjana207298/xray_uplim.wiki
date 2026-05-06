# XMM-Newton EPIC Pipeline

This page documents how **xray_uplim** processes XMM-Newton EPIC observations to produce a count-rate upper limit. It covers the full SAS preprocessing workflow, the instruments supported (MOS1, MOS2, pn), how the CCF-based PSF is used, and the handling of MOS1+MOS2 combining.

**Requirements**: SAS installed and initialised, with a current CCF database. See [External Software Setup](External-Software-Setup).

---

## Overview

XMM-Newton EPIC covers 0.2–12 keV across three detectors:

- **MOS1** and **MOS2** (Metal Oxide Semi-conductor CCD cameras, 73 cm² effective area each)
- **pn** (EPIC-pn, 1200 cm² effective area, higher throughput)

The PSF for each instrument is stored in the XMM SAS Current Calibration Files (CCF). xray_uplim reads these PSF models via SAS to compute the EEF for each detector and pointing configuration.

**References**: Jansen et al. 2001, A&A 365, L1 (XMM-Newton instrument).

---

## Full SAS Preprocessing Workflow

Before running xray_uplim, the XMM-Newton ODF (Observation Data File) must be processed through SAS to produce calibrated event files and exposure maps. The complete workflow is as follows. All commands are run in the same working directory (the ODF working directory).

### Step 1 — Download the ODF

Download your observation from the XMM-Newton Science Archive (NXSA):

```
https://nxsa.esac.esa.int/nxsa-web/#search
```

Search by observation ID, target name, or sky position. Download the ODF for your observation.

### Step 2 — Untar the Downloaded Archive

Create a dedicated directory and extract the nested archives:

```bash
mkdir obs_0XXXXXXXXXX && cd obs_0XXXXXXXXXX
tar xzf <downloaded_file>.tar.gz    # extract outer archive
tar xf  <inner_file>.TAR            # extract inner ODF TAR
```

After extraction you should see raw ODF data files (`.FIT`, `.ASC`, etc.) and a summary file in the directory.

### Step 3 — Set SAS_ODF

```bash
export SAS_ODF=$(pwd)
```

### Step 4 — Confirm SAS_CCFPATH

Verify that the CCF path environment variable is set:

```bash
echo $SAS_CCFPATH
```

If it is empty or unset, set it now (and add it to your shell profile so it persists):

```bash
export SAS_CCFPATH=/path/to/ccf
```

### Step 5 — Build the CCF Index

```bash
cifbuild
```

`cifbuild` reads the observation metadata from the ODF and selects the calibration files valid for this observation epoch, writing a `ccf.cif` index file to the current directory.

### Step 6 — Set SAS_CCF

```bash
export SAS_CCF=$(pwd)/ccf.cif
```

### Step 7 — Ingest the ODF Metadata

```bash
odfingest
```

`odfingest` reads and validates the raw ODF files, then produces a `*SUM.SAS` summary file containing structured metadata about all instruments, modes, and exposures in the observation.

### Step 8 — Update SAS_ODF to Point to the Summary File

```bash
export SAS_ODF=$(pwd)/$(ls -1 *SUM.SAS)
```

SAS tasks will now use the summary file rather than the raw ODF directory.

### Step 9 — Instrument Event Processing

**MOS cameras** (produces calibrated event files for MOS1 and MOS2):

```bash
emproc
```

**pn camera**:

```bash
epproc
```

These commands apply calibration (gain, CTI correction, bad pixel flagging) and produce merged event files for each instrument. The output file names follow the SAS convention; typical names include patterns like `*MOSAEVLI*` (MOS1), `*MOSBEVLI*` (MOS2), and `*PNEVLI*` (pn). Check SAS documentation and the output log for the exact filenames in your SAS version.

### Step 10 — Create the Attitude File

```bash
atthkgen atthkset=attitude.fits
```

The attitude file records the satellite pointing as a function of time and is required by the exposure-map generation task `eexpmap`.

### Step 11 — Create Reference Images

Use `evselect` to create a reference sky image per instrument with appropriate energy and quality filtering:

**MOS1** (adjust event file name from `emproc` output):

```bash
evselect \
    table=<MOS1_event_file>:EVENTS \
    imagebinning=binSize \
    imagedatatype=INT32 \
    withimageset=yes \
    imageset=mos1_image.fits \
    ximagebinsize=80 \
    yimagebinsize=80 \
    expression='(PI in [200:12000]) && (PATTERN<=12) && (#XMMEA_EM)'
```

**MOS2** (same expression, different input file and output name):

```bash
evselect \
    table=<MOS2_event_file>:EVENTS \
    imagebinning=binSize \
    imagedatatype=INT32 \
    withimageset=yes \
    imageset=mos2_image.fits \
    ximagebinsize=80 \
    yimagebinsize=80 \
    expression='(PI in [200:12000]) && (PATTERN<=12) && (#XMMEA_EM)'
```

**pn** (note different PATTERN threshold and FLAG expression):

```bash
evselect \
    table=<PN_event_file>:EVENTS \
    imagebinning=binSize \
    imagedatatype=INT32 \
    withimageset=yes \
    imageset=pn_image.fits \
    ximagebinsize=80 \
    yimagebinsize=80 \
    expression='(PI in [200:12000]) && (PATTERN<=4) && (#XMMEA_EP)'
```

The PI (pulse-invariant) energy range `[200:12000]` corresponds to 0.2–12 keV in units of eV. Adjust as needed for your science band.

### Step 12 — Create Exposure Maps

Run `eexpmap` for each instrument:

**MOS1**:

```bash
eexpmap \
    eventset=<MOS1_event_file> \
    attitudeset=attitude.fits \
    expimageset=mos1_expmap.fits \
    pimin=200 \
    pimax=12000 \
    imageset=mos1_image.fits
```

**MOS2**:

```bash
eexpmap \
    eventset=<MOS2_event_file> \
    attitudeset=attitude.fits \
    expimageset=mos2_expmap.fits \
    pimin=200 \
    pimax=12000 \
    imageset=mos2_image.fits
```

**pn**:

```bash
eexpmap \
    eventset=<PN_event_file> \
    attitudeset=attitude.fits \
    expimageset=pn_expmap.fits \
    pimin=200 \
    pimax=12000 \
    imageset=pn_image.fits
```

The exposure maps account for vignetting, bad pixels, and gaps between CCDs and are used by xray_uplim to compute the exposure-weighted area ratio $\alpha$.

### Step 13 — Run xray_uplim

With the event files and exposure maps produced, run xray_uplim from the ODF working directory:

```bash
xray_uplim-cli --config xmm_config.yaml
```

or launch the GUI and select the event files and exposure maps:

```bash
xray_uplim
```

---

## PSF from CCF

The XMM-Newton EPIC PSF is stored in the SAS Current Calibration Files (CCF). xray_uplim accesses these PSF models through SAS to compute the EEF as a function of aperture radius and off-axis angle. The EEF is derived directly from the calibration data; no analytic approximation is used.

The PSF varies with energy, off-axis angle, and the specific detector. xray_uplim uses the PSF model appropriate for the selected energy band and the source position on the detector.

---

## MOS1 and MOS2: Manual Combining

xray_uplim processes MOS1 and MOS2 as separate instruments and does **not** automatically combine their results. Both appear as separate rows in the output CSV.

To combine MOS1 and MOS2 manually (e.g., for maximum sensitivity), use the CSV output and the co-adding procedure described in [Statistical Methods](Statistical-Methods#multi-observation-co-adding):

$$N_\text{tot} = N_\text{src,MOS1} + N_\text{src,MOS2}$$

$$B_\text{tot} = B_\text{scaled,MOS1} + B_\text{scaled,MOS2}$$

$$t_\text{tot} = t_\text{eff,MOS1} + t_\text{eff,MOS2}$$

$$\text{EEF}_\text{eff} = \frac{t_\text{MOS1} \cdot \text{EEF}_\text{MOS1} + t_\text{MOS2} \cdot \text{EEF}_\text{MOS2}}{t_\text{MOS1} + t_\text{MOS2}}$$

The output CSV contains all columns needed for this calculation: `N_src`, `N_bkg_raw`, `B_scaled`, `area_ratio`, `t_eff_s`, `eef`, `confidence_level`. See [Output Files and Plots](Output-Files-and-Plots) for the full column list.

---

## Pipeline Steps

1. **Read event files**: Load MOS1, MOS2, and/or pn event files
2. **Extract counts**: Sum events inside source and background apertures in the selected PI range
3. **Compute area ratio**: Sum exposure-map pixels inside each aperture
4. **Access CCF PSF**: SAS provides PSF model for the instrument, energy, and pointing
5. **Compute EEF**: Integrate CCF PSF to the source aperture radius
6. **Compute upper limit**: Apply Bayesian marginalized method (or selected method) per instrument
7. **Correct for EEF**: Divide by EEF for each instrument
8. **Write outputs**: CSV, Excel, diagnostic plots (one row per instrument)

---

## Output Files

| File | Description |
|------|-------------|
| `results_xmm_<obsid>.csv` | Per-instrument upper limits (see [Output Files and Plots](Output-Files-and-Plots)) |
| `results_xmm_<obsid>.xlsx` | Same data in Excel format |
| `eef_xmm_<instr>_<band>.png/pdf` | EEF curve per instrument |
| `regions_xmm_<obsid>.png/pdf` | Source and background regions on the XMM image |
| `uplim_xmm_<band>.png/pdf` | Count-rate upper-limit curve vs. aperture radius |

The regions plot is always generated when `save_plots=True`, regardless of whether the GUI was used.

---

## Configuration Parameters

Key XMM-Newton-specific parameters (see [Configuration Reference](Configuration-Reference) for the full list):

| Parameter | Description | Default |
|-----------|-------------|---------|
| `instruments` | List: `["MOS1"]`, `["MOS2"]`, `["pn"]`, or any combination | `["MOS1","MOS2","pn"]` |
| `energy_band` | Band name or `(e_lo, e_hi)` tuple (keV) | `"full"` |
| `confidence_level` | Statistical confidence level | `0.95` |
| `stat_method` | `"marginalized"`, `"kraft"`, or `"gehrels"` | `"marginalized"` |
| `src_radius_arcsec` | Source aperture radius (arcsec) | — |
| `bkg_radius_arcsec` | Background aperture radius (arcsec) | — |
| `odf_dir` | Path to ODF working directory | — |

---

## Common Issues

- **`cifbuild` fails**: Check that `SAS_CCFPATH` points to a directory containing current CCF files and that `SAS_ODF` is set to the raw ODF directory (not the summary file) at the time `cifbuild` is run.
- **`emproc`/`epproc` find no data**: Verify the ODF inner TAR was fully extracted and that `SAS_ODF` now points to the `*SUM.SAS` file.
- **`eexpmap` fails**: Ensure the attitude file was created with `atthkgen` and that the reference image (`imageset`) was created with the same WCS grid as the event file.

See also [Troubleshooting](Troubleshooting) for more XMM-Newton-specific issues.

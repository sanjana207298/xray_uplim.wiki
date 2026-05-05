# External Software Setup

This page covers the installation and environment configuration for the external astronomy software packages required by each telescope pipeline.

---

## NuSTAR — HEASoft and CALDB

### Install HEASoft

HEASoft is NASA's unified software package for high-energy astrophysics. NuSTAR data reduction requires HEASoft ≥ 6.28.

1. Download the source distribution from:  
   https://heasarc.gsfc.nasa.gov/docs/software/heasoft/
2. Follow the platform-specific build instructions in the download bundle.
3. After installation, initialise HEASoft in your shell:
   ```bash
   export HEADAS=/path/to/heasoft/platform
   source $HEADAS/headas-init.sh
   ```
   Add this to your `~/.zshrc` or `~/.bashrc` so it is set automatically.

### Install / update the NuSTAR CALDB

The NASA CALDB (Calibration Database) provides the PSF, ARF, and vignetting files that `xray_uplim` reads for EEF computation.

```bash
# Full instructions:
# https://heasarc.gsfc.nasa.gov/docs/heasarc/caldb/caldb_install.html

# After downloading caldb.tar.gz:
tar xzf caldb.tar.gz -C /path/to/caldb
```

**Set CALDB environment variables** (add to `~/.zshrc` or `~/.bashrc`):
```bash
export CALDB=/path/to/caldb
export CALDBCONFIG=$CALDB/software/tools/caldb.config
export CALDBALIAS=$CALDB/software/tools/alias_config.fits
```

**Verify:**
```bash
quzcif NUSTAR FPM - - ARF 2020-01-01 0:0:0 -
# Should print a list of ARF filenames — one per energy band
```

### CALDB directory structure used by xray_uplim

```
$CALDB/
└── data/
    └── nustar/
        └── fpm/
            └── bcf/
                ├── arf/      ← ARF files (.arf) — effective area + EEF vs energy
                ├── psf/      ← PSF calibration (.fits) — King-profile parameters
                └── vignet/   ← Vignetting correction (.fits)
```

`xray_uplim` reads the `arf/` files to extract the encircled energy fraction (EEF) at the source off-axis angle and aperture radius. The PSF is modelled as a King profile (Harrison et al. 2013, ApJ 770, 103).

> If `$CALDB` is set in your shell, the GUI's **CALDB directory** field can be left empty.

---

## XMM-Newton — SAS and CCF files

### Install SAS

The Science Analysis System (SAS) is ESA's data reduction package for XMM-Newton.

```bash
# Official installation guide:
# https://www.cosmos.esa.int/web/xmm-newton/sas-installation

# After installation, initialise SAS (add to shell profile):
source /path/to/xmm/sas/setsas.sh

# Or, if installed via conda:
conda activate sas
```

**Minimum SAS version**: 20.0 (older versions may work but are untested).

### Build and set the Current Calibration Files (CCF)

CCF files contain instrument calibration data including the XMM PSF shape used for EEF computation.

```bash
# Navigate to your ODF (Observation Data File) directory
cd /path/to/ODF

# Build the CCF index file for this observation
cifbuild           # requires internet access and SAS

# Point SAS to the resulting CCF index file
export SAS_CCF=$(pwd)/ccf.cif

# Set the CCF data path (directory containing all *.CCF files)
export SAS_CCFPATH=/path/to/ccf    # add to shell profile
```

**Process the ODF** to produce calibrated event files:
```bash
emproc   # MOS processing
epproc   # pn processing
eexpmap  # generate exposure maps
```

### CCF files used by xray_uplim for EEF

```
$SAS_CCFPATH/
├── XRT1_XPSF_*.CCF    ← MOS1 PSF calibration
├── XRT2_XPSF_*.CCF    ← MOS2 PSF calibration
└── XRT3_XPSF_*.CCF    ← pn  PSF calibration
```

`xray_uplim` reads these files to evaluate the XMM PSF (a sum of beta-model components) at the source off-axis angle and compute the EEF at the chosen aperture radius.

> If `$SAS_CCFPATH` is set in your shell, the GUI's **SAS CCF/PSF directory** field can be left empty.

---

## Chandra — CIAO

### Install CIAO (recommended: conda)

```bash
conda create -n ciao \
    -c https://cxc.cfa.harvard.edu/conda/ciao \
    -c conda-forge \
    ciao sherpa ds9 ciao-contrib caldb_main

conda activate ciao
```

CIAO ships its own CALDB — `caldb_main` installs it automatically. Do **not** mix the NuSTAR CALDB with the CIAO CALDB in the same environment.

Alternatively, use the standalone installer:  
https://cxc.cfa.harvard.edu/ciao/download/

**Verify the installation:**
```bash
ciaover
check_ciao_caldb
echo $ASCDS_INSTALL    # should print the CIAO install root
```

### CIAO CALDB structure used internally by aprates

```
$CALDB/
└── data/
    └── chandra/
        └── acis/
            ├── eff2evt/   ← Effective area calibration
            ├── psf/       ← PSF maps (used by aprates for EEF)
            └── ardlib/    ← Detector response library
```

`xray_uplim` does not read these files directly — it calls CIAO's `aprates` tool, which uses them internally.

> If you activated CIAO via conda or the standalone initialiser, the GUI's **CIAO prefix** field can be left empty.

---

## Summary: environment variables

| Variable | Used by | Purpose |
|----------|---------|---------|
| `$CALDB` | NuSTAR (HEASoft), Chandra (CIAO) | Root of the calibration database |
| `$CALDBCONFIG` | HEASoft | Path to `caldb.config` |
| `$CALDBALIAS` | HEASoft | Path to `alias_config.fits` |
| `$HEADAS` | HEASoft | HEASoft installation root |
| `$SAS_CCF` | XMM SAS | Path to `ccf.cif` for current session |
| `$SAS_CCFPATH` | XMM SAS / xray_uplim | Directory containing CCF calibration files |
| `$ASCDS_INSTALL` | CIAO | CIAO installation root |

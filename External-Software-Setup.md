# External Software Setup

**xray_uplim** itself installs via pip (see [Installation](Installation)), but the analysis pipelines for NuSTAR, XMM-Newton, and Chandra require external astronomy software packages. Swift XRT does not require any external software because the PSF calibration file is bundled with xray_uplim.

---

## NuSTAR: HEASoft and CALDB

NuSTAR analysis requires **HEASoft** (the NASA High-Energy Astrophysics Software package) and the **CALDB** (Calibration Database) with current NuSTAR calibration files. xray_uplim reads the NuSTAR 2D PSF FITS images directly from CALDB.

### 1. Install HEASoft

Download the HEASoft source or binary from NASA HEASARC:

```
https://heasarc.gsfc.nasa.gov/docs/software/heasoft/
```

Select your platform. For a source build (recommended for reproducibility):

```bash
./configure --prefix=/usr/local/heasoft
make install
```

After installation, initialise HEASoft in your shell profile (`~/.bashrc` or `~/.zshrc`):

```bash
export HEADAS=/usr/local/heasoft/x86_64-pc-linux-gnu-libc2.XX
source $HEADAS/headas-init.sh
```

Verify:

```bash
fversion
```

### 2. Install CALDB

Install the CALDB infrastructure and the NuSTAR mission files:

```bash
# Install CALDB manager tools
# See: https://heasarc.gsfc.nasa.gov/docs/heasarc/caldb/caldb_install.html

export CALDB=/path/to/caldb
export CALDBCONFIG=$CALDB/software/tools/caldb.config
export CALDBALIAS=$CALDB/software/tools/alias_config.fits
```

Add these exports to your shell profile. Then download the NuSTAR calibration data:

```bash
caldbinfo INST nustar fpma
```

Or use the CALDB update script to keep files current:

```bash
# Download latest NuSTAR calibration
wget -q -nH --cut-dirs=4 -r -l0 -c -N -np -R 'index*' -erobots=off --retr-symlinks \
    https://heasarc.gsfc.nasa.gov/FTP/caldb/data/nustar/
```

xray_uplim specifically requires the NuSTAR CALDB PSF files named `nuXX2dpsfen1` through `nuXX2dpsfen6` (one per energy sub-band). These are 2D FITS image files tabulated as a function of off-axis angle. See [NuSTAR Pipeline](NuSTAR-Pipeline) for how they are used.

### 3. Verify CALDB Access

```bash
quzcif nustar fpma - - PSF 2020-01-01 00:00:00 - -
```

This should return a path to the PSF CALDB file.

---

## XMM-Newton: SAS and CCF

XMM-Newton analysis requires the **Science Analysis System (SAS)** and a current **Current Calibration File (CCF)** database. SAS is used to produce calibrated event files and exposure maps that xray_uplim then reads.

### 1. Install SAS

Download SAS from ESA:

```
https://www.cosmos.esa.int/web/xmm-newton/sas-download
```

Follow the installation guide for your platform. After installation, initialise SAS:

```bash
source /path/to/sas/sas-XX.X.X-Linux/xmmsas_20XX_XXXX/setsas.sh
```

Add this to your shell profile so SAS is available in every session.

Verify:

```bash
sasversion
```

### 2. Install the CCF Database

Set the CCF path in your shell profile:

```bash
export SAS_CCFPATH=/path/to/ccf
```

Download current CCF files from ESA:

```
https://www.cosmos.esa.int/web/xmm-newton/current-calibration-files
```

The CCF path must be set **before** running `cifbuild` (see the full workflow below).

### 3. Full XMM-Newton ODF-to-Event-File Workflow

The following steps take you from a raw ODF (Observation Data File) download to the calibrated event file and exposure map that xray_uplim requires. All commands are run in the same working directory.

**Step 1 — Download the ODF**

Download your observation ODF from the XMM-Newton Science Archive (NXSA):

```
https://nxsa.esac.esa.int/nxsa-web/#search
```

Create a dedicated ODF directory and place the downloaded archive there:

```bash
mkdir obs_0XXXXXXXXXX && cd obs_0XXXXXXXXXX
```

**Step 2 — Untar the downloaded archive**

The NXSA download is a compressed TAR archive containing a second inner `.TAR` file:

```bash
tar xzf <downloaded_file>.tar.gz      # extract outer archive
tar xf  <inner_file>.TAR              # extract inner ODF TAR
```

After this you should see a collection of raw ODF data files (`.FIT`, `.ASC`, etc.) and a summary file.

**Step 3 — Set SAS_ODF to the current directory**

```bash
export SAS_ODF=$(pwd)
```

**Step 4 — Confirm SAS_CCFPATH is set**

Verify that `$SAS_CCFPATH` points to your CCF database:

```bash
echo $SAS_CCFPATH      # should print the CCF directory path
ls $SAS_CCFPATH | head
```

If it is not set, add it to your shell profile and reload:

```bash
export SAS_CCFPATH=/path/to/ccf
```

**Step 5 — Build the CCF index**

```bash
cifbuild
```

`cifbuild` reads the observation metadata from the ODF and selects the calibration files applicable to this specific observation, writing a `ccf.cif` index file in the current directory.

**Step 6 — Set SAS_CCF**

```bash
export SAS_CCF=$(pwd)/ccf.cif
```

**Step 7 — Ingest the ODF metadata**

```bash
odfingest
```

`odfingest` reads the raw ODF files, checks their integrity, and produces a summary file named `<obsid>*SUM.SAS` in the current directory. This file contains structured metadata about all instruments and exposures.

**Step 8 — Update SAS_ODF to point to the summary file**

```bash
export SAS_ODF=$(pwd)/$(ls -1 *SUM.SAS)
```

SAS will now use this summary file rather than the raw ODF directory.

**Step 9 — Instrument-specific event processing**

For MOS cameras (MOS1 and MOS2):

```bash
emproc
```

For the pn camera:

```bash
epproc
```

These commands produce calibrated, merged event files (one per instrument/mode). The output event files are named according to the SAS convention, e.g., `*MOSAEVLI*` for MOS and `*PNEVLI*` for pn. Check SAS documentation for the exact filenames in your SAS version.

**Step 10 — Create the attitude file**

```bash
atthkgen atthkset=attitude.fits
```

The attitude file records the satellite pointing as a function of time and is required by the exposure-map task.

**Step 11 — Create a reference image per instrument**

Use `evselect` to create a filtered reference image (applying standard PI energy, PATTERN, and FLAG cuts). Example for MOS1 in the 0.2–12 keV band:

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

Adjust the expression for MOS2 (`#XMMEA_EM`) and pn (`#XMMEA_EP`, `PATTERN<=4`). The image is used as a reference WCS grid by `eexpmap`.

**Step 12 — Create exposure maps**

```bash
eexpmap \
    eventset=<MOS1_event_file> \
    attitudeset=attitude.fits \
    expimageset=mos1_expmap.fits \
    pimin=200 \
    pimax=12000 \
    imageset=mos1_image.fits
```

Repeat for MOS2 and pn with appropriate PI ranges and event files.

**Step 13 — Run xray_uplim**

Point xray_uplim at the ODF working directory (which now contains the event files and exposure maps):

```bash
xray_uplim-cli --config xmm_config.yaml
```

or launch the GUI:

```bash
xray_uplim
```

and select the event file and exposure map paths produced in the steps above.

---

## Chandra: CIAO and CALDB

Chandra analysis requires **CIAO** (Chandra Interactive Analysis of Observations) and the Chandra **CALDB**. xray_uplim uses the CIAO tool `aprates` as its primary method for Chandra, which calls CALDB PSF calibration internally.

### 1. Install CIAO

Download and install CIAO from the Chandra X-ray Center:

```
https://cxc.cfa.harvard.edu/ciao/download/
```

The recommended installation method uses the `ciao-install` script:

```bash
curl -O https://cxc.cfa.harvard.edu/ciao/download/ciao_install.py
python ciao_install.py
```

Follow the prompts to install CIAO and the Chandra CALDB. After installation, initialise CIAO in your shell:

```bash
source /path/to/ciao/bin/ciao.bash   # bash/zsh
```

Verify:

```bash
ciao
dmstat --help
aprates --help
```

### 2. Verify CALDB

```bash
caldb_info
```

This should report the Chandra CALDB version and path. The Chandra CALDB is used internally by `aprates` during the xray_uplim pipeline run; you do not need to interact with it directly.

### 3. Notes on CIAO Environment

xray_uplim launches `aprates` as a subprocess. The CIAO environment (i.e., the `ciao.bash` initialisation) must be active in the shell from which you run `xray_uplim-cli` or `xray_uplim`. Alternatively, set the `ASCDS_INSTALL` environment variable to point to the CIAO installation directory so that `aprates` can be located on the PATH.

---

## Swift XRT: No External Software Required

Swift XRT analysis in xray_uplim uses a PSF calibration file (`psfconst_xrt.fits`, equivalent to the HEASoft file `swxpsf20010101v004.fits` from Moretti et al. 2005) that is **bundled directly with the xray_uplim package**. No HEASoft installation is needed for Swift XRT.

The Swift XRT event files and exposure maps that xray_uplim reads can be downloaded directly from the Swift-XRT data archive:

```
https://www.swift.ac.uk/swift_live/
```

or the UK Swift Science Data Centre:

```
https://www.swift.ac.uk/user_objects/
```

Pre-processed Swift XRT products (event files, exposure maps, background maps) are provided by UKSSDC as standard pipeline outputs and require no additional processing before use with xray_uplim.

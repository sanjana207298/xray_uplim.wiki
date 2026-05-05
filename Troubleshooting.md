# Troubleshooting

---

## Installation issues

### `qt.qpa.plugin: Could not find the Qt platform plugin 'cocoa'`

**Cause**: PySide6 installed via pip inside a conda environment cannot find the macOS Qt platform plugin.

**Fix**: `xray_uplim` detects this at runtime and sets `QT_QPA_PLATFORM_PLUGIN_PATH` automatically. If the GUI still does not launch, try:

```bash
pip uninstall PySide6 PySide6-Addons PySide6-Essentials
pip install PySide6
```

Or use a pure venv instead of conda for the `xray_uplim` environment.

### `ModuleNotFoundError: No module named 'PySide6'`

**Fix**: Install the GUI extra:
```bash
pip install ".[gui]"
```
The CLI (`xray_uplim-cli`) works without PySide6.

### `ModuleNotFoundError: No module named 'openpyxl'`

**Fix**: Run `pip install openpyxl`, or reinstall the package:
```bash
pip install --force-reinstall .
```

---

## NuSTAR errors

### `EEF computation skipped ... CALDB not found`

**Cause**: `$CALDB` is not set, or the NuSTAR CALDB is not installed.

**Fix**:
```bash
# Check if CALDB is set
echo $CALDB

# If empty, set it (replace with your actual path):
export CALDB=/path/to/caldb
export CALDBCONFIG=$CALDB/software/tools/caldb.config
export CALDBALIAS=$CALDB/software/tools/alias_config.fits

# Verify NuSTAR ARF files are accessible:
quzcif NUSTAR FPM - - ARF 2020-01-01 0:0:0 -
```

The pipeline will still run and produce `CR_marg_aperture` — only `CR_marg_total` (the EEF-corrected result) will be blank.

### `WARNING: source pixel is OUTSIDE the event X/Y range`

**Cause**: The RA/Dec you entered does not fall within the NuSTAR field of view for this observation.

**Fix**: Verify the coordinates using DS9 or `ftlist`:
```bash
ftlist nu{obsid}A01_cl.evt T
# Check RA_PNT, DEC_PNT in the header
```

### `No non-zero exposure-map pixels inside the source aperture`

**Cause**: The source position falls on a chip gap or outside the detector.

**Fix**: Either adjust the source radius slightly, or verify the coordinates. The exposure map can be viewed in DS9 to confirm the chip layout.

---

## Swift errors

### `No exposure map found — using ONTIME`

**Cause**: The standard exposure map file is not present in `xrt/expmap/`.

**Fix**: Generate the exposure map with HEASoft:
```bash
xrtexpomap infile=sw{obsid}xwtw2po_cl.evt \
           attfile=sw{obsid}pat.fits \
           hdfile=sw{obsid}xhd.hk \
           outdir=xrt/expmap/
```

### `EEF computation skipped — psfconst_xrt.fits not found`

**Cause**: The bundled PSF coefficient file is missing from the package installation.

**Fix**: Confirm the package data was installed:
```bash
python -c "
import importlib.resources as r
import xray_uplim.swift
print(list(r.files('xray_uplim.swift').joinpath('data').iterdir()))
"
```

If the file is missing, copy `psfconst_xrt.fits` from your HEASoft installation:
```bash
cp $HEADAS/../../caldb/data/swift/xrt/bcf/psf/psfconst_xrt.fits \
   $(python -c "import xray_uplim.swift; import os; print(os.path.dirname(xray_uplim.swift.__file__))")/data/
```

---

## XMM errors

### `FileNotFoundError: No CCF PSF file found for MOS1`

**Cause**: `$SAS_CCFPATH` is not set, or the CCF files are not present.

**Fix**:
```bash
echo $SAS_CCFPATH
ls $SAS_CCFPATH/XRT1_XPSF_*.CCF
```

If the CCF files are missing, download them for your observation:
```bash
cd /path/to/ODF
cifbuild     # requires SAS and internet access
export SAS_CCF=$(pwd)/ccf.cif
```

### `No EXPMAP file found matching pattern *EXPMAP*`

**Cause**: The exposure map was not generated, or `data_dir` is not the ODF working directory.

**Fix**: Generate exposure maps with SAS:
```bash
eexpmap eventset=*MIEVLI*.FTZ imageset=mos1_expmap.fits \
        attitudeset=*ATTTSR*.FTZ withvignetting=yes \
        pimin=500 pimax=2000
```

---

## Chandra errors

### `CIAO not found — cannot run aprates`

**Cause**: CIAO is not initialised in the current shell.

**Fix**:
```bash
conda activate ciao
# or
source /path/to/ciao/bin/ciao.sh

# Verify:
ciaover
```

### `chandra_repro failed`

**Cause**: The Level-2 event file is not in the expected location, or CALDB is not accessible.

**Fix**:
```bash
conda activate ciao
check_ciao_caldb    # verifies CALDB integrity
ls base_path/{obsid}/primary/acisf*.fits.gz
```

Make sure you downloaded the observation from the Chandra archive in the standard directory layout.

---

## Plot issues

### Plots are blank or very sparse

**Cause**: The source has very few counts (0–3) — this is typical for a non-detection. A sparse radial profile is expected.

**Cause 2**: The source position is wrong. Check the region image (`regions_*.png`) and confirm the source aperture is at the right place.

### `ImportError: cannot import name 'radial_profile' from 'xray_uplim.plots'`

**Fix**: Reinstall the package:
```bash
pip install --force-reinstall ".[gui]"
```

---

## Statistical questions

### The upper limit seems very large

Check:
1. **t_eff** — is it in seconds (not kiloseconds)? Values of ~1000–100000 s are typical.
2. **Area ratio** — a very small α (< 0.001) inflates the upper limit because the background is poorly constrained. Consider reducing the background region size or switching to a manually placed background circle.
3. **EEF** — if EEF is very small (<0.3), the total-source upper limit will be much larger than the aperture limit. Verify the source is on-axis or increase the aperture radius.

### Marginalized UL is larger than Gehrels UL

This is unusual but can happen at very low N_src (0 or 1) when N_bkg is also very small, because the background uncertainty is large and the marginalized result is more conservative than the Gehrels approximation in this regime.

### Why is CR_marg_total = CR_marg_aperture / EEF?

Yes — these are mathematically equivalent (see [Statistical Methods](Statistical-Methods) §6). Both are printed in the output; they will always agree numerically.

---

## Getting help

If you encounter an error not listed here, please open an issue on GitHub with:
- The full terminal output (copy-paste the Python traceback)
- Your operating system and Python version (`python --version`)
- The telescope, obsid, and energy band you were using
- Whether you were using the GUI or CLI

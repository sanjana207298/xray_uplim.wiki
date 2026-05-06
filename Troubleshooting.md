# Troubleshooting

This page lists common issues encountered when running **xray_uplim**.

---

## General / Installation Issues

### `xray_uplim: command not found`

**Cause**: The pip entry points were not installed, or the Python environment is not activated.

**Fix**:

1. Make sure the correct conda environment or venv is active:
   ```bash
   conda activate xray_uplim   # or: source xray_uplim_env/bin/activate
   ```
2. Verify the installation:
   ```bash
   pip show xray_uplim
   ```
3. If the package is installed but the command is not found, check that the Python environment's `bin/` directory is on your PATH:
   ```bash
   which python
   ```
4. If not installed, install from the repository:
   ```bash
   pip install .
   ```

### GUI does not open (`xray_uplim` command exits immediately)

**Cause**: PySide6 is not installed or no display is available.

**Fix**:

- Install PySide6: `pip install ".[gui]"`
- On a headless server, use the CLI instead: `xray_uplim-cli config.yaml`
- If running over SSH, ensure X11 forwarding is enabled: `ssh -X user@server`

### Upper limit is unexpectedly high

**Likely causes**:

1. **EEF is very small**: The source aperture is much smaller than the PSF half-power radius. Try increasing `src_radius_arcsec`.
2. **Exposure time is short**: Check `t_eff_s` in the CSV output.
3. **Background counts are high**: The background region may include a contaminating source or be too close to bright emission. Move the background aperture to a cleaner region.
4. **Wrong energy band**: The source may emit mainly outside the selected band. Try `"full"` band.

### Upper limit is suspiciously low (possible detection)

If `N_src` significantly exceeds `B_scaled` in the CSV, the source may be detected and a detection significance analysis (rather than an upper limit) is appropriate. xray_uplim is designed for non-detections; always inspect the regions plot to verify the source aperture does not include a detected point source.

---

## NuSTAR Issues

### `CALDB not found` or CALDB environment variables not set

**Cause**: CALDB is not installed or the `$CALDB` environment variable is not set.

**Fix**:

1. Install HEASoft and CALDB following [External Software Setup](External-Software-Setup).
2. Ensure CALDB environment variables are set:
   ```bash
   export CALDB=/path/to/caldb
   export CALDBCONFIG=$CALDB/software/tools/caldb.config
   export CALDBALIAS=$CALDB/software/tools/alias_config.fits
   ```
3. Test CALDB access:
   ```bash
   quzcif NUSTAR FPM - - ARF 2020-01-01 0:0:0 -
   ```

### `FileNotFoundError` for NuSTAR CALDB PSF file

**Cause**: The NuSTAR PSF calibration files (`nuXX2dpsfen1` through `nuXX2dpsfen6`) are not present in the CALDB.

**Fix**: Update the NuSTAR CALDB. The PSF files should be in `$CALDB/data/nustar/fpm/bcf/psf/`. If missing, re-download the NuSTAR calibration data from HEASARC.

### `caldb_dir` override not working

**Fix**: Set `caldb_dir` to the full path of the CALDB root directory (the directory containing `data/`, `software/`, etc.), not the path to a specific calibration file.

### FPMA and FPMB give very different upper limits

**Cause**: This can happen if one module's event file has a different exposure (e.g., due to a gap in telemetry) or if the source has a very different off-axis angle in the two modules.

**Action**: Check `t_eff_s` and `theta_arcmin` for both modules in the CSV output. If exposures differ significantly, consider using the module with the longer exposure.

---

## Swift XRT Issues

### PI channel range mismatch

**Cause**: The energy band specified in keV is converted to PI channel numbers internally. If the event file uses a non-standard PI gain, the counts may be incorrect.

**Action**: Verify the PI-to-energy conversion for your Swift XRT event file. Standard Swift XRT PC mode events use 1 PI unit = 10 eV (PI range 30–1000 for 0.3–10 keV). Check the event file header keywords `TLMIN` and `TLMAX` for the `PI` column.

### Very few source counts despite long exposure

**Possible causes**:

1. The source aperture is too small relative to the Swift XRT PSF (HPD ~18 arcsec on-axis). Try `src_radius_arcsec: 20` or larger.
2. The energy band excludes most of the source emission.
3. The source position is off by a few arcseconds. Check the coordinates against the UKSSDC sky image.

### Background region appears empty (zero counts)

**Cause**: The background aperture may fall off the detector or on a gap/bad column.

**Fix**: Increase `bkg_radius_arcsec` or move `bkg_ra`/`bkg_dec` to a region well within the detector field of view. Inspect the regions plot (`regions_XRT_*.png`) to verify aperture placement.

### `psfconst_xrt.fits` not found

**Cause**: The bundled PSF file was not installed with the package (unusual; may indicate an incomplete installation).

**Fix**:
1. Reinstall xray_uplim from the repository: `pip install --force-reinstall .`
2. Verify the file is present: `python -c "import xray_uplim; print(xray_uplim.__file__)"` then look for `psfconst_xrt.fits` in the package directory.
3. Alternatively, set `psf_file` in the configuration to point to the HEASoft file `swxpsf20010101v004.fits` (available with HEASoft if installed).

---

## XMM-Newton Issues

### `cifbuild` fails with "ODF summary file not found"

**Cause**: `SAS_ODF` is not set correctly, or the ODF was not fully extracted.

**Fix**:

1. Make sure you extracted both the outer `.tar.gz` and the inner `.TAR` file.
2. Set `SAS_ODF` to the ODF working directory (before running `cifbuild`):
   ```bash
   export SAS_ODF=$(pwd)
   ```
3. Verify the ODF files are present: `ls -la` should show `.FIT` and `.ASC` files.

### `cifbuild` fails with "No CCF files found"

**Cause**: `SAS_CCFPATH` is not set or points to an empty or outdated CCF directory.

**Fix**:

1. Set `SAS_CCFPATH`:
   ```bash
   export SAS_CCFPATH=/path/to/ccf
   ```
2. Verify CCF files are present: `ls $SAS_CCFPATH | head`
3. Download current CCF files from ESA if the directory is empty or outdated:
   https://www.cosmos.esa.int/web/xmm-newton/current-calibration-files

### `odfingest` produces no `*SUM.SAS` file

**Cause**: The ODF is corrupt or the extraction was incomplete.

**Fix**: Re-download and re-extract the ODF. Run `odfingest` again after confirming `SAS_ODF` points to the correct working directory.

### `emproc` or `epproc` produces no event files

**Cause**: `SAS_ODF` is still pointing to the raw ODF directory rather than the `*SUM.SAS` file (required after `odfingest`).

**Fix**: Update `SAS_ODF` to point to the summary file:
```bash
export SAS_ODF=$(pwd)/$(ls -1 *SUM.SAS)
```

### `eexpmap` fails with "attitude file not found"

**Cause**: `atthkgen` was not run, or ran in a different directory.

**Fix**: Run `atthkgen atthkset=attitude.fits` in the ODF working directory before running `eexpmap`.

### xray_uplim cannot find the XMM event files

**Cause**: The pipeline searches `data_dir` for files matching `*EMOS1*ImagingEvts.ds`, `*EMOS2*ImagingEvts.ds`, and `*EPN*ImagingEvts.ds` — the standard output filenames from `emproc`/`epproc`. If SAS has not been run, or was run in a different directory, these files will not be found.

**Fix**:
1. Run `emproc` (for MOS) and `epproc` (for PN) in `data_dir`.
2. Set `data_dir` in the configuration to the directory where `emproc`/`epproc` wrote their output.
3. For exposure maps, the pipeline looks for `mos1_expmap.fits`, `mos2_expmap.fits`, `pn_expmap.fits` as canonical names. Run `eexpmap` and name the output accordingly, or the pipeline will attempt broader glob patterns.

### MOS1 and MOS2 upper limits are inconsistent

**Cause**: Expected — MOS1 and MOS2 are independent detectors and can have slightly different exposures, PSF models, and background levels due to different chip layouts.

**Action**: Both instrument rows appear in the CSV. The combined row (if multiple instruments are processed together) reflects the co-added result.

---

## Chandra Issues

### `aprates: command not found`

**Cause**: CIAO is not installed, or the CIAO environment is not initialised.

**Fix**:

1. Initialise CIAO in your shell:
   ```bash
   conda activate ciao   # if installed via conda
   # or:
   source /path/to/ciao/bin/ciao.bash
   ```
2. Verify:
   ```bash
   which aprates
   ciaover
   ```
3. Alternatively, set `ciao_prefix` in the configuration to the CIAO installation directory.
4. If CIAO is not available, set `use_aprates: false` in the configuration to use the Bayesian fallback method.

### `aprates` exits with an error about region format

**Cause**: xray_uplim may be generating region files in a format not accepted by this version of CIAO.

**Fix**:

1. Check the CIAO version: `ciaover`. xray_uplim requires CIAO ≥ 4.15.
2. Update CIAO if you are running an older version.

### `aprates` fallback is used unexpectedly

**Cause**: CIAO is installed but not on the PATH when xray_uplim is run (e.g., CIAO was initialised in a different shell session).

**Fix**: Ensure CIAO is initialised in the same shell session or terminal from which you run `python run_uplim.py` or `xray_uplim-cli`. Add the CIAO initialisation to your shell profile, or set `ciao_prefix` in the configuration.

---
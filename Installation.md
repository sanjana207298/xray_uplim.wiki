# Installation

**xray_uplim** is not on PyPI. Installation is from the cloned repository using `pip install .`, which reads `setup.py` and installs all Python dependencies automatically into your active environment.

External astronomy software (HEASoft, SAS, CIAO) is not installed by pip — see [External Software Setup](External-Software-Setup) for those instructions.

---

## 1. Clone the repository

```bash
git clone https://github.com/yourusername/xray_uplim.git
cd xray_uplim
```

---

## 2. Create a dedicated Python environment (recommended)

**conda:**
```bash
conda create -n xray_uplim python=3.11
conda activate xray_uplim
```

**venv (macOS / Linux):**
```bash
python3 -m venv xray_uplim_env
source xray_uplim_env/bin/activate
```

**venv (Windows):**
```bat
python -m venv xray_uplim_env
xray_uplim_env\Scripts\activate.bat
```

---

## 3. Install the package

All core Python dependencies are installed automatically by pip.

**Core package (CLI only, no GUI):**
```bash
pip install .
```

**With desktop GUI (adds PySide6):**
```bash
pip install ".[gui]"
```

**Editable / development install:**
```bash
pip install -e ".[gui]"
```

Use the editable install if you plan to modify the source — changes take effect immediately without reinstalling.

> **macOS + conda note**: If you see `qt.qpa.plugin: Could not find the Qt platform plugin 'cocoa'` when launching the GUI, this is a known issue with pip-installed PySide6 in conda environments. `xray_uplim` detects and fixes this automatically — no manual action needed.

---

## Python dependencies

These are all installed automatically by `pip install .`:

| Package | Version | Purpose |
|---------|---------|---------|
| numpy | ≥ 1.21 | Array maths |
| scipy | ≥ 1.7 | Statistics, integration |
| astropy | ≥ 5.0 | FITS I/O, coordinate conversion |
| matplotlib | ≥ 3.4 | Plots and interactive region selector |
| openpyxl | ≥ 3.0 | Excel (.xlsx) output |
| pyyaml | ≥ 6.0 | YAML config files (CLI mode) |
| PySide6 | ≥ 6.4 | Desktop GUI *(optional — `pip install ".[gui]"`)* |

---

## Python version

Python ≥ 3.8 is required.

---

## External astronomy software

`xray_uplim` itself installs via pip, but the underlying telescope calibration pipelines require separate software installed outside of Python:

| Telescope | Software | Required for |
|-----------|----------|-------------|
| NuSTAR | [HEASoft](https://heasarc.gsfc.nasa.gov/docs/software/heasoft/) + NuSTAR CALDB | EEF via 2D PSF CALDB files |
| Swift XRT | None | PSF coefficient file bundled with `xray_uplim` |
| XMM-Newton | [SAS](https://www.cosmos.esa.int/web/xmm-newton/sas) ≥ 20 + CCF files | Event processing, exposure maps, PSF calibration |
| Chandra | [CIAO](https://cxc.cfa.harvard.edu/ciao/) ≥ 4.15 | `aprates`, `chandra_repro`, `fluximage` |

See [External Software Setup](External-Software-Setup) for detailed instructions.
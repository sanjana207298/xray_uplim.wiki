# Installation

## Requirements

### Python

Python ≥ 3.8. Python 3.11 is recommended.

### Python packages (auto-installed)

All of the following are installed automatically when you run `pip install .` from the cloned repository:

| Package | Minimum version | Purpose |
|---------|-----------------|---------|
| numpy | ≥ 1.21 | Array maths |
| scipy | ≥ 1.7 | Numerical integration, statistics |
| astropy | ≥ 5.0 | FITS I/O, WCS, coordinate conversion |
| matplotlib | ≥ 3.4 | Diagnostic plots, interactive region selector |
| openpyxl | ≥ 3.0 | Excel (.xlsx) output |
| pyyaml | ≥ 6.0 | YAML config files for `xray_uplim-cli` |

The optional desktop GUI requires **PySide6 ≥ 6.4** (Qt6). Install it separately with `pip install ".[gui]"`.

### External astronomy software

These must be installed separately — they are **not** Python packages:

| Telescope | Software | Required for |
|-----------|----------|--------------|
| NuSTAR | [HEASoft](https://heasarc.gsfc.nasa.gov/docs/software/heasoft/) + NuSTAR CALDB | Exposure maps, EEF via CALDB PSF ARFs |
| Swift | None | PSF coefficient file is bundled with the package |
| XMM-Newton | [SAS](https://www.cosmos.esa.int/web/xmm-newton/sas) ≥ 20 | Event reprocessing, CCF PSF files |
| Chandra | [CIAO](https://cxc.cfa.harvard.edu/ciao/) ≥ 4.15 | `chandra_repro`, `aprates`, `fluximage` |

See [External Software Setup](External-Software-Setup) for detailed installation and environment variable instructions.

---

## Step-by-step installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/nustar_uplim.git
cd nustar_uplim
```

> **Note**: `xray_uplim` is not published on PyPI. It must be installed from the cloned repository.

### 2. Create a dedicated environment (strongly recommended)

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

### 3. Install the package

**CLI only** (no graphical interface):
```bash
pip install .
```

**With desktop GUI** (recommended):
```bash
pip install ".[gui]"
```

**Editable install** (for development — changes to source files take effect immediately):
```bash
pip install -e ".[gui]"
```

After installation, two console scripts are available:
- `xray_uplim` — launches the GUI (falls back to a usage message if PySide6 is missing)
- `xray_uplim-cli` — command-line interface that reads a YAML or JSON config file

---

## Platform notes

| Platform | NuSTAR | Swift | XMM | Chandra |
|----------|--------|-------|-----|---------|
| macOS | ✅ | ✅ | ✅ | ✅ |
| Linux | ✅ | ✅ | ✅ | ✅ |
| Windows | ✅ | ✅ | ⚠️ SAS not officially supported | ❌ CIAO not available |

### macOS + conda Qt issue

If you see `qt.qpa.plugin: Could not find the Qt platform plugin 'cocoa'` when launching the GUI in a conda environment, `xray_uplim` detects and corrects this automatically by setting `QT_QPA_PLATFORM_PLUGIN_PATH` at runtime.

### Linux font

On Linux, the GUI uses the `Liberation Mono` font (with fallback to `DejaVu Sans Mono`). If neither is installed, the default Qt font is used without error.

---

## Verifying the installation

```bash
# Check that the entry points work
xray_uplim-cli --help

# Check that the core package imports cleanly
python -c "import xray_uplim; print(xray_uplim.__file__)"

# Quick function test
python -c "
from xray_uplim.statistics import marginalized_upper_limit
ul = marginalized_upper_limit(n_obs=3, n_bkg_raw=15, area_ratio=0.1,
                               t_eff=5000, confidence=0.9973)
print(f'Upper limit smoke test: {ul:.4e} cts/s')
"
```

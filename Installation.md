# Installation

This page describes how to install **xray_uplim** in a clean Python environment. The package requires Python 3.9 or later and depends on standard scientific Python libraries (NumPy, SciPy, Astropy, Matplotlib).

External astronomy software (HEASoft, SAS, CIAO) is **not** installed by pip; see [External Software Setup](External-Software-Setup) for those instructions.

---

## 1. Create a Python Environment

It is strongly recommended to install `xray_uplim` in an isolated environment to avoid dependency conflicts.

### Option A: conda (recommended)

```bash
conda create -n xray_uplim python=3.11
conda activate xray_uplim
```

Install core scientific dependencies via conda before pip (faster and avoids binary incompatibilities):

```bash
conda install numpy scipy astropy matplotlib
```

### Option B: venv (standard library)

```bash
python3 -m venv xray_uplim_env
source xray_uplim_env/bin/activate   # macOS / Linux
# xray_uplim_env\Scripts\activate    # Windows
```

---

## 2. Install xray_uplim

### From PyPI (stable release)

```bash
pip install xray_uplim
```

### From a Git repository or tarball

If you have received a source tarball (`xray_uplim-X.Y.Z.tar.gz`):

```bash
pip install xray_uplim-X.Y.Z.tar.gz
```

To install directly from the GitHub repository:

```bash
pip install git+https://github.com/your-org/xray_uplim.git
```

### Editable (development) install

Clone the repository and install in editable mode so that source changes take effect immediately without reinstalling:

```bash
git clone https://github.com/your-org/xray_uplim.git
cd xray_uplim
pip install -e .
```

An editable install is useful if you plan to modify the code or contribute changes.

---

## 3. Verify the Installation

After installation, two command-line entry points should be available:

```bash
xray_uplim --version      # launches GUI (or prints version)
xray_uplim-cli --help     # prints CLI help
```

From Python:

```python
import xray_uplim
print(xray_uplim.__version__)
```

If the import succeeds without errors, the package is correctly installed.

---

## 4. Optional Dependencies

| Dependency | Purpose | Install |
|------------|---------|---------|
| `openpyxl` | Writing `.xlsx` output files | `pip install openpyxl` |
| `PyQt5` or `PyQt6` | GUI region selector | Usually bundled; if missing: `pip install PyQt5` |
| `regions` (astropy) | DS9-format region file I/O | `pip install regions` |

The GUI (`xray_uplim` command) requires a working Qt installation. On headless servers, the CLI (`xray_uplim-cli`) is available without Qt.

---

## 5. External Astronomy Software

xray_uplim itself installs via pip, but the underlying telescope calibration pipelines require separate software:

| Telescope | Software | Required for |
|-----------|----------|-------------|
| NuSTAR | HEASoft + CALDB | Accessing 2D PSF CALDB files |
| XMM-Newton | SAS + CCF | Event processing, exposure maps, PSF |
| Chandra | CIAO + CALDB | `aprates` tool |
| Swift XRT | None | PSF file bundled with xray_uplim |

See [External Software Setup](External-Software-Setup) for detailed installation and configuration instructions.

---

## 6. Updating

To update to the latest version:

```bash
pip install --upgrade xray_uplim
```

For an editable install from git:

```bash
cd xray_uplim
git pull
pip install -e .
```
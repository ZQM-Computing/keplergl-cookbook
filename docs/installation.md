# Installation and runtime prerequisites

## Documented reference environment

The README records kepler.gl 0.3.7, Python 3.12.10, and `setuptools==80.9.0` as required because later setuptools releases removed `pkg_resources` used by this version. The examples remain design-only and there is no verified quickstart.

Create a dedicated Python 3.12 environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "setuptools==80.9.0" "keplergl==0.3.7"
python -c "import keplergl; print('keplergl import OK')"
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "setuptools==80.9.0" "keplergl==0.3.7"
python -c "import keplergl; print('keplergl import OK')"
```

This package import check does not validate notebook rendering, browser integration, or the cookbook patterns. Keep this environment isolated; do not modify a shared/fleet virtual environment. Add a full lockfile and clean-machine notebook/browser test before claiming reproducibility.

**Status: version-specific package requirements documented; patterns remain design-only and runtime-unverified.**

## Installation

### Watch this video

[![CRISP-T](https://img.youtube.com/vi/76rVJjUD_4Y/0.jpg)](https://www.youtube.com/watch?v=76rVJjUD_4Y)

* CRISP-T is a Python package that can be installed using pip and used from the command line. Your system should have Python 3.11 or higher and pip installed. You can download and install Python for your operating system [[here|https://www.python.org/downloads/]]. Optionally, CRISP-T can be imported into Python scripts or Jupyter notebooks.

* [[uv|https://docs.astral.sh/uv/]] is recommended, but not necessary.

* [[Installing packages in a virtual environment using pip and venv|https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/]] is recommended if you are not using uv.

## Quickstart (uv or pip)

```bash
# Using uv (recommended for speed)
uv venv
uv pip install crisp-t[ml]

# Using pip directly
python -m venv .venv && source .venv/bin/activate
pip install crisp-t[ml]
```

## Advanced (Optional - Skip to data preparation below)

### Include machine learning features for numeric data analysis (Recommended):

```bash
pip install crisp-t[ml]
```

### If you are doing only textual analysis, a minimal install is possible as below:

```bash
pip install crisp-t
```

### In rare cases, you may need XGBoost for gradient boosting features (Optional):

```bash
pip install crisp-t[xg]
```
* Mac users need to install libomp: `brew install libomp` for XGBoost to work. (Needed only if you want to use XGBoost)


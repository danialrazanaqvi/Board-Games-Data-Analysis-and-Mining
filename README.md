# Data Mining Project Dependencies

This project contains Jupyter notebooks for data understanding, clustering, classification/regression, and pattern mining using the board games dataset.

## Required Python libraries

The notebooks require the following Python packages:

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- scipy
- mlxtend
- tqdm

## Optional packages for notebook use

- notebook or jupyterlab
- ipykernel

## Recommended Python version

- Python 3.8 or newer

## Install instructions

### Option 1: Use the provided `requirements.txt`

1. Open a terminal in this project folder.
2. Create a virtual environment (recommended):

```powershell
python -m venv .venv
```

3. Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

4. Install dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Option 2: Install packages manually

```powershell
python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy mlxtend tqdm
```

### Optional notebook support

```powershell
python -m pip install notebook ipykernel
```

## Running the notebooks

After installing dependencies, you can launch Jupyter Notebook from the project folder:

```powershell
python -m notebook
```

Then open the desired `.ipynb` file in your browser.

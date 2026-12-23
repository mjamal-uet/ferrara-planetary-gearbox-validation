# Validation notebook for the University of Ferrara run-to-failure vibration dataset of a three-stage planetary gearbox

This repository contains the Jupyter notebook `Ferrara_gearbox_validation.ipynb`, which accompanies the Scientific Data
data descriptor *University of Ferrara run-to-failure vibration dataset of a three-stage planetary gearbox*.
It performs the integrity checks, computes the features and spectra, and regenerates all validation figures and tables of the paper.

## Data

The 1006 acquisitions (`Acc_1.mat` ... `Acc_1006.mat`; 20 kHz, 300 s each, five operating conditions) are **not** stored here.
They are deposited on Mendeley Data in three parts (CC BY 4.0):

| Part | Files | DOI |
|---|---|---|
| 1 | `Acc_1` - `Acc_336` | 10.17632/3n94byb6fk.1 |
| 2 | `Acc_337` - `Acc_671` | 10.17632/w76ff4r2jh.1 |
| 3 | `Acc_672` - `Acc_1006` | 10.17632/4kbmt4ht46.1 |

Each file contains `y` (acceleration in g, 6 000 000 samples), `Fs` (20 000 Hz) and `OP` (operating condition 1-5).
Download the three parts and put all `.mat` files in one folder (sub-folders are searched).

## Installation

Python 3.9 or newer is required.

```
pip install -r requirements.txt
```

## Usage

1. Set the folder with the `.mat` files (default: `data` next to the notebook):

   - Linux / macOS: `export FERRARA_DATA_DIR=/path/to/mat/files`
   - Windows (PowerShell): `$env:FERRARA_DATA_DIR = "C:\path\to\mat\files"`

2. Start Jupyter, open `Ferrara_gearbox_validation.ipynb` and choose **Run all**:

   ```
   jupyter notebook Ferrara_gearbox_validation.ipynb
   ```

The first run processes every file and caches the per-file results in `outputs/cache`, so later runs are fast.
Everything the notebook writes goes to the `outputs` folder: figures in `outputs/figures` (PDF and PNG) and the tables
(`*.csv`, `table_*.tex`, `validation_summary.json`) quoted in the paper. These tables are outputs of the notebook and are not part of the data deposit.

Optional environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `FERRARA_DATA_DIR` | `data` | folder with `Acc_*.mat` |
| `FERRARA_OUT_DIR` | `outputs` | output folder |
| `FERRARA_EXPECTED_N` | `1006` | number of acquisitions expected |
| `FERRARA_N_JOBS` | `2` | parallel workers (1 = serial) |
| `FERRARA_BASELINE_START` | `26` | acquisitions per operating condition skipped before the healthy baseline |
| `FERRARA_BASELINE_N` | `20` | acquisitions per operating condition that define the healthy baseline |

## Notes

- The operating condition must be taken from the `OP` variable of each file, not from the hour number: the load cycle OP1 to OP5 is not strictly periodic because the test bench stopped several times.
- The tooth numbers in the notebook were counted on the physical gears.
- Processing all 1006 files needs roughly 1-2 GB of memory per worker; reduce `FERRARA_N_JOBS` if memory is limited.

## Licence

MIT (see `LICENSE`). The data are released under CC BY 4.0.

## Citation

Please cite the data descriptor and the Mendeley Data deposit. The DOI of this code release will be added after archiving on Zenodo.

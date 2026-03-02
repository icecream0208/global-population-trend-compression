# Population and Ozone Time-Series Decomposition (PCA/SVD) 
# (Global Population Trend Compression)
# (Ozone Air Trend Compression)

## Project Overview
This repository contains a portfolio-ready Jupyter notebook project that analyzes multivariate time-series data using PCA and SVD.

Datasets used:
- Global country population trends (1901-2023 matrix form).
- Ozone air pollution station records (Ontario station-year aggregates).

The workflow includes:
- Data ingestion and filtering
- Standardization
- PCA eigendecomposition
- SVD decomposition
- Reconstruction quality checks (residuals and RMSE)
- Visualization of explained variance and fit quality

## Repository Structure
- `pca-svd-analysis.ipynb`: sanitized notebook for public display.
- `requirements.txt`: Python dependencies.
- `.gitignore`: excludes secrets and CSV files.

## Setup
1. Create and activate a virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `pca-svd-analysis.ipynb` and run cells.

## Notes
- The notebook includes outputs and figures from prior execution.
- Data file patterns (`*.csv`) are ignored by default in this repo for cleaner version control.

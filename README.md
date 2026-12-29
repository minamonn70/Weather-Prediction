# Weather Prediction

This project explores historical daily weather observations from Oakland International Airport and uses a Ridge regression model to predict the next day's maximum temperature.

The analysis is contained in `weather_prediction.ipynb`. It loads `Weather_dataset.csv`, cleans and prepares the weather measurements, creates time-based features, trains a chronological train/test split, and evaluates predictions with mean absolute error.

## Project Files

- `weather_prediction.ipynb` - Data cleaning, exploratory analysis, feature engineering, model training, and evaluation.
- `Weather_dataset.csv` - Historical weather data containing 17,767 daily observations from January 1, 1960 through July 23, 2024.
- `environment.yml` - An exported Anaconda environment for the original development setup.

## Dataset

The dataset contains observations for `OAKLAND INTERNATIONAL AIRPORT, CA US`. The notebook primarily uses these fields:

- `PRCP`: Daily precipitation
- `TMAX`: Daily maximum temperature
- `TMIN`: Daily minimum temperature

Missing precipitation values are filled with zero, temperature gaps are forward-filled, and the target is shifted to represent the following day's `TMAX`.

## Requirements

- Windows with Anaconda or Miniconda, or
- Python 3.11+ with `pip`

The notebook requires:

- pandas
- matplotlib
- scikit-learn
- Jupyter Notebook or JupyterLab

## Run with Anaconda

From the project directory in Anaconda Prompt:

```powershell
conda env create -f environment.yml -n weather-prediction
conda activate weather-prediction
jupyter notebook weather_prediction.ipynb
```

If `weather-prediction` already exists or the exported environment cannot be created on your system, create a smaller environment instead:

```powershell
conda create -n weather-prediction python=3.11 pandas matplotlib scikit-learn jupyter
conda activate weather-prediction
jupyter notebook weather_prediction.ipynb
```

## Run with pip

From the project directory:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
py -m pip install --upgrade pip
py -m pip install pandas matplotlib scikit-learn jupyter
jupyter notebook weather_prediction.ipynb
```

If PowerShell blocks virtual environment activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again.

## Using the Notebook

1. Start Jupyter with `jupyter notebook`.
2. Open `weather_prediction.ipynb`.
3. Confirm that `Weather_dataset.csv` is in the same directory as the notebook.
4. Run the cells in order using **Run All** or one cell at a time.

## Model Approach

The notebook creates a prediction target from the next day's maximum temperature, uses a chronological train/test split, and evaluates model accuracy with mean absolute error. It then adds rolling and seasonal features to improve the forecast:

- 30-day rolling average maximum temperature
- Monthly average maximum temperature
- Day-of-year average maximum temperature

The final model is a Ridge regression model with `alpha=0.1`.

## Notes

- Keep the notebook and CSV in the same project directory because the notebook uses the relative path `Weather_dataset.csv`.
- The notebook output includes cached results and plots. Re-running it from the first cell reproduces the analysis.

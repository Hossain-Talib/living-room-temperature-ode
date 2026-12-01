# Dataset Information

## Dataset Source

This project uses the **Appliances Energy Prediction Dataset** from the UCI Machine Learning Repository.

Dataset link: https://archive.ics.uci.edu/dataset/374/appliances%2Benergy%2Bprediction

The dataset contains 19,735 observations collected from a residential building in Belgium between January and May 2016, at 10-minute intervals.

## Selected Variables

For this project, I used three variables:

| Variable | Description |
|---|---|
| `date` | Date and time of the measurements |
| `T2` | Living room temperature (°C) |
| `T6` | Outdoor temperature on the north side of the building (°C) |

These variables were selected to investigate the relationship between indoor and outdoor temperature and predict short-term living room temperature changes.

## How to Download the Dataset

The original dataset is not included directly in this repository.

Instead, I provided a Python script named `download_data.py` in the main project folder.

To download the dataset:

1. Install the necessary Python libraries using `requirements.txt`.
2. Run the following command from the main project folder:

   ```bash
   python download_data.py
   ```

The script downloads the original dataset and saves it locally as:

`data/energydata_complete.csv`

## Data Preparation

The dataset is loaded and processed using Python.

The preparation includes:

1. Selecting the `date`, `T2`, and `T6` columns.
2. Checking the timestamps and temperature measurements.
3. Identifying consecutive observations separated by exactly 10 minutes.
4. Calculating the indoor–outdoor temperature difference.
5. Calculating the observed change in indoor temperature between consecutive measurements.

The processed measurements are then used for the mathematical analyses.

## Reference

Candanedo, L. M., Feldheim, V., & Deramaix, D. (2017). *Data driven prediction models of energy use of appliances in a low-energy house*. Energy and Buildings.

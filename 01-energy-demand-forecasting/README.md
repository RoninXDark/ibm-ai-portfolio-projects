# Energy Demand Forecasting with Granite TTM

Zero-shot forecasting notebook for hourly electricity demand using IBM Granite Time Series Foundation Models.

## What This Project Shows

- Loads Spain hourly energy-consumption data from Hugging Face.
- Cleans the timestamp column and fills missing values.
- Uses the latest context window for zero-shot forecasting.
- Runs IBM Granite TinyTimeMixer through `TimeSeriesForecastingPipeline`.
- Visualizes recent history and predicted demand.

## Tech Stack

- Python
- pandas
- PyTorch
- IBM Granite TTM / `granite-tsfm`
- matplotlib

## Run

```bash
pip install -r requirements.txt
jupyter lab energy-demand-forecasting.ipynb
```

The notebook downloads a public dataset and a pretrained model checkpoint on first run.

## Portfolio Notes

This is a compact forecasting project that demonstrates data preparation, model loading, device selection, and visual evaluation without training a custom model.

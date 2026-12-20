# Sunspot Forecasting with Sequence Models

RNN, LSTM, GRU and Mamba models trained in PyTorch to predict the next month's sunspot number from the 48 months before it, on NOAA's monthly sunspot record, which goes back to 1749. Lab 1 of ST: Advanced Machine Learning at the University of New Mexico, spring 2025.

**Write-up:** [Solar Weather Lab: Predicting Sunspot Activity (PDF)](https://calvinstahoviak.com/papers/predicting-sunspot-activity.pdf) &middot; LaTeX source in [`paper/`](https://github.com/cjstahoviak/Predicting-Sunspot-Activity-Paper)

<p align="center">
  <img src="plots/feature_prediction.png" width="760" alt="Line chart of normalized sunspot number over the test months, showing several solar cycles, with the predictions of the four models closely following the true values.">
</p>

## Method

- **Data.** The monthly sunspot number from NOAA's Space Weather Prediction Center, scaled to [0, 1] and cut into 3,266 overlapping windows of 48 months, each labelled with the month that follows it
- **Models.** A simple RNN, an LSTM, a GRU and a Mamba model (the `mambapy` implementation), each trained for 30 epochs on the same split
- **Search.** 28 configurations by hand, varying the number of layers, the hidden size and the learning rate (`mambapy` exposes no hidden size)

## Findings

- **The three recurrent models are effectively tied.** RNN, LSTM and GRU finished within a few percent of each other, with a best RMSE near 0.057 on the normalized series. A single-feature series this regular does not reward the more complex cells.
- **All of them miss the extremes.** Predictions follow the cycles closely but miss the highest peaks and the deepest troughs.
- **Mamba trailed, at an RMSE of about 0.063,** and its predictions trail the true series by a step, as if repeating the last value of each window. That points to a problem in how `mambapy` was set up here, not a verdict on Mamba itself.
- **Loss plateaus after about 10 epochs** for the recurrent models, with no sign of overfitting.

## Repository

| Path | Contents |
|------|----------|
| `notebooks/predicting_subspot_activity.ipynb` | Data download and preprocessing, the four models, training, the hyperparameter search and the plots |
| `notebooks/Example_AdvML_Lab1.ipynb` | The course's starter notebook |
| `plots/` | Predictions, loss curves, RMSE scores, training and inference times, and the search results |
| `report/` | The report as submitted for the course |
| `paper/` | The write-up's LaTeX source (a git submodule) |

## Running

Create the conda environment and run the notebook from the `notebooks/` folder; it downloads the data from NOAA and writes its figures to `plots/`.

```bash
conda env create -f environment.yml
conda activate Solar-Weather-Lab-Predicting-Sunspot-Activity
```

To fetch the write-up source as well, clone with `git clone --recursive`.

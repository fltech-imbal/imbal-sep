# Forecasting SEP proton intensity from proton/electron time series

## data

Within the data folder, there are three sub-folders:
- `all-time-series`, which contains the 44 original, unprocessed time series events
- `dynamic-time-warp-folds`, which splits the data from the folder above into 5 folds
  by comparing the events using Dynamic Time Warping (DTW)
- `preprocessed-folds`, which splits the folds from the folder above into a training,
  validation, and test set, as well as scaling all features such
  that they are scaled between -1 to 1 (0 to 1 if the feature is non-negative)
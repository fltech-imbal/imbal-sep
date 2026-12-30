# Forecasting SEP proton intensity from proton/electron time series

## Dataset

The dataset contains electron and proton time series data from August 2010 to September
2017 obtained by the EPHIN instrument on SOHO at the L1 point. Within the time series
data, we use three channels of proton data (P6.1, P16.4, and P33) and three channels
of electron data (E0.5, E1.8, E4.4). The channels were selected because they have higher
correlation with the target P16.4 channel.

The dataset contains 44 individual time series, each corresponding to an SEP event.
In total, 36 events were designated as the training set, with 39,667 training samples total,
and 8 events were designated as the test set, with, 8,260 samples total. We consider two
regions of the dataset: a more common region with intensities < ln(10), which makes
up a large majority of the data, and a rare region with intensities ≥ ln(10). Of the 39,667
training samples, 36,791 are common (92.7%), and 2,876 are rare (7.3%). In the test set,
there are 6,920 (83.8%) common samples and 1,340 rare samples (16.2%). When using
validation data, the training samples were split into a training subset with 30,781 samples
and a validation set with 8,886 samples

Each sample contains 156 individual features. For each of the 6 channels, 25 features
are intensities from the past 2 hours in 5 minute intervals (from time t - 24 to current
time t). An additional feature for each of the 6 channels is the maximum intensity during
the past 2 hours. The target value is the intensity in the P16.4 channel 30 minutes in
the future (at time t + 6). Before training the models, the dataset was pre-processed in
two steps. First, the natural log of each time series value was taken, since the time series
data is on an exponential scale. Then, the maximum of the absolute values for each feature
in the training set was found, and then each feature column was divided by its corresponding
absolute maximum to normalize each feature to a range of -1 to 1.

## The `data` folder

Within the data folder, there are three sub-folders:
- `all-time-series`, which contains the 44 original, unprocessed time series events
- `dynamic-time-warp-folds`, which splits the data from the folder above into 5 folds
  by comparing the events using Dynamic Time Warping (DTW)
- `preprocessed-folds`, which splits the folds from the folder above into a training,
  validation, and test set, as well as scaling all features such
  that they are scaled between -1 to 1 (0 to 1 if the feature is non-negative)

## Model

The implemented model is a standard multi-layer perceptron.
The number of nodes in each layer is as follows: 128, 128, 128, 64, 64, 64, 32, 32, and finally 1 output unit. All
layers, except the output unit, are proceeded by a ReLU activation. The Adam optimizer
was used to train the model, with a learning rate of 5e-5. MSE loss was used to optimize
the model. In the cases where validation was used, early stopping was implemented with
a patience of 100 epochs.

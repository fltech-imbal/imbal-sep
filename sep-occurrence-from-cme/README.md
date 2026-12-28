# Forecasting SEP occurrence from Coronal Mass Ejection (CME) characteristics

## data

Within the data folder, there are four files:
- `sep_10mev_training_classification.csv`
- `sep_10mev_testing_classification.csv`
- `sep_10mev_training_raw.csv`
- `sep_10mev_testing_raw.csv`

The first two files contain the training and testing data, pre-processed such
that each feature is scaled between -1 to 1 (0 to 1 if the feature is non-negative).
The second two files contain the original features, before pre-processing.
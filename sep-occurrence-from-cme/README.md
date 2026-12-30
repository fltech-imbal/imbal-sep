# Forecasting SEP occurrence from Coronal Mass Ejection (CME) characteristics

## Dataset 

The dataset contains 22 features from CMEs measured between 2010-2017. The
first group of features is directly from the Database Of Notifications, Knowledge, Information
(DONKI) catalog (Community Coordinated Modeling Center, 2026) and the Coordinated
Data Analysis Workshops (CDAW) CME Catalog (CDAW Data Center, 2026). These
features are:

- `DONKI_speed` – The estimated propagation speed of the CME.
- `DONKI_latitude` – The estimated heliographic latitude of the CME source or propagation
direction.
- `DONKI_longitude` – The estimated heliographic longitude of the CME source or
propagation direction.
- `DONKI_half_width` – Half of the estimated angular width of the CME used to characterize
its spatial extent.
- `CDAW_LinearSpeed` – The average CME speed obtained by fitting a straight line
to the height-time measurements.
- `CDAW_MPA` – The measurement position angle at which the CME height-time measurements
are performed.
- `Acceleration` – The rate of change in CME velocity estimated from a quadratic
fit to the height-time measurements.
- `2nd_order_speed_final` – The CME speed obtained from a quadratic fit, evaluated
at the time of the final height measurement.
- `2nd_order_speed_20R` – The CME speed obtained from a quadratic fit, evaluated
when the CME reaches a height of 20 solar radii.
- `CPA` – The central position angle of the CME, used to identify its direction of propagation
in the plane of the sky.
- `Halo` – Indicates whether the CME is observed as a halo event, appearing with
an apparent angular width of 360◦.

The second group of features has historical features derived from the DONKI and
CDAW CME catalogs, and they are:

- `CMEs_in_past_month` – Number of CMEs occurring within the past month.
- `CMEs_in_past_9hours` – Number of CMEs occurring within the past 9 hours.
- `CMEs_with_speed_over_1000_in_past_9hours` – Number of CMEs with a DONKI
speed greater than 1000 km/s in the past 9 hours.
- `max_CME_speed_in_past_day` – The maximum DONKI speed for a CME occurring
within the past day.

The third group of features has features derived from the DONKI and CDAW CME
catalogs that have physical meanings and they are:

- `VlogV` – DONKI speed multiplied by the natural log of the DONKI Speed.
- `log_richardson_value` – Natural log of the connection angle term of the Richardson
model for peak intensity. The term is defined in Appendix A of (Griessler, 2023).
- `log_diffusive_shock` – Natural log of the diffusive shock, defined in Appendix
B of (Griessler, 2023).

The fourth group of features incorporates data outside the DONKI and CDAW catalogs.
These features are:

- `solar_wind_speed` – The measured speed of the ambient solar wind near Earth
at the time of the event.
- `connection_angle_degrees` – The angular separation between the CME source
region and the nominal magnetic connection to Earth.
- `daily_sunspots` – The total daily sunspot count, used as an indicator of overall
solar activity.
- `log_Type2_Viz_Area` – The natural logarithm of the visualization area (frequency
range times duration) of the associated Type II radio burst, representing the extent
of the radio emission.

In the SEP-C dataset, samples with a natural log peak intensity below ln(10) are
classified as non-SEP, and those at or above ln(10) are classified as SEP. The training
set contains 1,531 samples, including 1,501 non-SEP samples (98.0%) and 30 SEP samples
(2.0%). The test set contains 766 samples, including 751 non-SEP samples (98.0%) and
15 SEP samples (2.0%). When validation is used, the 1,531 training samples are split
into 1,225 samples for training and 306 for validation. After normalizing each feature
to have values between 0 and 1, we used the data to train a multi-layer perceptron network.

## The `data` folder

Within the data folder, there are four files:
- `sep_10mev_training_classification.csv`
- `sep_10mev_testing_classification.csv`
- `sep_10mev_training_raw.csv`
- `sep_10mev_testing_raw.csv`

The first two files contain the training and testing data, pre-processed such
that each feature is scaled between -1 to 1 (0 to 1 if the feature is non-negative).
The second two files contain the original features, before pre-processing.

## Model Structure

The implemented model is a standard multi-layer perceptron model. 
The number of nodes in each layer is as follows: 18, 12, 8, 6, and finally 1 output unit.
All layers, except the output unit, are proceeded by a ReLU activation. The output unit
uses a sigmoid activation, producing a probability between 0 and 1 for binary classification.
The model was trained using the binary cross-entropy loss function and the Adam optimizer
with its default learning rate of 10−3. The maximum number of training epochs was set
to 500. In cases where a validation set was used, early stopping was implemented with
a patience of 100 epochs.

## References

- CDAW Data Center. (2026). Coordinated data analysis workshops cme catalog.
https://cdaw.gsfc.nasa.gov/CME list/index.html.
- Community Coordinated Modeling Center. (2026). Space weather database of
notifications, knowledge, information. https://kauai.ccmc.gsfc.nasa.gov/
DONKI/.
- Griessler, D. L. (2023). Forecasting >100 mev sep events and intensity based on
cme and other solar activities using machine learning (Unpublished master’s
thesis). Florida Institute of Technology, Melbourne, Florida.



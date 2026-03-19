# Machine Learning for Seismic Amplitude Prediction
## A Comparative Study of Regression Methods

Applying and comparing machine learning models to predict seismic S-wave 
amplitudes from the Reykjanes Peninsula seismic network, Iceland (2019).

## Overview

The Reykjanes Peninsula sits on the Mid-Atlantic Ridge — one of the most 
seismically active regions in Iceland. This project uses 8,592 station-event 
recordings from 680 seismic events captured by the REYKJANET network to model 
amplitude attenuation without relying on predefined equations. Five regression 
approaches are implemented and compared, along with a neural network built 
from scratch using NumPy.

## Dataset

**Source:** NASPMON Project — Natural Seismicity as a Prospecting and 
Monitoring Tool for Geothermal Energy Extraction  
**DOI:** [10.5281/zenodo.12549120](https://zenodo.org/records/12549120)  
**Network:** REYKJANET (14 broadband seismic stations, Czech Academy of Sciences)  
**Period:** 2019 | **Events:** 680 | **Recordings:** 8,592 station-event pairs  
**Features:** Magnitude, distance, depth, azimuth, station ID  
**Targets:** Acceleration, velocity, and displacement amplitudes (counts)

## Technologies

- Python 3.x
- pandas, NumPy — data processing and feature engineering
- scikit-learn — preprocessing, Linear Regression, Ridge, Random Forest, MLP
- XGBoost — gradient boosting with hyperparameter tuning
- Matplotlib, Seaborn — visualization

## Project Structure
```
notebooks/   - main Jupyter notebook (full pipeline)
data/        - download from Zenodo DOI above and place here
```

## What the Notebook Covers

- Merging six amplitude tables (acceleration, velocity, displacement × 
  horizontal and vertical) into a unified dataset
- Feature engineering: log transformation, circular azimuth encoding 
  (sin/cos + 8-sector categorical), magnitude-distance interaction, 
  HOR/VER component ratios, one-hot encoding of station IDs
- EDA: attenuation patterns, directional dependence, station site effects 
  (27× amplitude variation across stations)
- Train/validation/test split (80/10/10) with StandardScaler fitted on 
  training data only
- Five models compared: Linear Regression, Ridge, Random Forest, XGBoost, 
  Neural Network (sklearn MLP)
- GridSearchCV hyperparameter tuning for XGBoost
- Feature importance analysis
- Neural network implemented from scratch using NumPy (forward pass, 
  backpropagation, mini-batch gradient descent)

## Results

| Model              | Test R² |
|--------------------|---------|
| Random Forest      | 0.924   |
| XGBoost (tuned)    | 0.924+  |
| Neural Network     | 0.915   |
| Linear Regression  | 0.887   |
| Ridge Regression   | 0.887   |

Station identity and distance are the dominant predictors, consistent with 
27× site amplification differences and strong distance-dependent attenuation 
(r = −0.83).

## Notes

Final exam project for the Machine Learning course at SoftUni.

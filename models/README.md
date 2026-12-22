# Trained Model and Experimental Configuration

This directory contains the selected trained neural network and the artifacts required for reproducible inference.

## Files

- selected_model.keras: The selected trained ANN model.
- feature_scaler.joblib: The StandardScaler fitted on training data only.
- experiment_config.json: Experimental settings, random seed, dataset splits, and model selection information.

The saved scaler must be applied to input features before making predictions with the trained model.

# Turbofan Engine Remaining Useful Life (RUL) Prediction

## Project Overview
This project was developed for the **Data Mining in Mechanical Sciences course**. The goal is to predict the **Remaining Useful Life (RUL)** of turbofan engines using the **NASA N-CMAPSS** dataset. By estimating when an engine is likely to fail, we can enable predictive maintenance strategies that enhance safety and reduce operational costs.

## Dataset
The dataset used is the **N-CMAPSS (New Commercial Modular Aero-Propulsion System Simulation)** dataset provided by the **NASA Prognostics Data Repository**.

* **Specific File:** `N-CMAPSS_DS01-005.h5`
* **Dataset Download link:** [NASA Prognostics Data Repository](https://phm-datasets.s3.amazonaws.com/NASA/17.+Turbofan+Engine+Degradation+Simulation+Data+Set+2.zip)
* **Citation:** M. Chao, C.Kulkarni, K. Goebel and O. Fink (2021). “Aircraft Engine Run-to-Failure Dataset under real flight conditions”, NASA Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA
* **Description:** The dataset contains run-to-failure trajectories of large commercial turbofan engines. It includes realistic flight conditions, covering climb, cruise, and descent phases.

## Objectives & Motivation
Mechanical systems like aircraft engines degrade over time. Accurate RUL prediction allows for:
1.  **Safety:** Preventing catastrophic failures.
2.  **Cost Efficiency:** Replacing parts only when necessary, rather than on a fixed schedule.
3.  **Operational Efficiency:** Minimizing unscheduled downtime.

## Methodology & Thought Process

### 1. Data Loading & Exploration
* The data is stored in HDF5 format (`.h5`), containing Development (Train) and Test sets.
* Key variables include flight descriptors (`W`), sensor measurements (`X_s`), and auxiliary data (`A`).

### 2. Preprocessing & Strategy
The raw data contains noise and transient phases (takeoff/landing) that can complicate prediction. To handle this, the following steps were taken:

* **Cruise Phase Filtering:** The analysis focuses exclusively on the **cruise phase** (Altitude > 20,000 ft).
    * *Reasoning:* Takeoff and landing introduce significant noise and transient dynamics due to rapid pilot inputs. The cruise phase provides a more stable signal for detecting underlying engine health deterioration.
* **Downsampling:** The data was downsampled from **1Hz to 0.1Hz** (taking every 10th sample).
    * *Reasoning:* This reduces computational load while retaining sufficient temporal information for the cruise phase.
* **Data Cleaning:** Columns with zero variance were dropped as they contribute no information to the model.
* **Standardization:** `StandardScaler` was used to normalize the data, which is essential for many machine learning algorithms.

### 3. Modeling
* **Model:** **XGBoost Regressor** (Extreme Gradient Boosting).
* **Why XGBoost?** It provides a robust baseline for regression tasks and handles tabular sensor data effectively.
* **Hyperparameters:**
    * `n_estimators`: 800
    * `learning_rate`: 0.15
    * `max_depth`: 6
    * `subsample`: 0.8

## Results
* **Metric:** Root Mean Squared Error (RMSE)
* **Performance:** The XGBoost model achieved a test RMSE of approximately **8.21**.

## Future Scope & Improvements
While the current approach yields results for the cruise phase, several improvements could make the model more robust for real-world application:

1.  **Full Trajectory Analysis:** Include the entire flight trajectory (takeoff, cruise, landing) rather than just the cruise phase.
2.  **Physics-Informed Neural Networks (PiNNs):** Use PiNNs to model the specific physics of takeoff and landing, helping the model distinguish between pilot-induced transients and actual engine noise/degradation.
3.  **Advanced Time-Series Models:** Transition from XGBoost to deep learning architectures specifically designed for time-series data, such as **LSTMs (Long Short-Term Memory)**, **GRUs**, or **Transformers**.
4.  **Hyperparameter Tuning:** Implement GridSearch or Bayesian Optimization to fine-tune the model parameters for better accuracy.

# 🌦️ Weather Temperature Prediction Using SimpleRNN

## 📌 Project Overview

This project focuses on predicting daily temperatures using a Simple Recurrent Neural Network (SimpleRNN). Historical weather data is used to train the model to identify sequential patterns and forecast temperatures for the next seven days.

The model uses temperature, humidity, and wind speed as input features to predict future temperature values.

## 🎯 Objectives

- Analyze historical weather data.
- Perform data preprocessing and normalization.
- Convert time-series data into sequential input samples.
- Build and train a SimpleRNN model.
- Evaluate model performance using regression metrics.
- Forecast temperatures for the next seven days.
- Visualize historical and predicted temperature trends.

## 📂 Dataset

**Dataset:** Weather History Dataset (`weatherHistory.csv`)
[https://www.kaggle.com/datasets/muthuj7/weather-dataset](url)

The dataset contains historical weather observations with the following attributes:

- Formatted Date
- Temperature (C)
- Apparent Temperature (C)
- Humidity
- Wind Speed (km/h)
- Wind Bearing (degrees)
- Visibility (km)
- Pressure (millibars)
- Summary
- Daily Summary

### Dataset Preprocessing

The following preprocessing steps were performed:

1. Loaded the weather dataset using Pandas.
2. Explored dataset information and statistical summaries.
3. Checked missing values.
4. Converted hourly weather observations into daily averages.
5. Selected three features:
   - Temperature (C)
   - Humidity
   - Wind Speed (km/h)
6. Normalized the selected features using MinMaxScaler.
7. Created sequences using the previous seven days of weather data.

**Final daily dataset shape:** 4019 rows × 4 columns (including Date).

## 🧠 Model Architecture

A Simple Recurrent Neural Network (SimpleRNN) was developed using TensorFlow and Keras.

### Architecture

| Layer | Configuration |
|---|---|
| Input | 7 days × 3 features |
| SimpleRNN | 64 units, tanh activation |
| Dropout | 0.2 |
| Dense | 1 output neuron |

**Total Parameters:** 4,417

### Model Configuration

- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Evaluation Metric: Mean Absolute Error (MAE)
- Epochs: 50
- Batch Size: 32
- Sequence Length: 7 days

## ⚙️ Project Workflow

1. Import required libraries.
2. Load and explore the dataset.
3. Check missing values.
4. Visualize temperature trends.
5. Convert hourly observations into daily data.
6. Normalize the selected features.
7. Create seven-day input sequences.
8. Split the data into training, validation, and testing sets.
9. Build the SimpleRNN model.
10. Compile the model.
11. Train the model.
12. Visualize training and validation loss.
13. Evaluate model performance.
14. Compare actual and predicted temperatures.
15. Forecast temperatures for the next seven days.
16. Visualize historical and forecasted temperatures.

## 📊 Model Evaluation Results

The model was evaluated using the test dataset.

| Evaluation Metric | Result |
|---|---:|
| RMSE | 1.9414 °C |
| MAE | 1.4923 °C |
| R² Score | 0.9473 |

### Interpretation

- **RMSE:** The root mean squared prediction error is approximately 1.94°C.
- **MAE:** The average absolute prediction error is approximately 1.49°C.
- **R² Score:** The model explains approximately 94.73% of the variation in the test temperature values.

These results indicate good predictive performance on the test dataset.

## 🔮 Next 7 Days Temperature Forecast

The trained SimpleRNN model was used to predict temperatures for the next seven days.

| Day | Predicted Temperature |
|---|---:|
| Day 1 | 0.55 °C |
| Day 2 | 0.98 °C |
| Day 3 | 1.31 °C |
| Day 4 | 1.58 °C |
| Day 5 | 1.81 °C |
| Day 6 | 2.01 °C |
| Day 7 | 2.19 °C |

The predictions indicate a gradual increase in temperature over the forecast period.

**Note:** These are model-generated predictions based on historical patterns, not real-time weather forecasts. Since future humidity and wind speed values are unavailable, their latest observed values are kept constant during recursive forecasting.

## 📈 Visualizations

The project includes the following visualizations:

- Historical temperature trends.
- Missing values heatmap.
- Training and validation loss curves.
- Actual vs. predicted temperature comparison.
- Historical vs. next seven days temperature forecast.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## ▶️ How to Run the Project

1. Open Google Colab.
2. Upload the `weatherHistory.csv` dataset.
3. Import the required Python libraries.
4. Execute the notebook cells sequentially.
5. Perform data preprocessing and sequence generation.
6. Build and train the SimpleRNN model.
7. Evaluate the model and generate temperature predictions.
8. Visualize the results.

## 🚀 Future Improvements

- Include additional weather features.
- Experiment with different RNN architectures.
- Implement LSTM and GRU models for comparison.
- Tune hyperparameters to improve prediction accuracy.
- Use actual future weather inputs for more realistic forecasting.

## 📝 Conclusion

This project demonstrates the application of SimpleRNN for time-series temperature prediction using historical weather data. The model successfully learned sequential patterns from temperature, humidity, and wind speed data and achieved an R² score of 0.9473 on the test dataset.

The seven-day temperature forecast and visualizations demonstrate how recurrent neural networks can be applied to sequential weather data and forecasting tasks.

---

**Project Title:** Building a SimpleRNN Model for Weather Temperature Prediction

**Model:** Simple Recurrent Neural Network (SimpleRNN)

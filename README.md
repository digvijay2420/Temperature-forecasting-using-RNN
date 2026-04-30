# Temperature-forecasting-using-RNN

## This project implements a Simple Recurrent Neural Network (RNN) using TensorFlow and Keras to perform time-series temperature forecasting.

### Key Features
- **Synthetic Data Generation:** Creates 1,000 days of temperature data incorporating realistic yearly seasonality, a slow long-term trend, weekly variations, and Gaussian noise.
- **Data Preprocessing:** Processes raw time-series data into overlapping input windows (sequence length of 3) and applies Min-Max Scaling to normalize values between 0 and 1.
- RNN Architecture: Utilizes a Sequential model consisting of:
  - A SimpleRNN layer with 32 units and tanh activation for temporal dependency learning.  
  - A Dense hidden layer with 16 units (relu activation).  
  - A linear output layer for temperature regression
- **Performance Tracking:** Optimized using the Adam optimizer and Mean Squared Error (MSE) loss, with $R^2$ score used as a metric to evaluate prediction accuracy.
- **Inference Pipeline:** Includes a dedicated prediction function that handles real-time scaling, model inference, and inverse-scaling to return forecasted temperatures in Celsius

# RNN_experiment_2482450
Classifies human activities (walking, sitting) using an LSTM-RNN trained on noisy smartphone sensor data. This project demonstrates effective time-series analysis and noise filtering using Deep Learning on the raw UCI HAR dataset.
This project implements a Recurrent Neural Network (RNN) using Long Short-Term Memory (LSTM) units to classify human activities based on time-series sensor data.

The model analyzes raw accelerometer and gyroscope signals collected from a smartphone to distinguish between distinct movements such as walking, sitting, and standing. This demonstrates the ability of RNNs to process noisy, real-world data and extract meaningful temporal patterns.
📂 The Dataset

Source: UCI Human Activity Recognition (HAR) Dataset

The dataset consists of recordings from 30 volunteers performing 6 standard activities while carrying a waist-mounted smartphone.

    Inputs: 3-axial linear acceleration and 3-axial angular velocity.

    Noise Factors: Sensor jitter, gravitational variance, and natural human movement irregularity.

    Sampling: Data is pre-processed into fixed-width sliding windows (128 readings/window).

🎯 Objective

To build a "Many-to-One" sequence classification model that predicts the user's activity:

    Walking

    Walking Upstairs

    Walking Downstairs

    Sitting

    Standing

    Laying

🛠️ Tech Stack

    Language: Python 3.x

    Deep Learning Framework: TensorFlow / Keras

    Data Manipulation: NumPy, Pandas, Scikit-Learn

    Architecture:

        Input Layer: (128 time steps, 6 features)

        Hidden Layer: LSTM (64 units) with Dropout (0.5)

        Output Layer: Dense (Softmax activation)

📊 Results

The model achieves an accuracy of approximately 90%+ on the test set, successfully differentiating between dynamic activities (walking) and static activities (sitting/standing) despite the inherent noise in the sensor readings.

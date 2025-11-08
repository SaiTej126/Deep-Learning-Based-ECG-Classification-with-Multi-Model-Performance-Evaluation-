🫀 Deep Learning Based ECG Classification with Multi-Model Performance Evaluation

📘 Project Overview

This project focuses on the automatic classification of heart arrhythmias using ECG (Electrocardiogram) signals. The system leverages both Machine Learning and Deep Learning models to accurately classify heartbeat types from the MIT-BIH Arrhythmia Dataset, reducing manual diagnostic effort and improving accuracy in clinical screening.

🧠 Objectives

1. To preprocess ECG data and remove baseline noise.

2. To balance imbalanced heartbeat classes using resampling.

3. To train and compare multiple ML and DL models for arrhythmia detection.

4. To evaluate model performance using accuracy, precision, recall, and F1-score metrics.

⚙️ Workflow

1. Data Preprocessing

   a. Handled missing values and noise.

   b. Normalized ECG signals and performed resampling to achieve class balance.

2. Feature Extraction

   a. Converted ECG time-series into numerical/matrix features.

   b. Applied signal segmentation and reshaping for CNN/LSTM compatibility.

3. Model Training

   a. Machine Learning models: Logistic Regression, Random Forest, Gradient Boosting.

   b. Deep Learning models:

      1-D CNN: Captures local temporal waveform features.

      Bi-LSTM: Captures long-term temporal dependencies for improved recall.

4. Performance Evaluation

   a. Metrics: Accuracy, Precision, Recall, F1-Score.

   b. Visualizations: Confusion Matrix, Class-wise Distribution, and Heatmaps.

🧩 Model Architectures

🔹 1-D CNN Model

   a. Conv1D layers: (64 filters, kernel sizes 6, 3, 3)

   b. Batch Normalization + MaxPooling

   c. Dense layers: 64 → 32 → Softmax (5 classes)

   d. Training: 5 epochs with early stopping

🔹 Bi-LSTM Model

   a. Two stacked Bidirectional LSTM layers (128 units each)

   b. L2 regularization for overfitting control

   c. Dense layers: 128 → 64 → Softmax(5)

   d. Captures both forward and backward temporal patterns

📊 Results

| Model              | Accuracy | Precision | Recall  | F1-Score |
|--------------------|-----------|------------|----------|-----------|
| Random Forest      | **0.977206** | 0.909827 | 0.873751 | 0.890928 |
| CNN                | 0.971222 | 0.844697 | 0.903695 | 0.870994 |
| Bi-LSTM            | 0.943800 | 0.746600 | **0.911900** | 0.807400 |
| Decision Tree      | 0.929929 | 0.708143 | 0.836828 | 0.760307 |


Key Insights

  a. Class balancing is critical for fair model evaluation.

  b. CNN provides faster training, Bi-LSTM improves sensitivity.

  c. Random Forest performs competitively with deep models.

🚀 Future Work

  a. Hyperparameter tuning and K-Fold Cross-Validation.

  b. CNN + Bi-LSTM hybrid architecture for improved accuracy.

  c. Explainable AI techniques (Grad-CAM, saliency maps).

  d. Inter-patient model evaluation.

🧰 Tech Stack

  a. Languages: Python

  b. Libraries: TensorFlow / Keras, NumPy, Pandas, Matplotlib, Scikit-learn, Seaborn

  c. Environment: Google Colab / Jupyter Notebook

  d. Dataset: MIT-BIH Arrhythmia Database

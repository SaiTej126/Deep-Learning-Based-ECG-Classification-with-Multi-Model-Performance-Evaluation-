🫀 Deep Learning Based ECG Classification with Multi-Model Performance Evaluation
📘 Project Overview

This project focuses on the automatic classification of heart arrhythmias using ECG (Electrocardiogram) signals. The system leverages both Machine Learning and Deep Learning models to accurately classify heartbeat types from the MIT-BIH Arrhythmia Dataset, reducing manual diagnostic effort and improving accuracy in clinical screening.

🧠 Objectives

To preprocess ECG data and remove baseline noise.

To balance imbalanced heartbeat classes using resampling.

To train and compare multiple ML and DL models for arrhythmia detection.

To evaluate model performance using accuracy, precision, recall, and F1-score metrics.

⚙️ Workflow

Data Preprocessing

Handled missing values and noise.

Normalized ECG signals and performed resampling to achieve class balance.

Feature Extraction

Converted ECG time-series into numerical/matrix features.

Applied signal segmentation and reshaping for CNN/LSTM compatibility.

Model Training

Machine Learning models: Logistic Regression, Random Forest, Gradient Boosting.

Deep Learning models:

1-D CNN: Captures local temporal waveform features.

Bi-LSTM: Captures long-term temporal dependencies for improved recall.

Performance Evaluation

Metrics: Accuracy, Precision, Recall, F1-Score.

Visualizations: Confusion Matrix, Class-wise Distribution, and Heatmaps.

🧩 Model Architectures
🔹 1-D CNN Model

Conv1D layers: (64 filters, kernel sizes 6, 3, 3)

Batch Normalization + MaxPooling

Dense layers: 64 → 32 → Softmax (5 classes)

Training: 5 epochs with early stopping

🔹 Bi-LSTM Model

Two stacked Bidirectional LSTM layers (128 units each)

L2 regularization for overfitting control

Dense layers: 128 → 64 → Softmax(5)

Captures both forward and backward temporal patterns

📊 Results
Model	Accuracy	Precision	Recall	F1-Score
Logistic Regression	~93%	Balanced	Balanced	–
Random Forest	97.7%	High	High	Strong baseline
CNN	~95%	Best precision	Stable	–
Bi-LSTM	~94–95%	Strong recall	Excellent for rare arrhythmias	–
Key Insights

Class balancing is critical for fair model evaluation.

CNN provides faster training, Bi-LSTM improves sensitivity.

Random Forest performs competitively with deep models.

🚀 Future Work

Hyperparameter tuning and K-Fold Cross-Validation.

CNN + Bi-LSTM hybrid architecture for improved accuracy.

Explainable AI techniques (Grad-CAM, saliency maps).

Inter-patient model evaluation.

🧰 Tech Stack

Languages: Python

Libraries: TensorFlow / Keras, NumPy, Pandas, Matplotlib, Scikit-learn, Seaborn

Environment: Google Colab / Jupyter Notebook

Dataset: MIT-BIH Arrhythmia Database

# EnergyPredictAI
# ⚡ PowerNet: ANN-Based Energy Output Predictor

A Deep Learning project that predicts **power plant energy output** using an **Artificial Neural Network (ANN) built with PyTorch**.

This project helped translate theoretical concepts of neural networks—such as **weights, loss functions, and backpropagation**—into a working deep learning model.

---

## 📌 Project Overview

Power plants generate electricity based on several environmental conditions.  
This project builds an **ANN regression model** to predict **energy output** using the following features:

- Temperature
- Exhaust Vacuum
- Ambient Pressure
- Relative Humidity

The model learns patterns from historical data and predicts the **power output of the plant**.

---

## 🛠 Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## 📊 Project Workflow

1. **Data Loading**
   - Imported dataset using **Pandas**

2. **Data Exploration**
   - Checked dataset structure and feature distribution

3. **Feature Preparation**
   - Selected input variables:
     - Temperature
     - Vacuum
     - Pressure
     - Humidity

4. **Train-Test Split**
   - Split dataset into **training and testing sets**

5. **Feature Scaling**
   - Applied **StandardScaler** for normalization

6. **Data Conversion**
   - Converted dataset into **PyTorch tensors**

7. **Dataset & DataLoader**
   - Used **TensorDataset and DataLoader** for batching

8. **Model Architecture**
   - Built an **Artificial Neural Network using PyTorch**
   - Implemented with `nn.Module` and `nn.Sequential`

9. **Model Training**
   - Optimizer: **Adam**
   - Loss Function: **Mean Squared Error (MSE)**

10. **Model Evaluation**
    - Monitored **training and validation loss**

11. **Visualization**
    - Plotted the **learning curve using Matplotlib**

12. **Model Saving**
    - Saved the **best-performing model**

---

## 🧠 Neural Network Architecture

Example structure of the ANN:

```
Input Layer (4 Features)
        ↓
Hidden Layer
        ↓
Hidden Layer
        ↓
Output Layer (Energy Output)
```

---

## 📈 Results

The model successfully learns patterns from environmental conditions and predicts **power plant energy output** with regression.

Performance is evaluated using **Mean Squared Error (MSE)** during training and validation.

---

## 📂 Project Structure

```
PowerNet-ANN-Energy-Predictor
│
├── 23_1ANNRegression.ipynb   # Jupyter notebook with full implementation
├── model.pth                 # Saved trained model
├── dataset.csv               # Dataset used for training
└── README.md                 # Project documentation
```

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Add more hidden layers
- Try other architectures (Deep Neural Networks)
- Implement model evaluation metrics (MAE, RMSE, R²)
- Deploy as a web application

---

## 🎯 Learning Outcomes

Through this project I learned:

- Implementing **ANNs using PyTorch**
- Converting theoretical deep learning concepts into code
- Data preprocessing for machine learning
- Model training and optimization
- Tracking and visualizing training performance

---

## 👨‍💻 Author

**Your Name**

Passionate about **Artificial Intelligence, Machine Learning, and Deep Learning**.

Currently exploring how neural networks can solve real-world problems.

---

⭐ If you found this project interesting, feel free to **star the repository**!

# 🧠 Neural Network From Scratch Using PyTorch

> Build a Neural Network from scratch using only PyTorch tensors and Autograd to understand how neural networks actually learn.

![Architecture](images/architecture.png)

---

## 📖 Overview

This project demonstrates the complete implementation of a **Binary Classification Neural Network** from scratch using **PyTorch**.

Instead of using high-level APIs such as `torch.nn.Linear`, `torch.nn.Sequential`, or `torch.optim`, every important component of the neural network has been implemented manually.

The objective is to understand **what happens behind the scenes during neural network training**, rather than treating deep learning as a black box.

---

# 🎯 Project Objective

> **The primary goal of this project is NOT to achieve the highest possible accuracy.**

This repository is created for **educational purposes**.

The focus is to understand every stage involved in training a neural network, including:

- Forward Propagation
- Weight Initialization
- Bias Initialization
- Sigmoid Activation
- Binary Cross-Entropy (BCE) Loss
- Backpropagation
- Gradient Computation
- Manual Gradient Descent
- Parameter Updates
- Model Evaluation

The reported accuracy simply demonstrates that the implementation works correctly.

**Understanding the complete learning process is far more important than maximizing performance in this project.**

---

# 🚀 Features

- ✅ Neural Network implemented completely from scratch
- ✅ No use of `torch.nn.Linear`
- ✅ No use of `torch.optim`
- ✅ Manual Weight Initialization
- ✅ Manual Bias Initialization
- ✅ Manual Forward Propagation
- ✅ Custom Binary Cross Entropy Loss
- ✅ Automatic Gradient Computation using PyTorch Autograd
- ✅ Manual Gradient Descent Updates
- ✅ Binary Classification
- ✅ Model Evaluation

---

# 📂 Dataset

**Dataset:** Breast Cancer Wisconsin Dataset

This dataset is used to classify tumors as:

- **Malignant (M)**
- **Benign (B)**

Number of Features:

**30 Numerical Features**

Examples:

- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Symmetry
- Fractal Dimension

---

# ⚙️ Data Preprocessing

The following preprocessing steps are performed:

- Remove unnecessary ID column
- Separate Features and Target
- Train-Test Split
- Standardization using StandardScaler
- Label Encoding
- Convert NumPy arrays into PyTorch tensors

---

# 🏗️ Neural Network Architecture

```
Input Features (30)
        │
        ▼
Linear Layer
(z = WX + b)
        │
        ▼
Sigmoid Activation
        │
        ▼
Prediction Probability
        │
        ▼
Binary Cross Entropy Loss
        │
        ▼
Backpropagation
        │
        ▼
Gradient Descent
        │
        ▼
Updated Weights
```

---

# 🔄 Training Pipeline

The training loop performs the following steps during every epoch:

1. Forward Pass
2. Compute Prediction
3. Calculate BCE Loss
4. Compute Gradients
5. Update Weights
6. Update Bias
7. Clear Previous Gradients
8. Repeat

---

# 🛠️ Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-Learn

---

# 📊 Results

The model is evaluated on the test dataset after training.

Evaluation Metric:

- Accuracy

> The reported accuracy should be viewed as a confirmation that the neural network implementation functions correctly rather than as the primary objective of the project.

---

# 📁 Project Structure

```
Neural-Network-From-Scratch-Using-PyTorch/
│
├── Neural_Network_From_Scratch.ipynb
├── README.md
├── requirements.txt
└── images/
    ├── architecture.png
    
```

---

# ▶️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/Neural-Network-From-Scratch-Using-PyTorch.git
```

Go inside the folder

```bash
cd Neural-Network-From-Scratch-Using-PyTorch
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

# 📷 Project Preview

### Architecture

![Architecture](images/architecture.png)

### Output

![Output](images/output.png)

---

# 📚 What I Learned

This project helped me understand:

- How neural networks actually work
- Matrix multiplication inside neural networks
- Forward propagation
- Sigmoid activation
- Binary Cross Entropy Loss
- Backpropagation
- Gradient computation
- Gradient Descent optimization
- Manual parameter updates
- PyTorch Autograd

---

# 🔮 Future Improvements

- Add Mini-Batch Gradient Descent
- Add Multiple Hidden Layers
- Implement Multi-Class Classification
- Add GPU Support
- Compare with PyTorch's built-in modules
- Visualize Training Loss
- Add Confusion Matrix
- Add Precision, Recall and F1 Score

---

# 🤝 Contributions

Contributions, suggestions, and improvements are welcome.

Feel free to open an Issue or submit a Pull Request.

---

# 📬 Contact

**Deepak Kumar Varshney**

LinkedIn: https://www.linkedin.com/in/deepak-kumar-varshney-7a627a272/

Kaggle:
https://www.kaggle.com/code/deepakvarshney1245/neural-network-from-scratch-using-pytorch




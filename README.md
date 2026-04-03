# 👗 Fashion MNIST Classification

A deep learning project that classifies fashion items from the **Fashion MNIST dataset** using a Neural Network built with **TensorFlow/Keras**.

---

## 📌 Overview

This project builds and trains a fully connected neural network to recognize 10 categories of clothing and accessories from grayscale images. It covers data preprocessing, model building, training, evaluation, and prediction visualization.

---

## 🗂️ Dataset

- **Source:** `keras.datasets.fashion_mnist` (built-in Keras dataset)
- **Total Samples:** 70,000 images (28×28 grayscale)

| Split      | Samples |
|------------|---------|
| Training   | 55,000  |
| Validation | 5,000   |
| Test       | 10,000  |

**10 Class Labels:**

| Label | Class       |
|-------|-------------|
| 0     | T-shirt/top |
| 1     | Trouser     |
| 2     | Pullover    |
| 3     | Dress       |
| 4     | Coat        |
| 5     | Sandal      |
| 6     | Shirt       |
| 7     | Sneaker     |
| 8     | Bag         |
| 9     | Ankle boot  |

---

## 🏗️ Model Architecture

```
Input Shape: (28, 28)
      ↓
  Flatten Layer
      ↓
  Dense(300, activation='relu')
      ↓
  Dense(100, activation='relu')
      ↓
  Dense(10, activation='softmax')
```

---

## ⚙️ Training Configuration

| Parameter | Value                          |
|-----------|--------------------------------|
| Loss      | Sparse Categorical Crossentropy |
| Optimizer | SGD                            |
| Metric    | Accuracy                       |
| Epochs    | 30                             |

---

## 📊 Results

- Training and validation **accuracy/loss curves** plotted over 30 epochs
- Model evaluated on the **test set** using `model.evaluate()`
- **Sample predictions** visualized on 3 test images with class names

---

## 🔧 Requirements

Install dependencies with:

```bash
pip install tensorflow numpy matplotlib pandas
```

| Library      | Purpose                        |
|--------------|--------------------------------|
| tensorflow   | Model building & training      |
| numpy        | Numerical operations           |
| matplotlib   | Visualization                  |
| pandas       | Plotting training history      |

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/fashion-mnist-classification.git
   cd fashion-mnist-classification
   ```

2. **Install dependencies**
   ```bash
   pip install tensorflow numpy matplotlib pandas
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook MNIST_Fashion_Dataset.ipynb
   ```

   Or open directly in **Google Colab**:
   
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

---

## 📁 File Structure

```
fashion-mnist-classification/
├── MNIST_Fashion_Dataset.ipynb   # Main Jupyter Notebook
├── my_fashion_mnist.png          # Model architecture diagram
└── README.md                     # Project documentation
```

---

## 🔍 Project Workflow

1. **Load Data** — Load Fashion MNIST via Keras
2. **Preprocess** — Normalize pixel values to [0, 1]
3. **Visualize** — Display sample images with class labels
4. **Build Model** — Define Sequential Dense neural network
5. **Train** — Fit model with validation split over 30 epochs
6. **Evaluate** — Assess performance on test set
7. **Predict** — Run inference on new/unseen images

---

## 📈 Training Curves

Training and validation accuracy/loss are plotted using `pandas` and `matplotlib` after training, giving a clear view of model convergence and potential overfitting.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

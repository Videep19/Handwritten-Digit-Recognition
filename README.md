Handwritten Digit Recognition using Machine Learning

This project implements handwritten digit classification using classical machine learning algorithms on the **MNIST dataset**. The goal is to compare different models and evaluate their performance in recognizing digits (0–9).

## 📌 Project Overview

Handwritten digit recognition is a fundamental problem in computer vision and machine learning. In this project, we:

* Use the **MNIST dataset** (28x28 grayscale images of digits)
* Apply multiple ML algorithms
* Compare their accuracy and performance

##  Features

* Automatic dataset loading using TensorFlow
* Data preprocessing (flattening + normalization)
* Implementation of multiple ML models:

  * K-Nearest Neighbors (KNN)
  * Decision Tree
  * Support Vector Machine (SVM)
  * Logistic Regression
* Model evaluation using accuracy score
* Clean and modular code structure

---

## 🛠️ Tech Stack

* Python
* NumPy
* Matplotlib
* Scikit-learn
* TensorFlow / Keras

---

## 📂 Project Structure

```
├── ELC_Handwritten Digit Recognition.ipynb
├── README.md
```

---

## 📊 Dataset

This project uses the **MNIST dataset**, which contains:

* 60,000 training images
* 10,000 testing images
* Image size: 28 × 28 pixels

Dataset is automatically loaded using:

```python
from tensorflow.keras.datasets import mnist
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Videep19/Handwritten-Digital-Recognition
cd Handwritten-Digit-Recognition
```

### 2. Install dependencies

```bash
pip install numpy matplotlib scikit-learn tensorflow
```

---

## ▶️ Usage

Run the Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
ELC_Handwritten Digit Recognition.ipynb
```

---

## 🧪 Workflow

1. Load dataset using TensorFlow
2. Preprocess data:

   * Normalize pixel values
   * Flatten images into vectors
3. Train models:

   * KNN
   * Decision Tree
   * SVM
   * Logistic Regression
4. Evaluate models using accuracy

---

## 📈 Results

Each model is evaluated based on accuracy. Typically:

* **SVM / Logistic Regression** → High accuracy
* **KNN** → Good but slower
* **Decision Tree** → Faster but less accurate

---

## 💡 Future Improvements

* Add deep learning (CNN) for higher accuracy
* Hyperparameter tuning
* Add confusion matrix visualization
* Deploy as a web app

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit a pull request.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 👤 Author

* Videep

---

## ⭐ Acknowledgements

* MNIST Dataset
* Scikit-learn
* TensorFlow



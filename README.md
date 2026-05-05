# 🧠 MNIST Digit Classifier (CNN - Keras)

A Convolutional Neural Network (CNN) built using TensorFlow/Keras to classify handwritten digits from the MNIST dataset.

---

## 📌 Overview

This project implements a deep learning model for recognizing handwritten digits (0–9).
It demonstrates the use of convolutional layers for feature extraction and dense layers for classification.

---

## ✨ Features

* 🧠 CNN-based architecture
* 📊 Trained on MNIST dataset
* 🎯 Multi-class classification (10 classes)
* ⚡ Fast training with TensorFlow/Keras
* 📈 Model evaluation on test data

---

## 🏗️ Model Architecture

* Conv2D (32 filters, 3x3)
* MaxPooling (2x2)
* Conv2D (64 filters, 3x3)
* MaxPooling (2x2)
* Flatten
* Dropout (0.5)
* Dense (Softmax output)

---

## 📊 Dataset

* MNIST handwritten digits dataset
* 60,000 training images
* 10,000 test images
* Image size: 28x28 grayscale

---

## ⚙️ Installation

```bash id="qpgx0d"
git clone https://github.com/YOUR_USERNAME/mnist-digit-classifier-cnn.git
cd mnist-digit-classifier-cnn
pip install -r requirements.txt
```

---

## 🚀 Usage

```bash id="v3r1xj"
python main.py
```

---

## 📈 Training

* Optimizer: Adam
* Loss: Categorical Crossentropy
* Epochs: 15
* Batch size: 128

---

## 📌 Output

The model prints:

* Test Loss
* Test Accuracy

Example:

```id="n3d87p"
Test loss: 0.03
Test accuracy: 0.99
```

---

## ⚠️ Limitations

* Based on standard MNIST dataset (not real-world data)
* No hyperparameter tuning
* No model saving/loading

---

## 🔮 Future Improvements

* Add model saving (`model.save`)
* Visualize predictions
* Add confusion matrix
* Try deeper architectures
* Deploy as a web app (Flask / FastAPI)

---

## 🛠️ Technologies

* Python
* TensorFlow / Keras
* NumPy

---

## 📚 Learning Outcomes

* Understanding CNNs
* Image preprocessing
* Model training & evaluation
* Deep learning workflows

---

## 👨‍💻 Author

Developed as a deep learning practice project.

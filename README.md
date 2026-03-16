# 🦠 Chickenpox Detector

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A lightweight and efficient computer vision application designed to detect the presence of chickenpox from images. This project leverages the **MobileNetV2** architecture, making it highly optimized for fast, accurate inference even on devices with limited computational resources.

---

## ✨ Features

* **High Efficiency:** Powered by MobileNetV2, ensuring quick image processing and low latency.
* **Accurate Classification:** Trained to effectively distinguish between positive and negative cases of chickenpox.
* **Lightweight Deployment:** Suitable for edge devices, mobile platforms, or standard web deployments.

---

## 🏗️ Tech Stack

* **Deep Learning Framework:** TensorFlow / Keras *(Change to PyTorch if applicable)*
* **Model Architecture:** MobileNetV2
* **Language:** Python 3.x
* **Libraries:** NumPy, OpenCV, Matplotlib, scikit-learn

---

## 🧠 Model Architecture

This project utilizes **MobileNetV2** as its backbone feature extractor. MobileNetV2 relies on an inverted residual structure and linear bottlenecks, which drastically reduces the parameter count and computational cost while maintaining state-of-the-art accuracy for image classification tasks.



### Training Details
* **Transfer Learning:** Initialized with pre-trained weights from ImageNet.
* **Dataset:** *(Insert a brief description of your dataset here, e.g., "A custom dataset of 2,000 images split into 80% training and 20% validation.")*
* **Preprocessing:** Images were resized to `224x224` and normalized before being fed into the network.
* **Fine-Tuning:** *(Mention if you froze the base layers or fine-tuned the entire network, and what optimizer/learning rate you used).*

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python 3.8+ installed. It is recommended to use a virtual environment.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/yourusername/chickenpox-detector.git](https://github.com/yourusername/chickenpox-detector.git)
    cd chickenpox-detector
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    # On Windows:
    venv\Scripts\activate
    # On macOS/Linux:
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

---

## 💻 Usage

To run the detector on a sample image, execute the following command in your terminal:

```bash
python detect.py --image path/to/your/test_image.jpg

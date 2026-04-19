# EfficientNet Image Classification (B0, B1, B7)

This project demonstrates how to use pretrained EfficientNet models from TensorFlow/Keras for image classification.

We use:

* EfficientNetB0
* EfficientNetB1
* EfficientNetB7

All models are loaded with **ImageNet pretrained weights** to predict objects in an input image.

---

## 📌 Features

* Uses pretrained models (no training required)
* Supports multiple EfficientNet variants
* Performs image preprocessing
* Displays top predictions with probabilities

---

## 🛠️ Tech Stack

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/efficientnet-image-classification.git
cd efficientnet-image-classification
```

### 2. Install dependencies

```bash
pip install tensorflow opencv-python numpy matplotlib
```

---

## ▶️ Usage

Run the script:

```bash
python main.py
```

Make sure you have an image file (e.g., `cat.avif`) in the project folder.

---

## 🧠 How It Works

1. Load pretrained EfficientNet model:

```python
from tensorflow.keras.applications import EfficientNetB0

model = EfficientNetB0(weights='imagenet')
```

2. Read and preprocess image:

* Resize image
* Convert to array
* Expand dimensions
* Apply preprocessing

3. Make prediction:

```python
prediction = model.predict(img_array)
```

4. Decode predictions:

```python
from tensorflow.keras.applications.imagenet_utils import decode_predictions

decode_predictions(prediction, top=3)
```

---

## 📊 Models Used

| Model          | Input Size |
| -------------- | ---------- |
| EfficientNetB0 | 224x224    |
| EfficientNetB1 | 240x240    |
| EfficientNetB7 | 600x600    |

---

## 📷 Example Output

Example prediction:

```
[('Persian_cat', 0.54),
 ('Egyptian_cat', 0.03),
 ('Angora', 0.01)]
```

---

## ⚠️ Notes

* Models are pretrained on ImageNet dataset
* No training is performed in this project
* Accuracy depends on input image quality

---

## 💡 Future Improvements

* Add custom dataset training
* Build a web app (Streamlit)
* Compare accuracy between models

---

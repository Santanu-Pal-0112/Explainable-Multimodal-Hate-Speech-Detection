# Explainable Multimodal Hate Speech Detection

## Overview

This project presents an Explainable Multimodal Deep Learning framework for detecting hate speech in social media content by jointly analyzing textual and visual information. Traditional hate speech detection systems often rely only on text, which may fail to capture the complete context of posts containing images, memes, or visual symbols. To address this limitation, the proposed model combines image and text features to improve classification performance and contextual understanding.

The framework uses ResNet50 for image feature extraction and LSTM for text feature extraction. The extracted features are fused and passed through dense neural network layers for multiclass hate speech classification. Explainable AI techniques such as LIME and SHAP are incorporated to provide transparency and interpretability of model predictions.

---

## Features

* Multimodal hate speech detection using text and images
* ResNet50-based visual feature extraction
* LSTM-based textual feature extraction
* Feature fusion for contextual understanding
* Explainable AI using LIME and SHAP
* Multiclass classification of hate speech categories
* Visualization of model decisions and feature importance

---

## Dataset

The model is trained on the MMHS150K (Multimodal Hate Speech) dataset containing social media posts with:

* Images
* Associated captions or text
* Hate speech labels

### Categories

* Religion-based Hate Speech
* Age-based Hate Speech
* Gender-based Hate Speech
* Ethnicity-based Hate Speech
* Homophobic Hate Speech
* Non-Hate Content

---

## Model Architecture

### Image Branch

* Input Image (128×128×3)
* ResNet50 (Pre-trained on ImageNet)
* Global Average Pooling
* Dense Layer

### Text Branch

* Tokenization
* Padding
* Embedding Layer
* LSTM Network

### Feature Fusion

* Concatenation of image and text features
* Fully Connected Dense Layers
* Softmax Output Layer

---

## Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn
* LIME
* SHAP

---

## Results

| Model                     | Accuracy |
| ------------------------- | -------- |
| LSTM (Text Only)          | 90.1%    |
| ResNet50 (Image Only)     | 72.4%    |
| Multimodal (Text + Image) | 94.2%    |

The multimodal framework outperformed both text-only and image-only models by leveraging complementary information from both modalities.

---

## Explainable AI

### LIME

LIME highlights important words and image regions that influence classification decisions.

### SHAP

SHAP provides feature importance scores and explains the contribution of individual features toward the final prediction.

These techniques improve transparency and trustworthiness of the model.

---

## Future Improvements

* Integration of BERT and Transformer-based architectures
* Vision Transformer (ViT) for image representation
* Multilingual hate speech detection
* Real-time content moderation
* Video-based multimodal analysis
* Deployment as a web application

---

## Author

Santanu Pal
B.Tech, Computer Science & Engineering
Techno India University

---

## License

This project is intended for educational and research purposes.
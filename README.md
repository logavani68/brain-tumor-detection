# Brain Tumor Detection using CNN

A student project that predicts YES or NO for a tumor in a brain MRI image.

## Dataset
Brain MRI Images for Brain Tumor Detection (Kaggle), 253 images.
https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection

## Method
- Image size: 224 x 224
- Data augmentation: flip, rotation, zoom
- Transfer learning with MobileNetV2
- Output: sigmoid (above 0.50 means YES)

## Tools
Python, TensorFlow, Streamlit, Google Colab

## How to run
pip install -r requirements.txt
streamlit run app.py

## Limitations
The dataset is small, so results may not hold for new images.
This is for learning only, not for medical diagnosis.

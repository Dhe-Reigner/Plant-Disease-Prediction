---
title: Plant Disease Prediction
emoji: 🚀
colorFrom: red
colorTo: red
sdk: docker
app_port: 8501
tags:
- streamlit
pinned: false
short_description: Plant Disease Prediction
license: mit
---

# Welcome to Streamlit!

Edit `/src/streamlit_app.py` to customize this app to your heart's desire. :heart:

If you have any questions, checkout our [documentation](https://docs.streamlit.io) and [community
forums](https://discuss.streamlit.io).
# Plant-Disease-Prediction

🌱 Plant Disease Detection Using CNN

A Deep Learning system for detecting crop diseases from leaf images using Convolutional Neural Networks (CNNs). The model is trained on the PlantVillage Dataset, deployed via Streamlit, and hosted on Hugging Face Spaces.

This project supports the UN Sustainable Development Goal (SDG) 2 – Zero Hunger, by enabling early detection of plant diseases to improve food security.


🚀 Features

🌾 CNN-based image classification

🌐 Streamlit web app for uploading and diagnosing plant leaf conditions

📱 (Optional) Mobile App integration with Rork AI or React Native

☁️ Hosted on Hugging Face Spaces

🔍 Real-time prediction with probabilities

📊 Model training notebook and logs included

🛠 Clean, modular project structure

📚 Dataset

The model uses the PlantVillage Dataset, which contains over 50,000+ labeled images of healthy and diseased leaves across multiple crop types.

Dataset link:
https://www.kaggle.com/datasets/emmarex/plantdisease

🧠 Model Architecture

A custom CNN built using TensorFlow/Keras:

Convolution Layers

MaxPooling Layers

Batch Normalization

Dropout

Dense Layers

Softmax Output

You may also experiment with transfer learning using:

MobileNetV2

EfficientNetB0

ResNet50

🖥️ How to Run Locally
1. Clone the Repository
git clone https://github.com/<your-username>/plant-disease-detection.git
cd plant-disease-detection

2. Install Dependencies
pip install -r requirements.txt

3. Run the Streamlit App
streamlit run app.py


📦 Deployment
🔹 Hugging Face

The same project is deployed at:
https://huggingface.co/spaces/Tabbs/Plant_Disease_Prediction

The Space auto-deploys when you push updates using:

git add .
git commit -m "update"
git push

🔹 GitHub

Simply push to your GitHub remote:

git push github main


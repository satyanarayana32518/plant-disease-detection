🌿 Plant Disease AI Detector

📌 Project Overview
Plant Disease AI Detector is a deep learning-based image classification system that identifies plant diseases from leaf images. The model is built using a Convolutional Neural Network (CNN) and trained on the PlantVillage dataset.
The goal of this project is to help farmers and agricultural researchers detect plant diseases early and reduce crop loss.

🎯 Problem Statement
Plant diseases significantly reduce crop yield and affect farmers' income. Early detection of plant diseases is important, but manual inspection is time-consuming and requires expert knowledge.
This project provides an AI-based solution that can automatically analyze leaf images and classify them as healthy or diseased.

🚀 Solution Approach
We developed a CNN-based deep learning model that:
Takes a leaf image as input
Extracts important features such as spots, color changes, and patterns
Classifies the image into different disease categories
Outputs the predicted disease along with probability scores

📂 Dataset
We used the PlantVillage Dataset, which contains:
50,000+ labeled leaf images
Healthy and diseased samples
Multiple plant species
Disease categories such as:
Healthy
Bacterial Spot
Early Blight
Leaf Rust
Powdery Mildew
Since the dataset is labeled, supervised learning was used.

🧠 Model Architecture (CNN)
The model consists of the following layers:
Input Layer – Receives resized leaf image (e.g., 128x128x3)
Convolution Layers – Extract features like edges and disease spots
ReLU Activation – Adds non-linearity
Max Pooling – Reduces spatial dimensions
Flatten Layer – Converts 2D features to 1D vector
Dense Layer – Performs classification
Softmax Output Layer – Outputs probability for each disease class

🔄 Project Workflow
Data Collection (PlantVillage dataset)
Data Preprocessing:
Resize images
Normalize pixel values
Apply data augmentation (rotation, flipping)
Train-Test Split
CNN Model Training
Model Evaluation (Accuracy, Precision, Recall)
Prediction on new leaf images

📊 Model Performance
High accuracy achieved for common disease classes
Loss decreased and accuracy increased during training
Model outputs probability scores for each disease class

🛠️ Technologies Used
Python
TensorFlow / Keras
NumPy
OpenCV
Matplotlib
VS Code

💻 Backend Contribution
The backend handles:
Loading the trained CNN model
Image preprocessing (resize, normalization)
Running predictions
Returning disease name and confidence score

🌱 Future Improvements
Use advanced architectures like ResNet or MobileNet
Deploy as a mobile application
Real-time camera-based disease detection
Integrate environmental data for better prediction

📌 Conclusion
This project demonstrates how deep learning can be applied in agriculture for automatic plant disease detection. The CNN model successfully classifies leaf images into different disease categories and can support early disease diagnosis.

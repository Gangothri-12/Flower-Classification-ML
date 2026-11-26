# 🌸 Flower Classification using Machine Learning

## 📌 Project Overview
This project focuses on classifying flower images into two categories: Daisy and Dandelion using Machine Learning algorithms.

The project uses image preprocessing techniques to convert flower images into numerical data and trains classification models to identify flower categories.

## 🎯 Project Objectives
- Load and analyze flower images.
- Perform image preprocessing.
- Convert images into numerical arrays.
- Train Machine Learning classification models.
- Evaluate model performance.
- Predict flower categories from images.

## 📊 Dataset Information
- Total Images: 1,025
- Daisy Images: 764
- Dandelion Images: 261
- Image Size: 32 × 32
- Image Type: Grayscale

## ⚙️ Project Workflow
1. Dataset Loading
2. Image Visualization
3. Image Preprocessing
4. Grayscale Conversion
5. Image Resizing
6. Pixel Normalization
7. Label Encoding
8. Train-Test Split
9. Model Training
10. Model Evaluation
11. Flower Prediction

## 🤖 Machine Learning Algorithms
1. K-Nearest Neighbors (KNN)
2. Decision Tree Classifier

## 📈 Model Performance

| Algorithm | Accuracy |
|---|---:|
| KNN | 46.83% |
| Decision Tree | 63.90% |

**Best Performing Model:** Decision Tree Classifier with 63.90% accuracy.

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Pillow (PIL)
- Scikit-learn
- Jupyter Notebook

## 📁 Dataset Structure

```text
dataset/
└── flowers/
    ├── daisy/
    └── dandelion/
```

## ▶️ How to Run
1. Clone or download this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Download and place the flower dataset in the specified folder structure.
4. Open the Jupyter Notebook.
5. Run all cells step by step.
6. View the flower classification results.

## 👩‍💻 Author
**Gangothri Bandaru**

Aspiring Data Scientist | AI & Machine Learning Enthusiast

## ⭐ Conclusion
This project demonstrates how image preprocessing and Machine Learning algorithms can be used for flower image classification. The Decision Tree model achieved better accuracy than KNN in this experiment.

# 🇮🇳 Indian Startup Funding Prediction Using Machine Learning

A Machine Learning project that predicts startup funding trends in India using historical startup funding data. This project includes data preprocessing, exploratory data analysis (EDA), model training, evaluation, visualization, and prediction.

---

# 📌 Project Overview

The objective of this project is to analyze Indian startup funding data and build a Machine Learning model capable of predicting startup funding based on various startup features.

The project demonstrates the complete Machine Learning workflow from data collection to prediction.

---

# 🚀 Features

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Visualization
- Machine Learning Model Training
- Model Evaluation
- Startup Funding Prediction
- Confusion Matrix
- Feature Map Visualization
- Flask API Deployment

---

# 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Flask

---

# 📂 Project Structure

```
IndianStartupFundingPrediction/
│
├── IndianStartup_fixed.ipynb
├── app_flask.py
├── cat_vs_dog_model.h5
├── dataset/
├── images/
│   ├── confusion_matrix.png
│   ├── conv2d_1_features_maps.png
│   ├── conv2d_2_features_maps.png
│   └── conv2d_3_features_maps.png
├── requirements.txt
└── README.md
```

---

# 📊 Dataset

The dataset contains information about Indian startups, including:

- Startup Name
- Industry Sector
- City
- Investment Type
- Investors
- Funding Amount
- Funding Date
- Other startup-related attributes

---

# 🔍 Workflow

1. Import Dataset
2. Data Cleaning
3. Handle Missing Values
4. Encode Categorical Variables
5. Exploratory Data Analysis
6. Feature Selection
7. Train-Test Split
8. Model Training
9. Model Evaluation
10. Prediction
11. Visualization
12. Deployment

---

# 📈 Exploratory Data Analysis

The project includes:

- Distribution of Startup Funding
- Sector-wise Analysis
- City-wise Analysis
- Investor Analysis
- Correlation Heatmap
- Funding Trend Visualization

---

# 🤖 Machine Learning Models

The project can be trained using:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine
- Neural Network (CNN)

---

# 📊 Model Evaluation

Evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

# Confusion Matrix

| Actual | Predicted Positive | Predicted Negative |
|---------|-------------------:|-------------------:|
| Positive | 901 | 110 |
| Negative | 243 | 769 |

The confusion matrix helps evaluate the classification performance of the trained model.

---

# 🖼️ Feature Map Visualization

The CNN model visualizes feature maps from different convolutional layers.

### Conv2D Layer 1

- Edge Detection
- Texture Detection
- Basic Patterns

### Conv2D Layer 2

- Object Parts
- Shapes
- Intermediate Features

### Conv2D Layer 3

- High-Level Features
- Important Regions
- Complex Pattern Recognition

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/IndianStartupFundingPrediction.git
```

Move into the project folder

```bash
cd IndianStartupFundingPrediction
```

Install required libraries

```bash
pip install -r requirements.txt
```

---

# ▶️ Run Jupyter Notebook

```bash
jupyter notebook
```

Open

```
IndianStartup_fixed.ipynb
```

Run all cells sequentially.

---

# ▶️ Run Flask API

```bash
python app_flask.py
```

Server starts at

```
http://127.0.0.1:5000/
```

---

# API Endpoint

## POST

```
/predict
```

### Response

```json
{
    "prediction": "Predicted Funding",
    "confidence": 0.95
}
```

---

# 📦 Requirements

```
numpy
pandas
matplotlib
seaborn
scikit-learn
tensorflow
keras
flask
jupyter
```

Install using

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow keras flask jupyter
```

---

# 📈 Results

- Successfully cleaned the dataset.
- Performed exploratory data analysis.
- Trained Machine Learning model.
- Evaluated performance using confusion matrix.
- Generated predictions.
- Visualized CNN feature maps.

---

# 🔮 Future Improvements

- Use larger datasets.
- Apply Hyperparameter Tuning.
- Implement Deep Learning models.
- Deploy on Streamlit.
- Docker containerization.
- Cloud deployment (AWS, Azure, GCP).

---

# 👩‍💻 Author

**Savitri Naik**

---

# 📄 License

This project is intended for educational and learning purposes.

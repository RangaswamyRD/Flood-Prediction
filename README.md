# Flood Prediction Machine Learning Model

## Project Description

This project develops a comprehensive machine learning solution for flood prediction in Kerala, India, utilizing historical rainfall and environmental data. The system implements and compares five distinct machine learning algorithms—K-Nearest Neighbors (KNN), Logistic Regression (LR), Support Vector Machine (SVM), Decision Tree (DT), and Random Forest (RF)—to determine the most effective model for predicting flood occurrences.

The project encompasses the entire machine learning pipeline, starting with data preprocessing and exploratory data analysis to understand rainfall patterns across different months. It includes feature scaling, model training with cross-validation, performance evaluation using metrics such as accuracy, recall, ROC-AUC scores, and confusion matrices. Additionally, an interactive Tkinter-based graphical user interface (GUI) is provided, allowing users to input real-time environmental parameters and receive instant flood risk predictions using pre-trained models.

Key components include data visualization of monthly rainfall distributions, correlation analysis, and comparative model performance assessment. The GUI supports multiple input parameters like temperature, humidity, wind speed, soil moisture, and more, making it a practical tool for flood risk assessment in the region.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Data](#data)
- [Models](#models)
- [Results](#results)
- [GUI Application](#gui-application)
- [Contributing](#contributing)
- [License](#license)

## Overview
The model analyzes historical rainfall data from Kerala to predict the likelihood of floods. The project includes data preprocessing, exploratory data analysis, model training, evaluation, and a user-friendly GUI for real-time predictions.

## Features
- Data analysis and visualization of rainfall patterns
- Implementation of multiple ML algorithms for comparison
- Model evaluation using accuracy, recall, ROC-AUC scores, and confusion matrices
- Interactive Tkinter GUI for flood prediction
- Support for various environmental parameters as input

## Requirements
- Python 3.x
- Libraries:
  - numpy
  - pandas
  - scikit-learn
  - matplotlib
  - seaborn
  - tkinter (usually included with Python)
  - Pillow (PIL)
  - joblib

## Installation
1. Clone the repository from GitHub:
   ```
   git clone https://github.com/RangaswamyRD/Flood-Prediction.git
   ```
   Or download the repository as a ZIP file and extract it.
2. Install the required libraries:
   ```
   pip install numpy pandas scikit-learn matplotlib seaborn pillow joblib
   ```
3. Ensure the dataset `kerala.csv` is in the project directory.
4. Pre-trained model files (`.pkl` files) should be present in the directory. If not, run the notebook to train and save the models.

## Usage
1. **Jupyter Notebook**: Open `Flood_Prediction.ipynb` in Jupyter Notebook or Jupyter Lab to explore the data analysis, model training, and evaluation.
2. **GUI Application**: Run the GUI by executing the notebook or extracting the GUI code into a separate Python script and running it with `python gui_script.py`.

### Running the Notebook
- Execute cells sequentially to perform data loading, preprocessing, model training, and evaluation.
- The notebook includes visualizations of rainfall data and model performance comparisons.

### Using the GUI
- Launch the GUI application.
- Select a machine learning model from the dropdown.
- Enter values for the required parameters (e.g., Temperature, Rainfall, Humidity, etc.).
- Click "Predict" to get the flood prediction result.

## Data
The project uses the `kerala.csv` dataset containing monthly rainfall data for Kerala, along with other environmental factors. The target variable is 'FLOODS' (binary: 1 for flood, 0 for no flood).

## Models
The following models are implemented and compared:
- **K-Nearest Neighbors (KNN)**: Classification based on nearest neighbors.
- **Logistic Regression (LR)**: Linear model for binary classification.
- **Support Vector Machine (SVM)**: Effective for high-dimensional data.
- **Decision Tree (DT)**: Tree-based model for interpretable decisions.
- **Random Forest (RF)**: Ensemble method combining multiple decision trees.

Models are trained on scaled data and evaluated using cross-validation.

## Results
Model accuracies vary, with Random Forest typically performing well. The notebook provides detailed metrics including accuracy scores, recall, ROC-AUC, and confusion matrices for each model. The best model can be selected based on these metrics.

## GUI Application
The Tkinter-based GUI allows users to:
- Input environmental parameters
- Select from pre-trained models
- Receive instant flood risk predictions
- View results in a user-friendly interface with background image

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request with your improvements.

## License
This project is open-source. Please check the license file for details.
